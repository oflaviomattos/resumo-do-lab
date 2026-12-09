# Microsoft Azure AZ-900 — Resumo de Computação em Nuvem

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