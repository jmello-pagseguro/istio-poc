# Istio Egress Gateway Zero-Trust & Governança Centralizada

Este repositório consolida a Prova de Conceito (PoC) para implementação de uma arquitetura **Zero-Trust Egress** utilizando **Istio Service Mesh** e **Calico Network Policies** sobre um cluster Kubernetes (K3s). 

O objetivo principal é mitigar riscos de exfiltração de dados e garantir conformidade de segurança, forçando com que todo o tráfego de saída destinado a APIs externas passe por um funil centralizado de auditoria, além de isolar as aplicações para que consumam estritamente os domínios autorizados.

---

## Deploy do ambiente com k3s (sem o flannel)
```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--flannel-backend=none --disable-network-policy" sh -
```

### Ajuste de permissões
```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config
chmod 600 ~/.kube/config
export KUBECONFIG=~/.kube/config
```
### Instalacao do Calico
```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/tigera-operator.yaml

kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/custom-resources.yaml
```
Monitore a inicializacao da rede:
```bash
kubectl get pods -n calico-system
```
Depois que tudo subir verifique se o status do nó esta ready.

### Instalacao do Istio
```bash
istioctl install --set profile=default \
  --set meshConfig.outboundTrafficPolicy.mode=REGISTRY_ONLY \
  --set components.egressGateways[0].name=istio-egressgateway \
  --set components.egressGateways[0].enabled=true -y
```

Monitore a subida do control plane do istio:
kubectl get pods -n istio-system

## 🏗️ Arquitetura do Fluxo de Egress

A arquitetura foi desenhada para atuar em duas camadas complementares de defesa (L4 e L7), garantindo que nenhum pod consiga contornar a malha de serviços ou pegar "carona" em rotas de outras aplicações.

```

```text
[ Pod de Aplicação: app-1 ] (Namespace: poc)
         │
         ├───► L7: Proxy Envoy Sidecar (Aplica "Sidecar Resource" -> Amnésia Seletiva de Rotas)
         │         ▲ Se tentar acessar domínio não registrado (ex: httpbin.org), cai no BlackHoleCluster local.
         │         ▼ Se for autorizado (api.github.com), envia para o Egress Gateway.
         │
         └───► L4: Kernel Linux / Calico Policy (Bloqueia IP direto. Só permite UDP:53 e IP do istio-system)
                   │
                   ▼ (Tráfego TLS Passthrough via MESH interno)
[ Istio Egress Gateway ] (Namespace: istio-system | Porta 443 | Modo: PASSTHROUGH)
         │
         ▼ (Roteamento baseado estritamente no SNI sniffado)
[ Internet Real (api.github.com) ]

```

---

## 📑 Justificativa da Abordagem Centralizada (Enterprise Pattern)

Em ambientes de produção tradicionais, as regras de egress costumam ficar descentralizadas ou misturadas junto aos manifestos das aplicações. Isso gera dois grandes problemas:

1. **Falta de Governança:** Desenvolvedores ganham autonomia excessiva para alterar políticas de rede, podendo expor o cluster a conexões maliciosas ou exfiltração de dados acidental.
2. **Poluição de Código:** Os manifestos de deploy das squads ficam complexos e poluídos com CRDs de infraestrutura de redes.

**A Solução de Governança Centralizada:**
Dividimos o projeto de forma estrita entre a pasta `apps/` e a pasta `egress-governance/`.

* Os **Desenvolvedores** gerenciam apenas o ciclo de vida básico de suas aplicações (Deployments e Services puros do Kubernetes). Eles não precisam saber o que é Istio ou Calico.
* A equipe de **Engenharia de Plataforma e SecOps** centraliza o controle de todas as saídas no diretório de governança. As esteiras de CI/CD podem ser separadas, garantindo que qualquer liberação de domínio externo passe por uma aprovação prévia de segurança de redes.

---

## 🧠 Conceitos Fundamentais e Diferenças Técnicas

### 1. `AuthorizationPolicy` vs `Sidecar Resource`

Durante a evolução da PoC, identificamos que o uso de `AuthorizationPolicy` falhava para isolar o tráfego de saída criptografado. Entenda o porquê:

* **`AuthorizationPolicy` (Foco Inbound):** Atua como o segurança na porta de entrada do pod. Ele analisa a identidade mTLS de quem está tentando acessar a aplicação. Quando o tráfego está saindo (*Outbound*) de forma criptografada para a internet externa, o proxy Envoy local não consegue descriptografar o pacote para validar regras complexas de payload HTTP.
* **`Sidecar Resource` (Foco Outbound):** Funciona aplicando uma estratégia de **Amnésia Seletiva** na tabela de rotas carregada na memória do proxy Envoy do pod. Por padrão, o Istio compartilha todos os domínios do cluster com todos os pods. Ao usar o recurso `Sidecar`, limpamos a memória do `app-1` para que ele veja apenas o GitHub. Como o Istio está configurado em modo `REGISTRY_ONLY`, se o `app-1` tentar chamar outro domínio, o Envoy local mata a conexão imediatamente no `BlackHoleCluster` por falta de rota, impedindo-o de pegar carona nas regras do vizinho.

### 2. Controle HTTP (Sem TLS) vs HTTPS Criptografado (Sem Inspeção TLS)

* **Tráfego HTTP Puro (Porta 80):** O tráfego trafega em texto claro. O proxy Envoy consegue ler profundamente a requisição L7: inspeciona o cabeçalho `Host`, valida o *Path* (ex: `/api/v1/users`), analisa *Query Parameters* e *User-Agents*. O controle é cirúrgico.
* **Tráfego HTTPS Criptografado (Porta 443 - Sem TLS Inspection):** Como **não** estamos fazendo a quebra do certificado TLS (técnica intrusiva que exige injeção de CA privada nos pods), o tráfego viaja como um fluxo opaco de bytes TCP. O Envoy fica cego para caminhos e cabeçalhos. No entanto, o Istio consegue aplicar segurança capturando o **SNI (Server Name Indication)**, que viaja em texto claro durante o *TLS Client Hello* (etapa inicial do handshake). Configuramos o Gateway em modo `PASSTHROUGH` para agir como um túnel limpo, delegando o roteamento inteligente baseado puramente no SNI declarado nos `VirtualServices`.

---

## 📁 Estrutura Organizada do Projeto (GitOps)

```text
istio-poc/
├── apps/                           # Controlado pelas Squads de Desenvolvimento
│   ├── app-1-deployment.yaml       # Container Netshoot (Simulando App 1)
│   └── app-2-deployment.yaml       # Container Netshoot (Simulando App 2)
└── egress-governance/              # Controlado estritamente por SecOps / Plataforma
    ├── 00-namespace-setup.yaml     # Criação do namespace 'poc' com Istio Injection
    ├── 01-calico-lockdown.yaml     # Bloqueio de bypass IP L4 no Kernel via Calico
    ├── 02-gateway-funnel.yaml      # Configuração do Istio Egress Gateway global
    ├── 03-app1-rules.yaml          # Restrições de visão e rotas para o App 1 (GitHub)
    └── 04-app2-rules.yaml          # Restrições de visão e rotas para o App 2 (HttpBin)

```

---

## 🛠️ Manifestos da Arquitetura

### Camada das Aplicações (`apps/`)

#### `./apps/app-1-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-1
  namespace: poc
  labels:
    app: app-1
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app-1
  template:
    metadata:
      labels:
        app: app-1
    spec:
      containers:
      - name: netshoot
        image: nicolaka/netshoot
        command: ["/bin/sleep", "3650d"]

```

#### `./apps/app-2-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-2
  namespace: poc
  labels:
    app: app-2
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app-2
  template:
    metadata:
      labels:
        app: app-2
    spec:
      containers:
      - name: netshoot
        image: nicolaka/netshoot
        command: ["/bin/sleep", "3650d"]

```

---

### Camada de Governança de Egress (`egress-governance/`)

#### `./egress-governance/00-namespace-setup.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: poc
  labels:
    istio-injection: enabled

```

#### `./egress-governance/01-calico-lockdown.yaml`

```yaml
apiVersion: projectcalico.org/v3
kind: NetworkPolicy
metadata:
  name: deny-direct-internet
  namespace: poc
spec:
  order: 100
  selector: all()
  types:
    - Egress
  egress:
    - action: Allow
      protocol: UDP
      destination:
        ports: [53]
    - action: Allow
      destination:
        namespaceSelector: kubernetes.io/metadata.name == 'istio-system'
    - action: Deny
      destination: {}

```

#### `./egress-governance/02-gateway-funnel.yaml`

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: global-egress-gateway
  namespace: istio-system
spec:
  selector:
    istio: egressgateway
  servers:
  - port:
      number: 443
      name: tls
      protocol: TLS
    hosts:
    - "*"
    tls:
      mode: PASSTHROUGH
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: global-egress-dr
  namespace: istio-system
spec:
  host: istio-egressgateway.istio-system.svc.cluster.local

```

#### `./egress-governance/03-app1-rules.yaml`

```yaml
apiVersion: networking.istio.io/v1
kind: Sidecar
metadata:
  name: app-1-egress-scope
  namespace: poc
spec:
  workloadSelector:
    labels:
      app: app-1
  egress:
  - hosts:
    - "istio-system/*"
    - "poc/api.github.com"
---
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: se-github
  namespace: poc
spec:
  hosts:
  - api.github.com
  ports:
  - number: 443
    name: https
    protocol: HTTPS
  location: MESH_EXTERNAL
  resolution: DNS
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: vs-github-egress
  namespace: poc
spec:
  hosts:
  - api.github.com
  gateways:
  - mesh
  - istio-system/global-egress-gateway
  tls:
  - match:
    - gateways:
      - mesh
      port: 443
      sniHosts:
      - api.github.com
    route:
    - destination:
        host: istio-egressgateway.istio-system.svc.cluster.local
        port:
          number: 443
  - match:
    - gateways:
      - istio-system/global-egress-gateway
      port: 443
      sniHosts:
      - api.github.com
    route:
    - destination:
        host: api.github.com
        port:
          number: 443

```

#### `./egress-governance/04-app2-rules.yaml`

```yaml
apiVersion: networking.istio.io/v1
kind: Sidecar
metadata:
  name: app-2-egress-scope
  namespace: poc
spec:
  workloadSelector:
    labels:
      app: app-2
  egress:
  - hosts:
    - "istio-system/*"
    - "poc/httpbin.org"
---
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: se-httpbin
  namespace: poc
spec:
  hosts:
  - httpbin.org
  ports:
  - number: 443
    name: https
    protocol: HTTPS
  location: MESH_EXTERNAL
  resolution: DNS
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: vs-httpbin-egress
  namespace: poc
spec:
  hosts:
  - httpbin.org
  gateways:
  - mesh
  - istio-system/global-egress-gateway
  tls:
  - match:
    - gateways:
      - mesh
      port: 443
      sniHosts:
      - httpbin.org
    route:
    - destination:
        host: istio-egressgateway.istio-system.svc.cluster.local
        port:
          number: 443
  - match:
    - gateways:
      - istio-system/global-egress-gateway
      port: 443
      sniHosts:
      - httpbin.org
    route:
    - destination:
        host: httpbin.org
        port:
          number: 443

```

---

## 🚀 Comandos para Implantação de Plataforma

Para subir e atualizar o ambiente de forma limpa, execute a esteira declarativa respeitando a ordem de dependências:

```bash
# 1. Preparar a Malha Central de Egress na Infraestrutura
kubectl apply -f egress-governance/02-gateway-funnel.yaml

# 2. Inicializar a Base do Namespace Poc
kubectl apply -f egress-governance/00-namespace-setup.yaml

# 3. Trancar o Kernel via L4 Calico Policy
kubectl apply -f egress-governance/01-calico-lockdown.yaml

# 4. Injetar as Regras de Governança de Escopo e Rotas L7
kubectl apply -f egress-governance/03-app1-rules.yaml
kubectl apply -f egress-governance/04-app2-rules.yaml

# 5. Squads realizam o deploy das Aplicações
kubectl apply -f apps/

```

---

## 🧪 Roteiro de Validação dos Cenários (Testes)

Para simular o tráfego a partir dos pods ativos sem precisar decorar os hashes randômicos gerados pelo Kubernetes, passamos os comandos diretamente via mapeamento de `deploy/`:

### Cenário 1: Testando a partir do `app-1` (Dono da Rota do GitHub)

```bash
# Deve retornar sucesso (HTTP/2 200 OK ou resposta do endpoint)
kubectl exec -it deploy/app-1 -n poc -c netshoot -- curl -I [https://api.github.com](https://api.github.com)

# Deve falhar imediatamente por falta de rota (Bloqueio Limpo do Sidecar Resource!)
kubectl exec -it deploy/app-1 -n poc -c netshoot -- curl -I [https://httpbin.org](https://httpbin.org)

```

### Cenário 2: Testando a partir do `app-2` (Dono da Rota do HttpBin)

```bash
# Deve retornar sucesso (HTTP/2 200 OK)
kubectl exec -it deploy/app-2 -n poc -c netshoot -- curl -I [https://httpbin.org](https://httpbin.org)

# Deve falhar imediatamente por falta de rota
kubectl exec -it deploy/app-2 -n poc -c netshoot -- curl -I [https://api.github.com](https://api.github.com)

```

### Cenário 3: Tentativa de Bypass L4 (Burlar o Istio usando IP direto)

Se um pod tentar injetar um tráfego TCP direto para a internet externa sem passar pelo motor de DNS e rotas do Envoy (ex: testando ping ou netcat contra o DNS público da Cloudflare):

```bash
kubectl exec -it deploy/app-1 -n poc -c netshoot -- nc -w 3 -zv 1.1.1.1 80

```

* **Resultado:** **Timeout Total** (A conexão morre após 3 segundos).
* **Explicação:** A regra do Calico intercepta o fluxo diretamente na interface de rede do container e aplica um `DROP` imediato, agindo como a última e mais intransponível linha de defesa.