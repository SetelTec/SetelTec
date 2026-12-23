<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Setel Tecnologia" src="assets/banner-light.svg">
</picture>

# Setel Tecnologia

Empresa de Curitiba/PR com atuação em engenharia de campo, segurança eletrônica e CFTV.

## Tecnologias

`Vue 3` · `Python` · `Frappe` · `MariaDB` · `Docker`

## Setel One

O Setel One é a nossa plataforma de gestão operacional. Ela é organizada em módulos que atendem o trabalho de campo, o relacionamento comercial e a administração.

## Módulos

### Operação e engenharia

- **OS em Campo:** ordens de serviço com precificação automática, checklist e assinatura digital
- **Projetos de CFTV**
- **Condomínios**

### Comercial e suprimentos

- **CRM**
- **Estoque/WMS**

### Gestão e administração

- **Central de Alçadas**
- **Financeiro/Fiscal**
- **Patrimônio**
- **UNI SETEL**

### Apps móveis

- **OS Campo**
- **Comercial**

## Arquitetura

```mermaid
flowchart LR
    WEB["Interface web<br/>Vue 3"] --> API["Aplicação e APIs<br/>Python / Frappe"]
    APPS["Apps móveis<br/>OS Campo e Comercial"] --> API
    API --> DB[("MariaDB")]
```

A interface web e os aplicativos móveis consomem as APIs da aplicação, desenvolvida em Python sobre o framework Frappe, com persistência em MariaDB. O ambiente é conteinerizado com Docker.
