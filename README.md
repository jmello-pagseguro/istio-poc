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

### Cenário 3: Tentativa de Bypass L4 & A Ilusão do Proxy Transparente

Este cenário simula um ataque ou comportamento anômalo onde um pod tenta burlar completamente a malha de serviços do Istio, disparando uma conexão TCP direta para um IP externo da internet (ex: o DNS público da Cloudflare `1.1.1.1` na porta `80`), sem passar pela resolução de nomes ou fluxo de borda.

```bash
kubectl exec -it deploy/app-1 -n poc -c netshoot -- nc -w 3 -zv 1.1.1.1 80
```

- Resultado no terminal: Connection to 1.1.1.1 80 port [tcp/http] succeeded!

    ⚠️ O Diagnóstico (A Ilusão de Ótica do Envoy): Embora o comando nc reporte "Sucesso", o pacote jamais saiu do pod. Como o container está sob a governança do Istio, o par de regras de iptables injetado no Network Namespace do Pod sequestra todo o tráfego de saída das portas de aplicação e redireciona localmente para o proxy Envoy (istio-proxy). O Envoy aceita o handshake TCP local para processar a requisição (gerando o falso positivo no nc), mas descarta os dados imediatamente no BlackHoleCluster por falta de rota cadastrada.

#### 🗺️ Topologia e Ordem de Leitura do Fluxo (The Packet Walk)

Quando uma aplicação tenta disparar um pacote para o mundo externo, o fluxo segue rigorosamente a seguinte ordem cronológica de validação:
Plaintext

+-----------------------------------------------------------------------------------+
| 1. CAMADA DA APLICAÇÃO (Pod: poc/app-1)                                           |
|    │                                                                              |
|    ▼ (Comando: curl [http://1.1.1.1](http://1.1.1.1) ou nc 1.1.1.1 80)                              |
|                                                                                   |
| 2. CAMADA DE REDIRECIONAMENTO (Iptables do Pod)                                   |
|    │                                                                              |
|    ▼ (Intercepta tráfego de saída e força o desvio para a porta local 15001)       |
|                                                                                   |
| 3. CAMADA L7 SCOPE (Istio Sidecar - Envoy)                                        |
|    │  ▲                                                                           |
|    │  └── [Avalia o recurso 'Sidecar']: O destino está no escopo de visão?        |
|    │       - SIM (ex: api.github.com): Permite o tráfego e despacha para o Gateway|
|    │       - NÃO (ex: 1.1.1.1): Joga no 'BlackHoleCluster'. A conexão morre aqui. |
|    ▼                                                                              |
+-----+-----------------------------------------------------------------------------+
      │
      ▼ (Se o tráfego for legítimo, tenta cruzar a interface virtual veth)
+-----------------------------------------------------------------------------------+
| 4. CAMADA L4 KERNEL (Host Ubuntu / Calico)                                        |
|    │  ▲                                                                           |
|    │  └── [Avalia o recurso 'NetworkPolicy']: O destino é o namespace istio-system? |
|    │       - SIM: ALLOW (Pacote segue para o barramento da malha)                 |
|    │       - NÃO (Bypass/IP Direto): DENY/DROP (Kernel mata o fluxo. TIMEOUT)     |
|    ▼                                                                              |
+-----+-----------------------------------------------------------------------------+
      │
      ▼ (Tráfego via mTLS interno trafega com segurança até a borda)
+-----------------------------------------------------------------------------------+
| 5. CAMADA DE BORDA CENTRALIZADA (Namespace: istio-system)                          |
|    │                                                                              |
|    └──► [Istio Egress Gateway]: Valida o VirtualService, extrai o SNI e faz       |
|                                 o roteamento Passthrough limpo para a internet.   |
+-----------------------------------------------------------------------------------+

#### 🧪 Como Quebrar a Ilusão do Proxy e Provar os Bloqueios

Para auditar e certificar que as duas ferramentas de segurança estão blindando o ambiente, utilize as duas contraprovas abaixo:

##### Contraprova 1: Validando o Bloqueio L7 do Istio (Via Curl)
Diferente do nc (que testa apenas a abertura do canal TCP), o curl trafega dados reais de aplicação. Ao tentar o bypass via IP direto, o Envoy vai expor o bloqueio explicitamente:

```bash
kubectl exec -it deploy/app-1 -n poc -c netshoot -- curl -v [http://1.1.1.1](http://1.1.1.1)
```
    Resultado: O terminal exibirá um erro HTTP/1.1 502 Bad Gateway com o cabeçalho descritivo server: istio-envoy, provando que o tráfego foi interceptado e guilhotinado internamente pelo proxy.

##### Contraprova 2: Validando a Guilhotina L4 do Calico Puro (Timeout de Kernel)
Como as portas de aplicação padrão são interceptadas pelo Istio dentro do pod do app, a única forma de ver a política do Calico (01-calico-lockdown.yaml) aplicando um DROP seco no Kernel é disparando o teste a partir de um container isolado da malha do Istio:

```bash
# 1. Sobe um pod temporário instruindo o Istio a não injetar o sidecar
kubectl run calico-test --image=nicolaka/netshoot -n poc --overrides='{"metadata":{"labels":{"sidecar.istio.io/inject":"false"}}}' -- rm -f

# 2. Executa o teste de conexão direta a partir dele
kubectl exec -it calico-test -n poc -- nc -w 3 -zv 1.1.1.1 80
```
    Resultado Real do Calico: Timeout Total (A conexão trava por 3 segundos e morre com erro).

    Explicação: Sem o interceptor do Istio para mascarar o handshake, o pacote tenta evadir o cluster direto para a internet real. O Calico lê os metadados do pacote na interface de rede, constata que o destino viola a regra de saída e dropa o fluxo no ato.

#### 🔒 Controle de Tráfego Não-HTTP/HTTPS (TCP Puro: SSH e Bancos de Dados)

Protocolos baseados em TCP Puro, como SSH (Porta 22), SFTP ou conexões diretas de bancos de dados (PostgreSQL, MySQL), representam um desafio de arquitetura: eles não possuem cabeçalhos HTTP e não trafegam o campo SNI (Server Name Indication). Sem essas propriedades de Camada 7, o Istio Egress Gateway fica cego para roteá-los por nome de domínio em portas compartilhadas.

Para estes cenários, adotamos o Padrão de Bypass Controlado (Abordagem A), onde delegamos a segurança de borda de forma cirúrgica para o Calico (L4), instruindo o Istio a ignorar as portas nativas destes protocolos.
1. Ajuste de Governança L4 (Liberando o IP Destino no Calico)

A equipe de Plataforma/SecOps adiciona uma exceção estrita no arquivo de lockdown, liberando a porta 22 exclusivamente para o bloco de IPs ou CIDR permitidos na internet (ex: servidores de parceiros ou instâncias bastião). Qualquer outro IP de destino tentado pela porta 22 continuará sofrendo um DROP seco.

Modifique o manifesto para o seguinte formato centralizado:

```yaml
### ./egress-governance/01-calico-lockdown.yaml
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
        ports: [53] # Mantém DNS livre para resolução
    - action: Allow
      destination:
        namespaceSelector: kubernetes.io/metadata.name == 'istio-system' # Mantém fluxo livre para o Egress Gateway
    # EXCEÇÃO CONTROLADA TCP: Liberação de SSH restrita por IP de destino
    - action: Allow
      protocol: TCP
      destination:
        ports: [22]
        nets:
          - "203.0.113.50/32" # IP público exato do servidor externo autorizado
    - action: Deny
      destination: {} # Bloqueio implacável para o restante da internet
```

2. Ajuste na Aplicação (Isolando a Porta da Interceptação do Istio)

Para evitar que as regras locais de iptables do Istio sequestrem a conexão e joguem o tráfego TCP no BlackHoleCluster por falta de cabeçalhos L7, as squads de desenvolvimento utilizam uma anotação nativa do Istio diretamente nos metadados do Pod da aplicação.

Exemplo de deploy com bypass local de porta:

```yaml
### ./apps/app-1-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-1
  namespace: poc
spec:
  replicas: 1
  template:
    metadata:
      annotations:
        # Força o Istio a ignorar completamente a porta 22 na saída, passando o controle direto para o Kernel/Calico
        traffic.sidecar.istio.io/excludeOutboundPorts: "22"
      labels:
        app: app-1
    spec:
      containers:
      - name: netshoot
        image: nicolaka/netshoot
        command: ["/bin/sleep", "3650d"]
```

##### Roteiro de Teste do Fluxo TCP Puro (SSH)

Após aplicar a política atualizada do Calico e recriar o deployment com a anotação, execute os testes a partir do pod:

```bash
# Caso 1: Teste contra o IP Explicitamente Permitido no Calico (Sucesso esperado)
kubectl exec -it deploy/app-1 -n poc -c netshoot -- nc -w 3 -zv 203.0.113.50 22
# Retorno: Connection to 203.0.113.50 22 port [tcp/ssh] succeeded!

# Caso 2: Teste contra QUALQUER outro IP SSH na internet (Bypass Bloqueado pelo Calico!)
kubectl exec -it deploy/app-1 -n poc -c netshoot -- nc -w 3 -zv 8.8.8.8 22
# Retorno: Timeout total (A conexão trava por 3 segundos e morre no Kernel)
```