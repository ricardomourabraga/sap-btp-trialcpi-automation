# SAP BTP TRIALCPI Automation

Automacao completa do provisionamento de um ambiente SAP Integration Suite em contas **SAP BTP Trial**, executado diretamente no **Google Colab** sem necessidade de instalacao local.

## O que este projeto faz

Provisiona automaticamente um ambiente completo de SAP Integration Suite (CPI) em uma conta Trial do SAP BTP, incluindo:

- Subaccount dedicada **TRIALCPI** via Terraform
- Cloud Foundry Environment + Space **dev**
- Subscription do **Integration Suite**
- Ativacao das **6 capabilities** do IS
- Atribuicao automatica de todas as **roles**

## Fluxo das 17 Celulas

| Celula | Descricao | Tecnologia |
|--------|-----------|------------|
| 1 | Instalar Terraform 1.14.8 | bash |
| 2 | Instalar btp CLI 2.106.1 | bash |
| 3 | Criar estrutura de diretorios | Python |
| 4 | Informar credenciais BTP | Python |
| 5-7 | Gerar arquivos Terraform | Python + HCL |
| 8 | Login btp CLI + Global Account | Python |
| 9 | Limpar subaccount TRIALCPI existente | Python |
| 10 | Gerar tfvars + terraform init | Python |
| 11 | Criar subaccount via terraform apply | Terraform |
| 12 | Salvar state em JSON + .env | Python |
| 13 | Criar CF Environment + Space dev | Python + cf CLI |
| 14 | Instalar Integration Suite | Python + btp CLI |
| 15 | Atribuir roles base | Python + btp CLI |
| 16 | Ativar capabilities + roles completas | Python + btp CLI |
| 17 | Resumo final com links de acesso | Python |

## Como usar

1. Acesse [Google Colab](https://colab.research.google.com)
2. Faca upload do arquivo `SAP_BTP_TRIALCPI_Automation_v2.ipynb`
3. Execute **Runtime > Run all**
4. Informe suas credenciais SAP BTP na Celula 4
5. Na Celula 16, siga as instrucoes para ativar as capabilities manualmente no IS

## Pre-requisitos

- Conta **SAP BTP Trial** ativa: https://account.hanatrial.ondemand.com
- Conta **Google** para usar o Colab

## Decisoes de arquitetura

### Por que o entitlement nao usa Terraform?
Em contas Trial, o entitlement `integrationsuite-trial` ja esta pre-configurado na Global Account pela SAP. O Terraform nao consegue criar entitlements que nao existem no contrato — apenas distribui os existentes. Por isso usamos `btp assign accounts/entitlement` via btp CLI.

### Por que a Celula 9 remove subscriptions antes de deletar?
A API do BTP retorna erro `70012/409` se a subaccount tiver subscriptions ativas. O script remove automaticamente todas antes de prosseguir com a delecao.

### Por que a ativacao de capabilities e semi-manual?
A API interna do IS requer um token XSUAA com escopo especifico do tenant, que so e gerado apos as capabilities estarem ativas — uma dependencia circular. O Selenium/Playwright resolveria isso mas adiciona complexidade de manutencao alta. A solucao atual pausa o Colab, guia o usuario com link direto e retoma automaticamente apos detectar as capabilities via contagem de role collections.

## Tecnologias utilizadas

- [Terraform](https://terraform.io) + [SAP BTP Provider](https://registry.terraform.io/providers/SAP/btp)
- [SAP btp CLI](https://help.sap.com/docs/btp/sap-business-technology-platform/btp-cli)
- [Cloud Foundry CLI](https://docs.cloudfoundry.org/cf-cli/)
- Python 3 (subprocess, requests, json, getpass)
- Google Colab

## Estrutura de arquivos gerada no Colab

```
/content/btp-trialcpi/
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars
└── config/
    ├── state.json
    └── .env
```

## Versoes

| Ferramenta | Versao |
|------------|--------|
| Terraform | 1.14.8 |
| btp CLI | 2.106.1 |
| SAP/btp Provider | ~> 1.20 |

## Licenca

MIT
