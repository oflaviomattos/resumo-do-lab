# Microsoft Azure AZ-900 — Resumo de Computação em Nuvem

# Modulo 01

## 1. Definição de Computação em Nuvem

É a entrega de recursos de TI (servidores, armazenamento, bancos de dados e softwares) sob demanda pela internet, com pagamento conforme o uso.

## 2. Modelos de Nuvem

### 2.1. Nuvem Pública (Public Cloud)

- Pertence a um provedor (ex.: Microsoft Azure).
- É compartilhada entre vários clientes pela internet.
- Possui baixo custo inicial e alta escalabilidade.

### 2.2. Nuvem Privada (Private Cloud)

- Infraestrutura exclusiva de uma única empresa (geralmente local).
- Oferece controle e segurança máximos.
- Exige alto investimento e manutenção própria.

### 2.3. Nuvem Híbrida (Hybrid Cloud)

- Une a nuvem pública e a privada.
- Permite manter dados sensíveis no ambiente privado.
- Utiliza a nuvem pública para escalar recursos quando necessário.

## 3. Modelo Baseado em Consumo (CapEx vs. OpEx)

Na nuvem, você paga apenas pelo que consome (como uma conta de luz), mudando o modelo financeiro.

### 3.1. CapEx (Capital Expenditure — Despesa de Capital)

- Gasto inicial alto para comprar infraestrutura física.
- Exemplos: servidores e datacenters.
- Os equipamentos perdem valor com o tempo (depreciação).

### 3.2. OpEx (Operational Expenditure — Despesa Operacional)

- Gasto contínuo e flexível.
- Pagamento apenas pelos serviços utilizados no mês.
- Não exige investimento inicial em hardware.
- É o modelo característico da computação em nuvem.

---

# 4. Benefícios da Computação em Nuvem

## 4.1. Alta Disponibilidade (High Availability)

**O que é:** Garantia de que os aplicativos e serviços continuem funcionando continuamente, sem interrupções, mesmo quando ocorrem falhas de hardware ou rede.

### SLA (Service Level Agreement — Contrato de Nível de Serviço)

É o compromisso formal de disponibilidade da Microsoft.

Exemplos:

- 99,9% de disponibilidade.
- 99,95% de disponibilidade.
- 99,99% de disponibilidade.

Se o serviço ficar fora do ar além do limite previsto no contrato, o cliente poderá receber créditos financeiros (abatimento) na próxima fatura, conforme as condições do SLA.

### Infraestrutura Global e Status

O Azure possui datacenters espalhados pelo mundo, organizados em:

- **Regiões (Regions):** Localizações geográficas que hospedam os serviços do Azure.
- **Zonas de Disponibilidade (Availability Zones):** Localizações físicas independentes dentro de uma região, utilizadas para garantir redundância.

É possível consultar:

- **Infraestrutura Global do Azure:** Disponibilidade de serviços por região.
- **Status do Azure:** Acompanhamento de falhas e interrupções nos serviços.

## 4.2. Escalabilidade e Elasticidade (Scalability and Elasticity)

### Escalabilidade (Scalability)

É a capacidade de aumentar ou diminuir os recursos de TI para atender a uma demanda planejada ou de longo prazo.

Na prova AZ-900, divide-se em dois tipos:

#### Escalabilidade Vertical (Scale Up / Down)

Aumenta ou reduz a potência de uma máquina existente.

Exemplos:
- Adicionar mais memória RAM.
- Trocar a CPU por uma mais rápida.

#### Escalabilidade Horizontal (Scale Out / In)

Aumenta ou reduz a quantidade de máquinas trabalhando juntas.

Exemplos:
- Adicionar mais servidores idênticos.
- Distribuir o tráfego entre vários servidores.

### Elasticidade (Elasticity)

É a capacidade de expandir ou reduzir recursos automaticamente e em tempo real para acompanhar mudanças repentinas e imprevisíveis na demanda.

#### Como funciona na prática (Autoscaling)

Utiliza regras baseadas em métricas, como:

- Uso de CPU.
- Consumo de memória.
- Volume de acessos.

**Exemplo prático:**

1. Se o uso de CPU ultrapassar 75%, o Azure poderá criar novos servidores automaticamente.
2. Quando o tráfego diminuir, os servidores extras serão desligados.
3. Dessa forma, evita-se pagar por recursos ociosos.

> **Dica de Prova:** Pense na Escalabilidade como o ato de crescer para atender a uma demanda esperada. Pense na Elasticidade como um elástico que estica e volta ao normal sozinho para lidar com picos e quedas inesperadas.

## 4.3. Confiabilidade (Reliability)

**O que é:** Capacidade de um sistema se recuperar de falhas e continuar funcionando normalmente, garantindo a continuidade dos negócios sem perda de dados.

### Tolerância a Falhas (Fault Tolerance)

- O ambiente é projetado com redundância automática.
- Se um servidor ou componente físico falhar, outro assume o trabalho.
- O objetivo é evitar interrupções perceptíveis ao usuário final.

### Recuperação de Desastres (Disaster Recovery)

É o conjunto de processos e backups distribuídos geograficamente para restaurar sistemas e dados rapidamente após eventos graves.

Exemplos:
- Quedas de energia regionais.
- Desastres naturais.
- Falhas críticas de infraestrutura.

## 4.4. Previsibilidade (Predictability)

**O que é:** Capacidade de antecipar tanto o desempenho técnico quanto os gastos financeiros do ambiente na nuvem, evitando surpresas.

### Previsibilidade de Desempenho (Performance Predictability)

Foca na entrega de uma experiência estável e rápida para o usuário.

Utiliza recursos como:

- **Autoscaling:** Dimensionamento automático dos recursos.
- **Balanceamento de Carga (Load Balancing):** Distribuição do tráfego entre servidores.

Esses recursos ajudam a garantir que a aplicação não fique lenta durante picos de acesso.

### Previsibilidade de Custos (Cost Predictability)

Permite estimar quanto será gasto antes mesmo de criar os recursos.

O Azure oferece ferramentas como:

- **Calculadora de Preços (Pricing Calculator):** Estima custos futuros dos serviços.
- **Calculadora de TCO (Total Cost of Ownership):** Compara os custos da infraestrutura local com os custos da nuvem.
- **Alertas de Orçamento (Budget Alerts):** Notificam quando os gastos atingem determinados limites.

## 4.5. Segurança e Governança (Security and Governance)

**O que é:** Proteção dos dados e aplicativos contra ameaças cibernéticas, combinada com regras para manter o ambiente organizado e dentro das leis.

### Modelo de Responsabilidade Compartilhada (Shared Responsibility Model)

A segurança é dividida entre o cliente e a Microsoft.

- **Microsoft:** Protege a infraestrutura física, incluindo datacenters, energia e hardware.
- **Cliente:** É responsável por proteger seus dados, contas de acesso e configurações, conforme o modelo de serviço contratado.

### Governança e Conformidade

Ferramentas como o **Azure Policy** permitem aplicar regras automáticas.

Exemplos:

- Bloquear a criação de máquinas muito caras.
- Restringir a criação de recursos fora do Brasil.
- Garantir que a empresa siga normas legais, como a LGPD.

## 4.6. Governança e Gerenciabilidade (Governance and Manageability)

### Governança (Governance)

É o conjunto de regras, políticas e processos utilizados para controlar o ambiente na nuvem, garantindo que tudo siga as normas internas da empresa e as leis externas, como a LGPD.

Características:

- Caminha lado a lado com a segurança.
- Deve ser configurada o mais cedo possível.
- Garante padronização e conformidade.

#### Conformidade e Auditoria (Compliance and Auditing)

A auditoria monitora o ambiente continuamente e sinaliza qualquer recurso que esteja fora dos padrões exigidos.

Quando algo foge da regra, o sistema pode:

- Emitir alertas.
- Identificar recursos não conformes.
- Aplicar ações de correção.

#### Controle e Automação de Políticas

Permite definir regras rígidas para o ambiente.

Exemplos:

- Bloquear a criação de recursos em determinados países.
- Restringir o acesso ao painel de controle.
- Facilitar a aplicação automática de atualizações (patches) de software.

### Gerenciabilidade (Manageability)

Refere-se à facilidade de controlar, monitorar e configurar os recursos na nuvem.

Na prova AZ-900, divide-se em dois pilares principais:

#### Gerenciamento na Nuvem (Management in the Cloud)

É a capacidade de administrar os próprios recursos hospedados no Azure.

Inclui:

- Escalar servidores automaticamente conforme a demanda.
- Implantar ambientes inteiros utilizando modelos pré-configurados (templates).
- Configurar alertas de monitoramento.

#### Gerenciamento da Nuvem (Management of the Cloud)

Diz respeito a como você acessa e opera o ambiente.

O Azure oferece diferentes formas de gerenciamento:

| Ferramenta | Descrição |
|---|---|
| **Portal do Azure** | Interface gráfica acessada pelo navegador web. |
| **CLI (Command-Line Interface)** | Comandos via terminal (Linux, macOS ou Windows). |
| **PowerShell** | Automação e gerenciamento por scripts. |
| **APIs** | Integração direta com aplicativos próprios ou ferramentas de terceiros. |

> **Dica de Prova:**
>
> - Se a questão falar em padronização, leis, auditoria ou bloqueio de criação de recursos, a resposta é **Governança**.
> - Se falar em formas de acessar o painel, automação via scripts ou facilidade de operar os recursos, a resposta é **Gerenciabilidade**.

---

# 5. SLAs e Tempo de Inatividade (Downtime)

**O que é:** Representa o tempo que um serviço do Azure pode ficar indisponível dentro de determinado período, considerando a porcentagem de disponibilidade garantida no contrato (SLA).

Quanto mais "noves" no SLA, menor o tempo de parada permitido.

## 5.1. Tabela de Disponibilidade e Downtime

| SLA (Disponibilidade) | Por Semana | Por Mês (30 dias) | Por Ano |
|---|---:|---:|---:|
| **99% (Dois noves)** | 1,68 horas | 7,2 horas | 3,65 dias |
| **99,9% (Três noves)** | 10,1 minutos | 43,2 minutos | 8,76 horas |
| **99,95%** | 5 minutos | 21,6 minutos | 4,38 horas |
| **99,99% (Quatro noves)** | 1,01 minutos | 4,32 minutos | 52,56 minutos |
| **99,999% (Cinco noves)** | 6 segundos | 25,9 segundos | 5,26 minutos |

## 5.2. SLA Composto (Composite SLA)

Quando vários serviços são combinados para formar uma solução, a disponibilidade final depende da disponibilidade de todos os componentes necessários.

**Exemplo:**

Se uma aplicação depende de dois serviços:

- Serviço A: SLA de 99,9%.
- Serviço B: SLA de 99,99%.

O SLA composto será:

\[
99,9\% \times 99,99\% = 99,89001\%
\]

Portanto, a disponibilidade combinada será inferior à disponibilidade individual de qualquer um dos serviços.

> **Dica de Prova:**
>
> Você não precisa decorar todos os minutos exatos, mas lembre-se da escala básica:
>
> - **99,9%:** aproximadamente 43 minutos de indisponibilidade por mês.
> - **99,99%:** aproximadamente 4 minutos de indisponibilidade por mês.
> - **SLA Composto:** combinar vários serviços com SLAs diferentes geralmente reduz a disponibilidade final da solução.

---

# 6. Revisão Rápida para a Prova AZ-900

| Conceito | Palavra-chave | Significado |
|---|---|---|
| Computação em Nuvem | Sob demanda | Recursos de TI pela internet. |
| Nuvem Pública | Compartilhamento | Infraestrutura de um provedor. |
| Nuvem Privada | Exclusividade | Infraestrutura dedicada. |
| Nuvem Híbrida | Integração | Combinação de nuvem pública e privada. |
| CapEx | Investimento | Compra de infraestrutura física. |
| OpEx | Consumo | Pagamento pelos serviços utilizados. |
| Alta Disponibilidade | Continuidade | Serviços funcionando com poucas interrupções. |
| Escalabilidade Vertical | Scale Up | Aumentar a capacidade de uma máquina. |
| Escalabilidade Horizontal | Scale Out | Aumentar a quantidade de máquinas. |
| Elasticidade | Autoscaling | Ajuste automático conforme a demanda. |
| Confiabilidade | Recuperação | Capacidade de resistir e se recuperar de falhas. |
| Tolerância a Falhas | Redundância | Outro componente assume quando ocorre uma falha. |
| Recuperação de Desastres | Disaster Recovery | Restaurar sistemas após eventos graves. |
| Previsibilidade | Estimativa | Prever desempenho e custos. |
| Segurança | Proteção | Proteger dados, aplicações e infraestrutura. |
| Governança | Políticas | Regras, auditoria e conformidade. |
| Gerenciabilidade | Administração | Controlar, monitorar e configurar recursos. |
| SLA | Disponibilidade contratual | Compromisso formal de disponibilidade. |
| SLA Composto | Combinação | Disponibilidade de uma solução com vários serviços. |


## 📸 HandsOn

### Captura 01
![Captura 01](images/Capturar01.PNG)

### Captura 02
![Captura 02](images/Capturar02.PNG)


## Comparação entre os Modelos de Serviço em Nuvem

### IaaS (Infrastructure as a Service)
- É o modelo de serviço em nuvem que oferece maior flexibilidade e controle sobre a infraestrutura.
- O cliente configura e gerencia os recursos necessários para executar suas aplicações, como máquinas virtuais, sistemas operacionais, armazenamento e redes.
- O provedor é responsável pela infraestrutura física, como servidores e datacenters.

### PaaS (Platform as a Service)
- Focado no desenvolvimento, teste e implantação de aplicações.
- O provedor gerencia a infraestrutura e a plataforma, incluindo sistemas operacionais, ambientes de execução e ferramentas.
- O desenvolvedor concentra seus esforços no código e nas funcionalidades da aplicação, sem precisar administrar a infraestrutura subjacente.

### SaaS (Software as a Service)
- Modelo em que o software é disponibilizado pela internet, geralmente por meio de um navegador ou aplicativo.
- O provedor é responsável pelo gerenciamento, manutenção e atualização do software.
- Os usuários normalmente pagam pelo serviço por meio de assinaturas ou licenças, podendo existir também modelos de pagamento conforme o uso.

### Resumo para a prova AZ-900

| Modelo | Principal responsabilidade do cliente |
|---|---|
| **IaaS** | Gerenciar sistemas operacionais, aplicações e configurações. |
| **PaaS** | Desenvolver e gerenciar suas aplicações e dados. |
| **SaaS** | Utilizar o software disponibilizado pelo provedor. |

**Dica para memorizar:**
- IaaS = Maior controle e flexibilidade.
- PaaS = Foco no desenvolvimento.
- SaaS = Foco na utilização do software.

# 7. Componentes de Arquitetura do Azure

A arquitetura do Azure é organizada em uma hierarquia lógica que permite criar, agrupar, administrar e controlar recursos de nuvem. Essa estrutura facilita a organização de projetos, o gerenciamento de custos, o controle de acesso e a aplicação de políticas de governança.

## 7.1. Arquitetura Lógica do Azure

### Recursos (Resources)

São os componentes individuais que podem ser criados e gerenciados no Azure.

**Exemplos:**
- Máquinas Virtuais (Virtual Machines).
- Contas de Armazenamento (Storage Accounts).
- Redes Virtuais (Virtual Networks).
- Bancos de Dados SQL (Azure SQL Database).
- Serviços de Aplicativos (App Services).

### Grupos de Recursos (Resource Groups)

São contêineres lógicos utilizados para organizar recursos relacionados a um mesmo projeto, aplicação ou ciclo de vida.

**Regras importantes para a prova AZ-900:**

- Todo recurso pertence a apenas um grupo de recursos por vez.
- O nome de um grupo de recursos não pode ser alterado após sua criação.
- Os recursos de um grupo podem estar localizados em regiões diferentes da região associada ao grupo de recursos.
- A maioria dos recursos pode ser movida entre grupos de recursos, embora existam exceções.
- Ao excluir um grupo de recursos, os recursos contidos nele também são excluídos.
- Grupos de recursos não podem ser aninhados, ou seja, não é possível colocar um grupo de recursos dentro de outro.

### Assinaturas (Subscriptions)

São unidades lógicas que agrupam grupos de recursos e permitem organizar o ambiente Azure.

Uma assinatura está associada a um diretório do Microsoft Entra ID, que controla a identidade e o acesso dos usuários.

Uma organização pode possuir várias assinaturas para separar ambientes, departamentos ou projetos.

**Principais finalidades:**

**1. Limite de Cobrança (Billing Boundary)**
- Permite separar custos e faturas por assinatura.
- Facilita o controle financeiro de departamentos, projetos e ambientes.

**2. Limite de Controle de Acesso (Access Control Boundary)**
- Permite controlar quem pode criar, visualizar ou gerenciar recursos dentro da assinatura.
- Possibilita aplicar permissões utilizando o Azure RBAC.

### Grupos de Gerenciamento (Management Groups)

São estruturas hierárquicas utilizadas para organizar várias assinaturas do Azure.

Permitem aplicar políticas de governança e permissões em diferentes assinaturas de maneira centralizada.

**Principais características:**
- Agrupam várias assinaturas.
- Permitem aplicar políticas do Azure Policy em escala.
- Facilitam a administração de permissões e controles de acesso.
- Podem organizar assinaturas em uma hierarquia.

## 7.2. Hierarquia de Organização do Azure

A hierarquia lógica do Azure segue esta estrutura, de cima para baixo:

1. Grupos de Gerenciamento (Management Groups).
2. Assinaturas (Subscriptions).
3. Grupos de Recursos (Resource Groups).
4. Recursos (Resources).

### Diagrama da hierarquia

```mermaid
flowchart TD
    A["Grupo de Gerenciamento<br/>Management Group"]
    B["Assinatura A"]
    C["Assinatura B"]
    D["Grupo de Recursos 1"]
    E["Grupo de Recursos 2"]
    F["Grupo de Recursos 3"]
    G["Máquina Virtual"]
    H["Conta de Armazenamento"]
    I["Banco de Dados SQL"]
    J["Rede Virtual"]

    A --> B
    A --> C
    B --> D
    B --> E
    C --> F
    D --> G
    D --> H
    E --> I
    F --> J
```

### Dica de prova AZ-900

| Necessidade apresentada na questão | Resposta |
|---|---|
| Separar faturas por departamento ou projeto | Assinaturas |
| Aplicar políticas em várias assinaturas | Grupos de Gerenciamento |
| Organizar recursos de uma aplicação | Grupos de Recursos |
| Criar uma máquina virtual ou banco de dados | Recursos |
| Controlar permissões de acesso aos recursos | Azure RBAC |

**Atenção:** grupos de recursos não podem ser aninhados. A hierarquia é formada por grupos de gerenciamento, assinaturas, grupos de recursos e recursos.

---

## 7.3. Infraestrutura Global do Azure

A Microsoft possui uma infraestrutura global de datacenters, regiões, redes e pontos de presença que permite disponibilizar serviços em diferentes partes do mundo.

Para visualizar essa infraestrutura, existem dois recursos interativos:

- [Azure Global Infrastructure Experience](https://azure.microsoft.com/en-us/explore/global-infrastructure)
- [Microsoft Datacenter Globe — Explorar o globo](https://datacenters.microsoft.com/globe/explore)

Essas ferramentas permitem observar a distribuição geográfica da infraestrutura do Azure e compreender como os serviços são disponibilizados globalmente.

### 7.3.1. Geografias (Geographies)

São áreas geográficas que representam mercados distintos e contêm uma ou mais regiões do Azure.

**Características:**
- Estão relacionadas aos requisitos de residência e localização dos dados.
- Ajudam a atender requisitos legais e regulatórios de cada território.
- Podem conter várias regiões do Azure.

### 7.3.2. Regiões (Regions)

São áreas geográficas que possuem um ou mais datacenters conectados por uma infraestrutura de rede de baixa latência.

**Exemplo:**
- Brazil South — região localizada em São Paulo, Brasil.

As regiões permitem escolher onde os recursos e serviços serão implantados.

**Pontos importantes:**
- Nem todos os serviços estão disponíveis em todas as regiões.
- A disponibilidade de recursos varia conforme a região escolhida.
- A escolha da região pode considerar latência, custos, requisitos legais e disponibilidade dos serviços.

### 7.3.3. Zonas de Disponibilidade (Availability Zones)

São localizações físicas independentes dentro de uma região do Azure.

Cada zona possui infraestrutura própria, incluindo energia, refrigeração e rede.

**Objetivo principal:**
- Aumentar a disponibilidade dos serviços.
- Reduzir o impacto de falhas localizadas.
- Permitir a distribuição de recursos entre zonas diferentes.

**Exemplo prático:**

Uma aplicação pode ser distribuída entre duas ou mais zonas de disponibilidade para continuar funcionando caso uma delas apresente uma falha.

### 7.3.4. Pares de Regiões (Region Pairs)

Algumas regiões do Azure são associadas a outras regiões dentro da mesma geografia, formando pares de regiões.

**Objetivos:**
- Apoiar estratégias de recuperação de desastres.
- Facilitar a replicação geográfica de determinados serviços.
- Ajudar na continuidade dos negócios.

**Atenção para a prova:** nem todos os serviços replicam dados automaticamente entre regiões pareadas. O comportamento depende do serviço e da configuração utilizada.

### 7.3.5. Pontos de Presença (PoPs) e Edge Zones

São componentes da infraestrutura de rede distribuídos geograficamente para aproximar determinados serviços e conteúdos dos usuários finais.

**Objetivo principal:**
- Reduzir a latência.
- Melhorar o desempenho de aplicações.
- Aproximar o processamento ou a entrega de conteúdo dos usuários.

As Edge Zones permitem disponibilizar determinados recursos do Azure mais próximos de grandes centros urbanos ou locais específicos.

### 7.3.6. Rede Global e Cabos Submarinos

A Microsoft mantém uma rede global de fibra óptica que conecta seus datacenters e pontos de presença.

**Características:**
- Conecta regiões e datacenters globalmente.
- Utiliza uma infraestrutura privada de rede.
- Ajuda a melhorar o desempenho e a confiabilidade da comunicação entre os serviços Azure.

Os cabos submarinos fazem parte dessa infraestrutura de conectividade global.

---

## 7.4. Tour Virtual de um Datacenter

A Microsoft disponibiliza experiências virtuais para conhecer a estrutura física de seus datacenters.

Durante a exploração, vale observar os mecanismos de segurança e infraestrutura, como:

- Cercas e controles de acesso físico.
- Sistemas de autenticação e biometria.
- Monitoramento e vigilância.
- Sistemas de energia e geradores.
- Refrigeração e controle de temperatura.

Esses componentes ajudam a compreender a responsabilidade da Microsoft pela segurança física da infraestrutura.

### Relação com o Modelo de Responsabilidade Compartilhada

A Microsoft é responsável pela proteção da infraestrutura física do Azure, incluindo datacenters, servidores, energia e redes físicas.

O cliente continua responsável por seus dados, identidades, permissões e configurações, conforme o modelo de serviço contratado.

---

## 7.5. Revisão Rápida para a Prova AZ-900

| Conceito | Palavra-chave | Significado |
|---|---|---|
| Recursos | Componentes | Máquinas virtuais, bancos de dados e redes. |
| Grupos de Recursos | Organização | Agrupam recursos relacionados. |
| Assinaturas | Cobrança | Permitem separar custos e controlar acesso. |
| Grupos de Gerenciamento | Governança | Organizam várias assinaturas. |
| Geografias | Residência de dados | Áreas geográficas com requisitos regulatórios. |
| Regiões | Localização | Áreas que hospedam datacenters do Azure. |
| Zonas de Disponibilidade | Redundância | Localizações físicas independentes dentro de uma região. |
| Pares de Regiões | Recuperação | Regiões associadas para apoiar estratégias de continuidade. |
| PoPs | Conectividade | Pontos de presença na rede global. |
| Edge Zones | Baixa latência | Aproximam recursos dos usuários. |
| Rede Global | Conectividade | Conecta datacenters e regiões pelo mundo. |

### Dicas finais para memorizar

- **Assinaturas:** pense em separação de cobrança e controle de acesso.
- **Grupos de Gerenciamento:** pense em governança aplicada a várias assinaturas.
- **Grupos de Recursos:** pense em organização de recursos relacionados.
- **Regiões:** pense em localização geográfica dos serviços.
- **Zonas de Disponibilidade:** pense em datacenters fisicamente independentes dentro de uma região.
- **Pares de Regiões:** pense em recuperação de desastres e replicação geográfica.
- **Edge Zones:** pense em proximidade do usuário e redução de latência.
- **Geografias:** pense em residência de dados e requisitos legais.

# Modulo 02 — Serviços de Computação e Rede do Azure

## 1. Serviços de Computação e Máquinas Virtuais (VMs)

- **Computação do Azure:** Serviço sob demanda que fornece infraestrutura de computação (discos, processadores, memória, rede e sistemas operacionais).
- **Máquinas Virtuais (VMs):** Emulações de software de computadores físicos (Windows ou Linux) com CPU virtual, memória, armazenamento e rede.
- **Modelo de Nuvem:** Oferta de **IaaS** com controle total sobre o ambiente e o sistema operacional. Ideal para migrações *lift-and-shift*.

### 1.1. Conjuntos de Dimensionamento de VMs (VM Scale Sets)

- Criam e gerenciam um grupo de VMs idênticas com balanceamento de carga.
- Escalam automaticamente (para cima ou para baixo) conforme a demanda ou agenda definida.

### 1.2. Conjuntos de Disponibilidade de VMs (Availability Sets)

Protegem contra falhas de hardware e manutenções planejadas dentro de um datacenter, sem custo adicional (você paga apenas pelas VMs).

- **Domínio de Falha (Fault Domain — FD):** Hardware físico compartilhado (rack, energia, switch). Colunas verticais (`FD 0`, `FD 1`, `FD 2`).
- **Domínio de Atualização (Update Domain — UD):** Grupos de VMs reiniciados juntos em manutenções planejadas. O Azure reinicia um UD por vez para evitar indisponibilidade total.

### 1.3. Área de Trabalho Virtual do Azure (Azure Virtual Desktop — AVD)

- Virtualização de desktops e aplicativos na nuvem, acessível por navegador ou aplicativo.
- Suporta múltiplas sessões simultâneas e reduz o risco de exposição de dados em dispositivos físicos.

## 2. Contêineres, Serverless e Aplicativos Web

Os contêineres são ambientes leves e isolados que compartilham o kernel do SO do host e iniciam em segundos (ex.: **Docker**).

| Serviço | Modelo | Melhor Cenário de Uso |
|---|---|---|
| **Azure Container Instances (ACI)** | PaaS | Tarefas isoladas, testes rápidos e cargas simples. |
| **Azure Container Apps** | PaaS | Balanceamento de carga e autoscaling sem gerenciar Kubernetes. |
| **Azure Kubernetes Service (AKS)** | PaaS (Gerenciado) | Orquestração complexa, microsserviços e grande escala. |
| **Azure Functions** | PaaS / Serverless | Execução orientada a eventos sem custo em ociosidade. |
| **Azure App Service** | PaaS | Sites e APIs gerenciados (.NET, Node.js, Java, Python, PHP). |

> **Dica de Prova:** Contêineres + balanceamento de carga + autoscaling sem orquestração complexa = **Azure Container Apps**.

## 3. Redes Virtuais e Conectividade Híbrida

### 3.1. Rede Virtual do Azure (VNet)

- **Sub-redes:** Segmentam a VNet conforme a arquitetura.
- **Endpoints:** Públicos (acessíveis pela internet) ou privados (restritos à rede).
- **VNet Peering:** Conecta VNets diretamente (por padrão, VNets são isoladas).

> **Dica de Arquitetura:** Evite sobreposição de faixas IP (IP overlap) entre VNets ou entre nuvem e ambiente local.

### 3.2. Conectividade Híbrida

| Solução | Tipo de Conexão | Características Principais |
|---|---|---|
| **Gateway de VPN** | Túnel criptografado sobre internet pública | IPsec/IKE Site-to-Site; menor custo inicial. |
| **Azure ExpressRoute** | Conexão privada e dedicada | Linha via parceiro até a borda da Microsoft; menor latência e maior segurança. |

> **Dica de Prova:** É possível combinar **ExpressRoute** e **VPN Gateway** para contingência (*failover*) ou criptografia adicional.

### 3.3. DNS do Azure

- Resolução de nomes em rede global com **Anycast**.
- Integração com **Azure RBAC**, logs, zonas privadas e registros de alias.

---

# Modulo 03 — Armazenamento, Identidade e Segurança

## 1. Armazenamento (Azure Storage Account)

- Contêiner lógico para dados com nome globalmente exclusivo (3 a 24 caracteres, minúsculas e números) e endpoints HTTP/HTTPS.
- Ao criar, define-se o desempenho (**Standard/Premium**) e a redundância.

### 1.1. Redundância e Alta Disponibilidade

| Sigla | Cópias | Escopo | Quando Usar / Ponto de Prova |
|---|---|---|---|
| **LRS** | 3 | Mesmo datacenter (1 região) | Menor custo; dev/teste ou dados recriáveis. |
| **ZRS** | 3 | 3 zonas na mesma região | Gravação síncrona; resiste à perda de um datacenter. |
| **GRS** | 6 | 3 primária (LRS) + 3 secundária (LRS) | Replicação assíncrona; *failover* em falha regional. |
| **GZRS** | 6 | 3 zonas (ZRS) + 3 secundária (LRS) | Máxima resiliência combinando zonas e região secundária. |

> **Nota:** Variações **RA-GRS** e **RA-GZRS** adicionam leitura na região secundária antes de um *failover*.

### 1.2. Tipos de Serviço de Armazenamento

- **Blob Storage:** Objetos e dados não estruturados (imagens, vídeos, logs, backups, sites estáticos).
- **Azure Files:** Compartilhamentos gerenciados via SMB/NFS.
- **Azure Queues:** Filas para comunicação assíncrona entre componentes.
- **Azure Tables:** Armazenamento NoSQL chave/valor sem esquema rígido.
- **Azure Disks:** Discos em bloco anexados a VMs.

### 1.3. Camadas de Acesso (Access Tiers)

| Camada | Frequência | Retenção Mínima | Custo Armazenamento vs. Acesso |
|---|---|---|---|
| **Hot** | Diária | Nenhuma | Armazenamento maior; leitura mais barata. |
| **Cool** | Pouco frequente | 30 dias | Armazenamento menor; leitura mais cara. |
| **Cold** | Rara | 90 dias | Ainda mais barato armazenar; leitura mais cara. |
| **Archive** | Muito rara / backup | 180 dias | Mais barato; exige reidratação (*restore*) antes da leitura. |

## 2. Migração e Gerenciamento de Arquivos

- **Azure Migrate:** Descoberta, avaliação e migração unificada de cargas locais.
- **Azure Data Box:** Dispositivo físico criptografado (até 80 TB no padrão) para transferências offline.
- **AzCopy:** CLI de alta performance para cópia e sincronização unidirecional.
- **Azure Storage Explorer:** Interface gráfica multiplataforma (baseada no AzCopy).
- **Azure File Sync:** Sincronização bidirecional com *Cloud Tiering* (mantém ponteiros locais para arquivos antigos e baixa sob demanda).

## 3. Identidade, Acesso e Segurança

### 3.1. Microsoft Entra ID e Conceitos Chave

- Gerenciamento de identidades e acessos na nuvem (SSO, B2B, B2C, gestão de dispositivos).
- **Autenticação (AuthN):** Verifica quem é a identidade (credenciais, **MFA** — algo que você sabe, possui ou é).
- **Autorização (AuthZ):** Define o que a identidade pode fazer.
- **Acesso Condicional:** Avalia sinais (usuário, IP, dispositivo, app, risco) para liberar ou bloquear acesso.

### 3.2. RBAC e Defesa em Profundidade

- **Azure RBAC:** Controle granular de permissões com herança na hierarquia (grupos de gerenciamento, assinaturas, grupos de recursos, recursos).
- **Defesa em Camadas:** Isola ataques entre camadas para reduzir o raio de impacto.
- **Microsoft Defender para Nuvem:** Monitoramento, recomendações, detecção de ameaças, proteção contra malware e acesso *just-in-time* (inclui avaliação gratuita de 30 dias).

# Modulo 03 — Gerenciamento e Governança

## 1. Gerenciamento de Custos

### 1.1. Fatores que Influenciam os Custos

- **Tipos de recursos:** Os custos variam conforme o recurso e os medidores de uso associados.
- **Consumo:** Principal gerador de custos no modelo *pay-as-you-go*.
- **Manutenção:** Monitorar e desligar recursos ociosos ou subutilizados (ex.: VMs sem uso) reduz desperdícios.
- **Área geográfica:** Valores mudam por região devido a impostos locais e infraestrutura.
- **Tráfego de rede:** Entradas costumam ser gratuitas; saídas e tráfego entre recursos seguem zonas de cobrança.
- **Assinatura:** Tipo e ofertas da conta (ex.: avaliação gratuita) alteram os valores cobrados.

### 1.2. Ferramentas de Estimativa e Controle

- **Azure Marketplace:** Catálogo com mais de 10 mil soluções de terceiros certificadas (contêineres, imagens, ferramentas de deploy).
  > **Dica de Prova:** Recursos de terceiros no Marketplace não têm suporte nativo da Microsoft; em falhas, acione o suporte do fabricante.
- **Calculadora de Preços (Pricing Calculator):** Simula custos estimados por região, camada, cobrança, suporte, ofertas e preços de dev/teste (não é a fatura final).
- **Calculadora de TCO:** Compara custos da infraestrutura local (*on-premises*) com o uso do Azure.
- **Gerenciamento de Custos (Cost Management):** Relatórios de cobrança, enriquecimento de dados, orçamentos (*budgets*), alertas de limite e recomendações de economia.

### 1.3. Marcas (Tags)

- Metadados em pares **nome-valor** para organizar recursos (ex.: centro de custos, ambiente, dono).
- Facilitam relatórios financeiros e taxonomias.
  > **Dica de Prova:** Tags **não são obrigatórias** e **não são herdadas** automaticamente.

---

## 2. Governança e Conformidade

### 2.1. Azure Policy

- Aplica padrões organizacionais e avalia conformidade em escala sobre **recursos** (não sobre usuários).
- **Precedência:** Sobrepõe-se a permissões de acesso — mesmo um **Owner** não cria recursos em regiões ou tipos bloqueados pela política.
- **Escopo e herança:** Atua em grupos de gerenciamento, assinaturas e grupos de recursos, propagando-se aos níveis inferiores.
- **Avaliação e remediação:** Audita recursos existentes, bloqueia criações fora do padrão e aplica correções (ex.: inserir tags).

### 2.2. Bloqueios de Recursos (Resource Locks)

- Protegem recursos contra exclusão ou modificação acidental em assinaturas, grupos de recursos ou itens individuais.
  > **Dicas de Prova:**
  > - Bloqueios **são herdados** no grupo de recursos (ao contrário das tags).
  > - Um bloqueio de exclusão não impede mover o bloqueio para outro grupo de recursos.

### 2.3. Portal de Confiança do Serviço (Service Trust Portal)

- Repositório central com relatórios de auditoria independentes, certificações, protocolos e documentação de conformidade da Microsoft.
- Atende equipes jurídicas, auditoria, órgãos reguladores e arquitetura (ex.: apoio a exceções regulatórias, residência de dados e criptografia).

### 2.4. Microsoft Purview

- Conjunto voltado a segurança, risco e conformidade de dados em ambientes locais, multinuvem, SaaS e Microsoft 365/IA.
- Inclui descoberta automatizada, classificação de dados sensíveis, linhagem de dados, DLP, retenção e *Compliance Manager*.
- **Nota de atualização (fim de 2026):** A frente de Governança de Dados do Purview (catálogo clássico / *Unified Catalog*) teve descontinuação anunciada com fim de suporte em 12 de novembro de 2027; o foco contínuo permanece em segurança e conformidade (com catálogo migrando para o ecossistema Microsoft Fabric / OneLake).
- **Foco em provas:** Em administração de infraestrutura (AZ-104), o peso maior recai sobre **Azure Policy**, **RBAC** e **Microsoft Defender for Cloud**; o **Purview** aparece em dados sensíveis, DLP e conformidade de informações.

# Modulo 03 — Gerenciamento e Governança

## 1. Gerenciamento de Custos

### 1.1. Fatores que Influenciam os Custos

- **Tipos de recursos:** Os custos variam conforme o recurso e os medidores de uso associados.
- **Consumo:** Principal gerador de custos no modelo *pay-as-you-go*.
- **Manutenção:** Monitorar e desligar recursos ociosos ou subutilizados (ex.: VMs sem uso) reduz desperdícios.
- **Área geográfica:** Valores mudam por região devido a impostos locais e infraestrutura.
- **Tráfego de rede:** Entradas costumam ser gratuitas; saídas e tráfego entre recursos seguem zonas de cobrança.
- **Assinatura:** Tipo e ofertas da conta (ex.: avaliação gratuita) alteram os valores cobrados.

### 1.2. Ferramentas de Estimativa e Controle

- **Azure Marketplace:** Catálogo com mais de 10 mil soluções de terceiros certificadas (contêineres, imagens, ferramentas de compilação e *deploy*).
  > **Dica de Prova:** Recursos de terceiros no Marketplace não têm suporte nativo da Microsoft; em falhas, acione o suporte do fabricante.
- **Calculadora de Preços (Pricing Calculator):** Simula custos estimados por região, camada, cobrança, suporte, ofertas e preços de dev/teste (não é a fatura final).
- **Calculadora de TCO:** Compara custos da infraestrutura local (*on-premises*) com o uso do Azure.
- **Gerenciamento de Custos (Cost Management):** Relatórios de cobrança, enriquecimento de dados, orçamentos (*budgets*), alertas de limite e recomendações de economia.

### 1.3. Marcas (Tags)

- Metadados em pares **nome-valor** para organizar recursos em taxonomias (ex.: centro de custos, ambiente, dono).
- Facilitam relatórios financeiros e consolidação de cobrança.
  > **Dica de Prova:** Tags **não são obrigatórias** e **não são herdadas** automaticamente.

---

## 2. Governança e Conformidade

### 2.1. Azure Policy

- Aplica padrões organizacionais e avalia conformidade em escala sobre **recursos** (não sobre usuários).
- **Precedência:** Sobrepõe-se a permissões de acesso — mesmo um **Owner** não cria recursos em regiões ou tipos bloqueados pela política.
- **Escopo e herança:** Atua em grupos de gerenciamento, assinaturas e grupos de recursos, propagando-se aos níveis inferiores.
- **Avaliação e remediação:** Audita recursos existentes, bloqueia criações fora do padrão e aplica correções (ex.: inserir tags).

### 2.2. Bloqueios de Recursos (Resource Locks)

- Protegem recursos contra exclusão ou modificação acidental em assinaturas, grupos de recursos ou itens individuais.
  > **Dicas de Prova:**
  > - Bloqueios **são herdados** no grupo de recursos (ao contrário das tags).
  > - Um bloqueio de exclusão não impede mover o bloqueio para outro grupo de recursos.

### 2.3. Portal de Confiança do Serviço (Service Trust Portal)

- Repositório central com relatórios de auditoria independentes, certificações, protocolos e documentação de conformidade da Microsoft.
- Atende equipes jurídicas, auditoria, órgãos reguladores e arquitetura (ex.: apoio a exceções regulatórias, residência de dados e criptografia).
- **Foco de prova:** No AZ-900, diferencia-se do *Trust Center* (visão geral) e do **Microsoft Purview** (governança/segurança de dados). No AZ-104, apoia evidências de conformidade e decisões de arquitetura.

### 2.4. Microsoft Purview

- Conjunto voltado a segurança, risco e conformidade de dados em ambientes locais, multinuvem, SaaS e Microsoft 365/IA.
- Inclui descoberta automatizada, classificação de dados sensíveis, linhagem de dados, DLP, retenção e *Compliance Manager*.
- **Nota de atualização (fim de 2026):** A frente de Governança de Dados do Purview (catálogo clássico / *Unified Catalog*) teve descontinuação anunciada com fim de suporte em 12 de novembro de 2027; o foco contínuo permanece em segurança e conformidade (com catálogo migrando para o ecossistema Microsoft Fabric / OneLake).
- **Foco em provas:** Em administração de infraestrutura (AZ-104), o peso maior recai sobre **Azure Policy**, **RBAC** e **Microsoft Defender for Cloud**; o **Purview** entra em dados sensíveis, DLP e conformidade de informações.

---

## 3. Ferramentas de Implantação de Recursos

- **Interfaces de acesso:** Portal do Azure, Azure CLI, PowerShell, REST APIs e SDKs.

### 3.1. Azure Arc

- Estende o plano de controle e a governança do Azure para recursos fora do Azure, como servidores *on-premises*, borda (*edge*) e outras nuvens (ex.: AWS e GCP).
- Permite aplicar políticas nativas da Microsoft (como **Azure Policy**), RBAC, monitoramento e inventário unificado nesses ambientes externos.
  > **Dica de Prova:** O Azure Arc **não** substitui a gestão nativa de recursos que já estão dentro do Azure; o foco dele é trazer recursos externos para a mesma governança.

### 3.2. Azure Resource Manager (ARM)

- Camada de gerenciamento centralizada do Azure que recebe, autentica, autoriza e encaminha todas as requisições para criar, atualizar ou excluir recursos.
- Padroniza o comportamento entre **Portal do Azure**, **Azure CLI**, **PowerShell**, **REST APIs** e **SDKs** — toda solicitação passa pela mesma API de controle.
- Integra governança em cada operação: valida **Azure RBAC**, avalia **Azure Policy**, respeita **bloqueios de recursos** e registra **tags** no ciclo de vida dos recursos.
- Suporta **Infraestrutura como Código (IaC)** por sintaxe declarativa com **ARM templates** (JSON) e **Bicep** para implantações repetíveis e consistentes.
  > **Dica de Prova:** O ARM atua como o ponto único de entrada (plano de controle) que traduz comandos de qualquer ferramenta em chamadas aos provedores de recursos (ex.: `Microsoft.Compute`, `Microsoft.Storage`), garantindo consistência e conformidade.

### 3.3. Infraestrutura como Código (IaC), Modelos do ARM e Bicep

- **Infraestrutura como Código (IaC):** Provisiona e configura ambientes por código, garantindo consistência na implantação e gerenciamento em escala em todo o ecossistema de nuvem.
- **Modelos do ARM (ARM Templates):** Arquivos **JSON** com **sintaxe declarativa** (você descreve o estado final desejado, sem escrever comandos imperativos passo a passo) para implantar recursos no Azure.
  - **Características:** Resultados repetitivos (idempotência), orquestração de dependências, composição em arquivos modulares, validação pré-implantação integrada e exportação de modelos a partir de recursos existentes.
- **Bicep:** Linguagem específica de domínio (DSL) nativa da Microsoft com sintaxe mais limpa e legível que o JSON puro para automação de recursos.
  > **Dica de Prova:** O **Bicep** não substitui o **Azure Resource Manager** — ele compila para modelos ARM e atua como camada de abstração mais amigável para escrever e manter implantações.

---

## 4. Ferramentas de Monitoramento

### 4.1. Assistente do Azure (Azure Advisor)

- Analisa recursos implantados e gera recomendações baseadas em boas práticas para otimizar o ambiente.
- **Pilares:** Confiabilidade, Segurança, Desempenho, Custo e Excelência operacional.
- Ajuda a identificar desvios de conformidade e oportunidades de ajuste antes de incidentes.

### 4.2. Integridade do Serviço do Azure (Azure Service Health)

- Conjunto de visões que informa o estado operacional da plataforma em diferentes níveis de escopo:
  - **Status do Azure:** Visão global da integridade de todos os serviços em todas as regiões.
  - **Integridade do Serviço (*Service Health*):** Visão personalizada dos serviços e regiões que você utiliza (ignora incidentes em áreas não usadas).
  - **Integridade do Recurso (*Resource Health*):** Estado individual de cada recurso específico do seu ambiente.

### 4.3. Azure Monitor

- Coleta, analisa e reage a dados de telemetria de recursos na nuvem e em ambientes locais (*on-premises*).
- Maximiza disponibilidade e desempenho por meio de métricas, logs, alertas e automação.

> **Dica de Prova:** **Advisor** = recomendações proativas; **Status do Azure** = visão global; **Service Health** = impacto na sua conta; **Resource Health** = um recurso específico; **Monitor** = telemetria, métricas e alertas.