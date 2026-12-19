<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img alt="Setel Tecnologia — Curitiba, PR" src="./assets/header-light.svg" width="100%" />
</picture>

<br />

Somos de **Curitiba, PR**, e desenvolvemos software para empresas de segurança eletrônica, engenharia de campo, telecomunicações e administração condominial.

Nosso trabalho nasceu da necessidade prática de substituir planilhas soltas e integrar, em uma única base, o ciclo real de operação: orçamento técnico, estoque reservado para obra, ordens de serviço em campo, faturamento e contratos recorrentes.

> Os repositórios principais são privados por conterem código proprietário. Este perfil reúne o andamento dos projetos, capturas reais de telas em ambiente de demonstração e repositórios públicos com exemplos técnicos e integrações.

---

## O que estamos construindo

| Projeto | Estágio atual | Descrição |
| :--- | :--- | :--- |
| **ERP interno (ERPSetel)** | Em uso interno / homologação | Operação da própria Setel: comercial, compras, almoxarifado, financeiro, fiscal (NF-e/NFS-e/Pix) e engenharia de campo. |
| **Setel One** | Em desenvolvimento ativo | Plataforma multi-empresa para integradoras e prestadoras de serviço, com ativação modular por plano e gestão de usuários. |
| **Projetos de CFTV** | Funcional (em evolução) | Desenho de plantas de câmeras sobre mapa de satélite ou planta baixa com cálculo de alcance, cabeamento, carga PoE e lista de materiais. |
| **Gestão condominial e portaria** | Em homologação | Contratos recorrentes, preventivas, postos/rondas, registro de portaria (visitantes, Uber/99, iFood e encomendas), área do síndico e webhook para câmeras LPR/faciais. |

---

## Capturas reais (ambiente de demonstração)

*Todas as telas abaixo foram capturadas diretamente do sistema em execução usando dados fictícios.*

### Painel principal — Setel One
<img src="./assets/screenshots/setel-one-dashboard.png" alt="Painel principal Setel One" width="100%" />

### Projetos de CFTV (planta, cones de visão, cabeamento e orçamento)
<img src="./assets/screenshots/cftv-projetos.png" alt="Projetos de CFTV Setel One" width="100%" />

### Controle de portaria (visitantes, aplicativos, encomendas e integração de câmeras)
<img src="./assets/screenshots/portaria-controle.png" alt="Controle de Portaria Setel One" width="100%" />

---

## Visão geral da arquitetura

```mermaid
flowchart LR
    UI["Setel One Web UI<br/>(Interface modular)"] --> API["Frappe / ERPNext v16<br/>(APIs REST + RBAC)"]
    CAM["Câmeras LPR / Leitores Faciais<br/>(Intelbras, Hikvision, Control iD)"] -->|Webhook HTTP + Token| API
    APP["App Técnico em Campo<br/>(OS, GPS, Checklists)"] -->|API REST| API
    API --> DB[("MariaDB<br/>(Base isolada por cliente)")]
    API --> CACHE[("Redis<br/>(Cache e filas)")]
```

---

## Repositórios públicos

- [`setel-portaria-webhook-examples`](https://github.com/SetelTec/setel-portaria-webhook-examples) — Exemplos funcionais em Python, Node.js e cURL + JSON Schema para integrar câmeras LPR e leitores faciais ao webhook de portaria.

## Tecnologias utilizadas

`Python` · `JavaScript` · `Frappe` · `ERPNext` · `MariaDB` · `Redis` · `Docker` · `Nginx` · `Linux`

## Contato

- **Localização:** Curitiba, PR — Brasil
- **E-mail técnico / comercial:** `ti@seteltecnologia.com.br`
