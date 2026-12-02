<div align="center">

# 📍 Radar Comunitário · Zela aí

**Plataforma colaborativa para mapear e acompanhar problemas de zeladoria urbana**

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Disciplina](https://img.shields.io/badge/IFSP-Engenharia%20de%20Software-2e7d32)
![Metodologia](https://img.shields.io/badge/metodologia-Scrum-blue)
![Mapa](https://img.shields.io/badge/mapa-OpenStreetMap-7ebc6f)
![Versão](https://img.shields.io/github/v/tag/nanzinx/Radar-Comunitario?label=versão&color=lightgrey)

[Sobre](#-sobre-o-projeto) ·
[Funcionalidades](#-funcionalidades) ·
[Como funciona](#-como-funciona) ·
[Protótipo](#-protótipo) ·
[Documentação](#-documentação-do-projeto) ·
[Equipe](#-equipe) ·
[Como contribuir](#-como-contribuir)

</div>

---

## 💡 Sobre o projeto

Quem circula pela cidade vê problemas de infraestrutura todos os dias: buracos, calçadas quebradas, iluminação apagada, lixo acumulado, bueiros entupidos. O que falta é um caminho simples para que esses problemas cheguem a quem pode resolvê-los.

No **Radar Comunitário**, o cidadão registra a ocorrência com foto e localização, outros moradores confirmam o registro e todos acompanham o andamento em um **mapa público**. Os órgãos públicos recebem uma visão consolidada para priorizar as ações.

> Projeto final da disciplina **Engenharia de Software (PTBEGSW)** · ADS · IFSP Câmpus Pirituba

## ✨ Funcionalidades

| Prioridade | Funcionalidade |
| :---: | --- |
| 🔴 **Must** | Mapa interativo · Registro de ocorrência com foto e GPS · Detalhe e status · Uso com ou sem cadastro · Acessibilidade (WCAG 2.1 AA) · LGPD |
| 🟡 **Should** | Feed e filtro por tipo · Confirmação por outros moradores · Notificação de status · Painel para a prefeitura |
| 🟢 **Could** | Libras e tradução · Exportação de dados para parceiros e ONGs · Sugestão de rota |

## 🔄 Como funciona

```mermaid
flowchart LR
    A([📱 Cidadão registra<br/>foto + local]) --> B{Duplicada?}
    B -- Sim --> X([Confirma a<br/>ocorrência existente])
    B -- Não --> C[🟠 Aberta]
    C -- 3 confirmações --> D[🟡 Confirmada pela<br/>comunidade]
    D --> E[🔵 Encaminhada ao<br/>órgão público]
    E --> F[🟣 Em andamento]
    F --> G([🟢 Resolvida])
```

A cada mudança de status, quem registrou e quem confirmou a ocorrência recebem uma notificação.

<details>
<summary><b>📐 Ver os diagramas da modelagem (Etapa 4)</b></summary>
<br/>

| Casos de uso | Atividades: registrar ocorrência | Ciclo de vida da ocorrência |
| :---: | :---: | :---: |
| <img src="docs/04-modelagem/figura-1-casos-de-uso.png" width="300"/> | <img src="docs/04-modelagem/figura-2-atividades-registrar-ocorrencia.png" width="200"/> | <img src="docs/04-modelagem/figura-3-fluxograma-status.png" width="220"/> |

</details>

## 🎨 Protótipo

Protótipo de alta fidelidade feito no Figma, do primeiro acesso até o acompanhamento da ocorrência.

<div align="center">

| Início | Mapa | Nova ocorrência | Detalhes | Status |
| :---: | :---: | :---: | :---: | :---: |
| <img src="docs/05-prototipo/telas/1-inicio.png" width="140"/> | <img src="docs/05-prototipo/telas/2-mapa.png" width="140"/> | <img src="docs/05-prototipo/telas/3-nova-ocorrencia.png" width="140"/> | <img src="docs/05-prototipo/telas/4-detalhes.png" width="140"/> | <img src="docs/05-prototipo/telas/5-status.png" width="140"/> |

[![Abrir no Figma](https://img.shields.io/badge/Abrir%20o%20protótipo%20no%20Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)](https://www.figma.com/design/OUjbr12WG6dW0NhMK8obnr/Zela-A%C3%AD-%E2%80%94-Prot%C3%B3tipo?node-id=0-1)

</div>

## 🗂 Documentação do projeto

| Etapa | Conteúdo | Responsável | Situação |
| :---: | --- | --- | :---: |
| 1 | [Compreensão do problema e viabilidade](docs/01-viabilidade) | Henrique | ⏳ |
| 2 | [Processo e metodologia de desenvolvimento](docs/02-processo) | Guilherme | ⏳ |
| 3 | [Engenharia de requisitos](docs/03-requisitos) | Christian | ⏳ |
| 4 | [Modelagem e representação da solução](docs/04-modelagem) | Renan | ✅ |
| 5 | [Prototipação](docs/05-prototipo) | Grupo | ✅ |
| 6 | [Testes e validação](docs/06-testes) | A definir | ⏳ |
| 7 | [Gerência da Configuração de Software](docs/07-gcs) | Renan | ✅ |

<details>
<summary><b>📁 Estrutura do repositório</b></summary>

```
Radar-Comunitario/
├── docs/
│   ├── 01-viabilidade/
│   ├── 02-processo/
│   ├── 03-requisitos/
│   ├── 04-modelagem/      ← diagramas + arquivos de origem
│   ├── 05-prototipo/      ← telas do Figma
│   ├── 06-testes/
│   └── 07-gcs/
├── CHANGELOG.md
└── README.md
```

</details>

## 🛠 Tecnologias previstas

![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-7EBC6F?logo=openstreetmap&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?logo=figma&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)

A stack final (PostgreSQL ou MongoDB, Supabase ou Firebase) será decidida na Sprint 0, conforme descrito na Etapa 2.

## 👥 Equipe

| Integrante | Etapas |
| --- | --- |
| Henrique | 1 · Viabilidade |
| Guilherme | 2 · Processo |
| Christian | 3 · Requisitos |
| Renan Leite | 4 · Modelagem · 7 · Gerência de Configuração |

## 🤝 Como contribuir

```mermaid
gitGraph
    commit id: "estrutura inicial"
    branch etapa/01-viabilidade
    checkout etapa/01-viabilidade
    commit id: "docs: viabilidade"
    checkout main
    merge etapa/01-viabilidade id: "pull request"
    commit id: "v1.0" tag: "v1.0"
```

1. Atualize a main: `git switch main && git pull`
2. Crie a branch da sua etapa: `git switch -c etapa/01-viabilidade`
3. Faça commits seguindo o padrão abaixo
4. Envie a branch: `git push -u origin etapa/01-viabilidade`
5. Abra um **pull request** para a `main` e peça a revisão de outro integrante

<details>
<summary><b>📝 Padrão de commits</b></summary>

| Prefixo | Quando usar | Exemplo |
| --- | --- | --- |
| `docs:` | criar ou alterar documentos | `docs: adiciona análise de viabilidade` |
| `feat:` | novo artefato do protótipo | `feat: adiciona telas de registro` |
| `fix:` | corrigir algo existente | `fix: corrige ator no diagrama de casos de uso` |
| `chore:` | organizar o repositório | `chore: cria estrutura de pastas` |

</details>

---

<div align="center">
<sub>Feito pela equipe do Radar Comunitário · IFSP Pirituba · 2026</sub>
</div>
