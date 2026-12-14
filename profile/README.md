# Tecnologia que Cuida — Laboratório Vivo

**IFPE Campus Igarassu + TASCOM + FACEPE (Edital Compet Superior nº 14/2026)**

> Inovação em Saúde Digital aplicada à Atenção Primária à Saúde (SUS / e-SUS APS), com foco no monitoramento do **Indicador C4 (Cuidado da Pessoa com Diabetes — Portaria GM/MS nº 3.493/2024)**, priorização explicável de busca ativa e conformidade estrita com a **LGPD**.

---

### Portal Visual de Onboarding da Equipe (Acesse Primeiro!)

**[Abrir Portal Interativo da Equipe (GitHub Pages)](https://tecnologia-que-cuida-ifpe-tascom.github.io/portal-equipe/)**

No portal você encontra:
- Mapa visual dos 3 repositórios e gerador automático de comandos Git por card do Trello;
- Guia rápido do Banco Sintético PostgreSQL v2.0 (`docker compose up -d` e `.env` copiáveis);
- Explorador interativo da `vm_esus_diabetes_v2`, alerta da inversão TASCOM (`c_visita` ↔ `d_peso_altura`) e testador de parsers;
- Simulador ponta a ponta **Banco SQL → API JSON → Tela** dos 8 Indicadores do MVP;
- Checklist interativo por função para todos os 10 bolsistas.

---

### Arquitetura dos 3 Repositórios Segregados

| Repositório | Escopo | Permissão de Escrita |
| :--- | :--- | :--- |
| **`tc-dados-indicadores`** *(privado)* | Banco Sintético PostgreSQL 16 v2.0 (`vm_esus_diabetes_v2`), gabarito SQL dos 8 indicadores e fórmula determinística do score IND-08 | `@dados-ia` (José Jamerson, Polyana Giselle) |
| **`tc-mvp-painel`** *(privado)* | Monorepo `npm workspaces`: Back-end NestJS Hexagonal, Front-end React/Vite/Tailwind e contratos `@tc-ifpe/shared` | `@backend` (Guilherme, Thomaz, Jefferson) e `@frontend` (Samara, Paulo, Ryon) |
| **`tc-docs-governanca`** *(privado)* | EAP (PT0–PT4), Matriz RACI, Dicionário dos 8 Indicadores, Protocolo de Validação SUS (2 ciclos) e Valor Econômico AS-IS/TO-BE | `@governanca-qa` e `@dados-ia` (Emerson, Weydson, Samara, Polyana, Jamerson) |

---

### Conformidade LGPD (Regra Inegociável)

- **Proibição absoluta de dados reais de pacientes** em commits, Pull Requests, Issues, prints ou logs.
- Todo o desenvolvimento e QA utilizam exclusivamente o **Banco Sintético v2.0** (`300` pacientes fictícios, `900` atendimentos, role `tc_readonly` somente leitura).
