# Onboarding da empresa (MANAGER)

Documentação técnica do cockpit de implantação para administrador de empresa no `APP_TYPE=MANAGER`.

**Issue de origem:** [ui-manager#11](https://github.com/ControleOnline/ui-manager/issues/11)  
**Rota:** `/manager/onboarding` (path de rota: `onboarding`, componente `OnboardingPage`)  
**Escopo desta entrega:** rascunho local isolado por empresa + usuário; **sem** persistência em API/banco/ERP.

## Objetivo

Substituir abordagens anteriores de onboarding genérico por um fluxo próprio do MANAGER que:

- diagnostica a operação da empresa de forma progressiva;
- orienta a ativação dos **módulos reais** do ERP (sem recriá-los);
- não se torna menu interno geral nem duplica regras de negócio.

O onboarding **orquestra**; os módulos do ERP **executam**.

## Visão de módulo (`APP_TYPE`)

| Aspecto | Detalhe |
| --- | --- |
| Visão | `MANAGER` (governança operacional da empresa) |
| Público | Proprietário / diretor / gestor da empresa (`OWNER`, `DIRECTOR`, `MANAGER`, `ADMIN` e equivalentes) |
| Pré-visualização | `ROLE_SUPER` apenas como modo `preview` (não confere administração da empresa por si só) |
| Fora de escopo nesta tela | SHOP, POS operacional de cobrança local, CRM comercial, criação de entidades ERP |

Referência de fronteiras: [MODOS_OPERACAO.md](https://github.com/ControleOnline/app-community/blob/master/MODOS_OPERACAO.md) (MANAGER não deve virar cópia do POS nem concentrar cadastros que pertencem a outros domínios).

## Arquitetura e fronteiras

```
┌─────────────────────────────────────────┐
│  OnboardingPage (ui-manager)            │
│  - diagnóstico progressivo (steps)      │
│  - rascunho localStorage isolado        │
│  - jornada condicional + capacidades    │
└──────────────┬──────────────────────────┘
               │ orquestra / aponta
               ▼
┌─────────────────────────────────────────┐
│  Módulos reais (não recriados aqui)     │
│  • ui-people / My Companies             │
│  • ui-orders (PDV, mesas, comandas)     │
│  • ui-ppc (PCP / KDS)                   │
│  • ui-products (cardápio)               │
│  • ui-common / Devices                  │
│  • ui-logistic (delivery)               │
└─────────────────────────────────────────┘
```

### Regras arquiteturais (obrigatórias)

- PDV, PCP, catálogo, devices, filas, pedidos, **mesas** e **comandas** não são reimplementados dentro do onboarding.
- Mesa e comanda permanecem **domínios distintos**.
- Ações futuras de “configurar/testar” devem navegar para o fluxo real com empresa (e device, quando aplicável) já selecionados.
- Nenhuma escrita no banco remoto / `co_staging` nesta fase.
- Não altera SHOP, APIs de domínio nem modelos de negócio.

## Acesso e permissões

Arquivo: `src/react/pages/onboarding/onboardingPermissions.js`

| Função | Comportamento |
| --- | --- |
| `canAccessOnboarding(user, company)` | `allowed: true, mode: 'admin'` se administrador da empresa; `mode: 'preview'` se `ROLE_SUPER`; senão bloqueado |
| `isCompanyAdministrator` | Roles de link/empresa: `OWNER`, `DIRECTOR`, `MANAGER`, `ADMIN` (+ equivalentes PT) |
| Usuário comum | Não acessa o fluxo (tela de bloqueio + voltar) |

A rota **não** é adicionada como card do menu geral do MANAGER; o administrador de empresa nova/pendente chega via navegação direta para `/manager/onboarding`.

## Rascunho local (isolamento)

Arquivo: `src/react/pages/onboarding/onboardingDraft.js`

- Prefixo: `co.onboarding.draft.v1`
- Chave: `co.onboarding.draft.v1:{companyId}:{userId}`
- Storage: `localStorage` apenas (sem sync de API)
- Estrutura principal do draft:

```js
{
  version: 1,
  step: 0,
  establishment: { name, responsible, zDay },
  activity: { structure, notes },
  operations: { salon, counter, pickup, deliveryOwn, deliveryThird, pcp },
  floor: { tables, tabs, waiters, tabletOnTable },
  team: { notes, devicesInventory },
  catalog: { menuSource, salesChannels },
  updatedAt
}
```

Funções: `createEmptyDraft`, `loadDraft`, `saveDraft`, `clearDraft`, `draftStorageKey`.

A UI exibe banner explícito: *“Este onboarding é um diagnóstico local. Nada é gravado no ERP, banco ou API nesta fase — apenas rascunho no dispositivo (empresa + usuário).”*

## Steps do diagnóstico

Ordem fixa na UI (`STEPS`):

1. **Estabelecimento** — nome, responsável, Z-Day  
2. **Atividade** — estrutura e notas  
3. **Operação** — toggles: salão, balcão, retirada, delivery próprio/terceirizado, PCP  
4. **Salão** — mesas, comandas, garçons, tablet em mesa (domínios distintos)  
5. **Equipe** — notas de equipe + inventário inicial de devices  
6. **Cardápio** — origem do cardápio e canais de venda  
7. **Jornada** — resumo condicional + capacidades

## Jornada condicional e capacidades

Arquivo: `src/react/pages/onboarding/onboardingJourney.js`

### `buildJourney(draft)`

Monta passos de ativação conforme respostas:

| Condição no draft | Passo de jornada | Module hint |
| --- | --- | --- |
| sempre | Dados do estabelecimento | `ui-people / My Companies` |
| salon / tables / tabs | Salão: mesas e comandas | `orders` (table/tab domains — distinct) |
| counter / pickup | Balcão e retirada | `ui-orders / PDV` |
| deliveryOwn / deliveryThird | Delivery próprio ou terceirizado | `ui-logistic` |
| pcp | Produção / PCP / KDS | `ui-ppc` |
| sempre | Inventário inicial de devices | `ui-common / Devices` |
| sempre | Origem do cardápio e canais | `ui-products` |

### Capacidades (`CAPABILITIES`)

| id | Label | status padrão | módulo |
| --- | --- | --- | --- |
| pdv | PDV / Checkout | available | ui-orders / PdvPage |
| pcp | PCP / KDS | available | ui-ppc |
| catalog | Cardápio / Produtos | available | ui-products |
| devices | Devices | available | ui-common / Devices |
| tables | Mesas | evolving | orders / table domain |
| tabs | Comandas | evolving | orders / tab domain |
| delivery | Delivery | available | ui-logistic |
| menu_import | Importação de cardápio | not_contracted | future |

`capabilityStatusForDraft` destaca (highlight) conforme toggles do draft (PCP, delivery, mesas, comandas). Status **não** indica funcionalidade pronta quando `not_contracted` ou `evolving`.

## Componentes e testes

| Artefato | Caminho |
| --- | --- |
| Página | `src/react/pages/onboarding/OnboardingPage.js` |
| Estilos | `src/react/pages/onboarding/onboarding.styles.js` |
| Draft | `src/react/pages/onboarding/onboardingDraft.js` |
| Jornada | `src/react/pages/onboarding/onboardingJourney.js` |
| Permissões | `src/react/pages/onboarding/onboardingPermissions.js` |
| Rota | `src/react/router/routes.js` → `name: 'OnboardingPage'`, `path: 'onboarding'` |
| Unit tests | `src/tests/react/pages/onboarding/*.test.js` (permissions, draft isolation, journey, capabilities) |

Critérios de aceite cobertos pelos testes: permissão, redirecionamento/bloqueio, jornada condicional, isolamento do rascunho, ausência de escrita remota.

## Fora de escopo (próximas tasks)

- Persistência do onboarding na API  
- Criação de usuário SuperSanta / entidades ERP  
- Importação real de cardápio  
- Abertura/teste de PDV real por device  
- Configuração/teste de PCP/KDS  

## Links relacionados

- Repositório: [ControleOnline/ui-manager](https://github.com/ControleOnline/ui-manager)  
- Issue: [#11](https://github.com/ControleOnline/ui-manager/issues/11)  
- Home desta wiki: [Home](Home)  
- App Home: [app-community/wiki](https://github.com/ControleOnline/app-community/wiki)  
- MODOS_OPERACAO: [app-community/MODOS_OPERACAO.md](https://github.com/ControleOnline/app-community/blob/master/MODOS_OPERACAO.md)
