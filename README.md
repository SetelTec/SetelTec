<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg?v=2">
  <img alt="Setel Tecnologia — Setel One · Engenharia de Campo, Segurança Eletrônica e ERP" src="assets/banner-light.svg?v=2" width="100%">
</picture>

<p align="center">
  <img alt="Vue 3" src="https://img.shields.io/badge/Vue%203-111820?style=flat-square&logo=vuedotjs&logoColor=10b981">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-111820?style=flat-square&logo=javascript&logoColor=10b981">
  <img alt="Python" src="https://img.shields.io/badge/Python-111820?style=flat-square&logo=python&logoColor=10b981">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-111820?style=flat-square&logo=springboot&logoColor=10b981">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-111820?style=flat-square&logo=rust&logoColor=10b981">
  <img alt="MariaDB" src="https://img.shields.io/badge/MariaDB-111820?style=flat-square&logo=mariadb&logoColor=10b981">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-111820?style=flat-square&logo=docker&logoColor=10b981">
  <img alt="Curitiba · PR" src="https://img.shields.io/badge/Curitiba%20%C2%B7%20PR-10b981?style=flat-square&labelColor=111820">
</p>

A **Setel Tecnologia**, de Curitiba/PR, constrói software para empresas de segurança eletrônica, engenharia de campo, telecomunicações e gestão condominial. Negócios em que venda, instalação e contrato recorrente precisam falar a mesma língua.

O **Setel One** integra do orçamento técnico ao faturamento recorrente em uma única base operacional. O que o comercial aprova chega ao campo, ao estoque e ao financeiro sem redigitação.

## Ecossistema Setel One

| Domínio | Módulo | O que entrega na operação |
| :--- | :--- | :--- |
| Operação | **OS em Campo** | Ordens de serviço com precificação automática por região e contrato, checklist técnico, fotos privadas e assinatura digital. |
| Comercial | **CRM & Comercial** | Funil de oportunidades, orçamentos técnicos em PDF e conversão da proposta em operação. |
| Suprimentos | **Estoque & WMS** | Endereçamento, reserva para obra, movimentações, inventário, recebimento e rastreio por número de série. |
| Engenharia | **Projetos de CFTV** | Gestão técnica de projetos, câmeras IP, gateways e eventos. |
| Condomínios | **Gestão Condominial** | Contratos recorrentes, planos preventivo e completo e histórico por condomínio. |
| Pessoas | **UNI SETEL** | Universidade corporativa com trilhas, aulas, provas e certificados. |
| Governança | **Central de Alçadas** | Limites por cargo e fila única de aprovações com trilha de auditoria. |
| Administração | **Financeiro & Fiscal** | Faturamento, boletos e Pix, plano de contas, NF-e/NFS-e e conciliação. |
| Administração | **Patrimônio & Ativos** | Controle de ativos fixos, ferramentas, EPIs, chips M2M e depreciação. |
| Mobilidade | **Apps Móveis** | Aplicativos dedicados para técnicos em campo e equipe comercial. |

## Visão da plataforma

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <a href="assets/screenshots/setel-one-dashboard.png"><img src="assets/screenshots/setel-one-dashboard.png" alt="Tela Hoje do Setel One no tema Setel Executive" width="100%"></a>
      <br><sub><b>Hoje</b> — indicadores, pendências e caixa projetado em uma tela.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="assets/screenshots/cftv-projetos.png"><img src="assets/screenshots/cftv-projetos.png" alt="Construtor de projetos de CFTV com lista de materiais" width="100%"></a>
      <br><sub><b>Projetos de CFTV</b> — planta, cobertura das câmeras, cabeamento e lista de materiais em painel retrátil.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="assets/screenshots/os-campo.png"><img src="assets/screenshots/os-campo.png" alt="Quadro de despacho de ordens de serviço" width="100%"></a>
      <br><sub><b>OS em Campo</b> — despacho das ordens de serviço por situação, técnico e prioridade.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="assets/screenshots/financeiro.png"><img src="assets/screenshots/financeiro.png" alt="Financeiro gerencial no tema claro" width="100%"></a>
      <br><sub><b>Financeiro</b> — fluxo projetado, inadimplência e receita recorrente, no tema claro.</sub>
    </td>
  </tr>
</table>

<sub>Telas do Setel One com dados fictícios de demonstração.</sub>

## Arquitetura

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/arch-dark.svg">
  <img alt="Arquitetura: Setel One Web (Vue 3 e JavaScript) e apps móveis consomem a API em Python, Spring Boot e Rust, com MariaDB, Redis e Docker" src="assets/arch-light.svg" width="100%">
</picture>

## Repositórios públicos e contato

- [`setel-portaria-webhook-examples`](https://github.com/SetelTec/setel-portaria-webhook-examples) — exemplos de integração por webhook para portaria.
- Contato: [ti@seteltecnologia.com.br](mailto:ti@seteltecnologia.com.br)
