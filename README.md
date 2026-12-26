# Resumo do Lab — Introdução à Computação em Nuvem

Este repositório contém o resumo das lições aprendidas durante o desenvolvimento do lab de Introdução à Computação em Nuvem na Digital Innovation One (DIO).

## O que é Computação em Nuvem

Computação em Nuvem é a entrega de recursos de TI (servidores, armazenamento, bancos de dados, redes, software) sob demanda pela internet, com cobrança baseada no consumo. A ideia central é **deixar de manter infraestrutura própria** e passar a consumir esses recursos como um serviço de um provedor (Azure, AWS, GCP), pagando apenas pelo que usa.

## Modelo Baseado em Consumo (Pay-as-you-go)

O modelo financeiro predominante em nuvem é o **baseado em consumo**. Principais vantagens que estudei:

- **Sem custo inicial com hardware** — não é necessário comprar servidores físicos.
- **Melhor previsão de custos** — o valor acompanha o uso real.
- **Pagamento por recursos utilizados** — paga-se somente pelo que é consumido (CPU, memória, armazenamento, tráfego).
- **Escalabilidade elástica** — pode-se aumentar ou reduzir os recursos de acordo com a demanda.

## Modelos de Nuvem

### Nuvem Pública
Recursos e serviços de computação disponibilizados por um provedor terceiro para múltiplas empresas e usuários pela internet. É o modelo com **melhor custo-benefício para a maioria dos casos**, pois o cliente não precisa se preocupar com manutenção de hardware.

### Nuvem Privada
Ambiente dedicado a **uma única organização**, onde os recursos não ficam disponíveis para usuários fora dela. Pode ser hospedado em datacenter próprio ou por terceiros. É indicado quando há **alta exigência de segurança, compliance ou controle**.

### Nuvem Híbrida
Combina **nuvem pública e nuvem privada** no mesmo ambiente, permitindo que dados e aplicações sejam compartilhados entre elas. É útil quando parte do sistema precisa de maior controle (nuvem privada) e outra parte precisa de escala e custo baixo (nuvem pública).

### Multicloud
Uso de **mais de um provedor** de nuvem pública ao mesmo tempo (por exemplo, Azure + AWS), geralmente para evitar vendor lock-in ou aproveitar o melhor de cada plataforma.

## Modelos de Serviço (IaaS, PaaS, SaaS)

| Modelo | O que o provedor gerencia | O que o cliente gerencia | Exemplo |
|---|---|---|---|
| **IaaS** (Infrastructure as a Service) | Hardware, virtualização, rede | SO, runtime, aplicação, dados | Azure Virtual Machines |
| **PaaS** (Platform as a Service) | Hardware, SO, runtime | Aplicação, dados | Azure App Service |
| **SaaS** (Software as a Service) | Tudo | Apenas o uso | Microsoft 365, Gmail |

## Principais Aprendizados

- A nuvem transformou o custo de TI de **CAPEX** (investimento em hardware) para **OPEX** (despesa operacional).
- A escolha entre pública, privada, híbrida ou multicloud depende dos requisitos de **segurança, custo, performance e compliance** do negócio.
- Elasticidade e escalabilidade são diferenças fundamentais entre nuvem e infraestrutura tradicional.
- Entender o modelo baseado em consumo é essencial para **otimizar custos** em projetos reais.

## Próximos Passos

Aprofundar nos serviços principais do **Microsoft Azure** (Virtual Machines, App Service, Blob Storage, SQL Database) e obter a certificação **AZ-900 (Microsoft Azure Fundamentals)**.

---

**Autor:** Iury Rodrigues Correia de Siqueira — [@IURYRCS](https://github.com/IURYRCS)
