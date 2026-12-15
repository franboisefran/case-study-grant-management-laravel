<p align="right">
  <a href="./README.md">🇺🇸 English</a> · <strong>🇧🇷 Português</strong>
</p>

![Estudo de Caso Arquitetural — Plataforma Multi-Painel de Gestão de Editais](./assets/cover.png)

# Estudo de Caso: Plataforma Institucional Multi-Painel de Gestão de Editais, Propostas e Avaliações

> **Aviso de confidencialidade:** Este repositório é um estudo de caso arquitetural baseado em um sistema em produção desenvolvido para ambiente institucional. Por questões de propriedade intelectual e acordos de confidencialidade, o código-fonte permanece privado. Este documento detalha as decisões de engenharia, arquitetura modular, modelagem de domínio e desafios técnicos resolvidos ao longo do desenvolvimento.

---

## 1. Contexto e Problema de Negócio

Instituições de ensino e pesquisa gerenciam dezenas de editais de fomento, programas de bolsas e processos seletivos por semestre envolvendo múltiplos perfis (gestores, jurídico, coordenadores docentes, avaliadores internos/externos e estudantes). Fluxos descentralizados costumam gerar lacunas de auditoria, submissões incompletas, gargalos na distribuição da avaliação por pares e retrabalho manual na consolidação de rankings e atas oficiais.

Esta plataforma foi arquitetada para centralizar todo o ciclo de vida de editais e projetos em um único ecossistema auditável — da publicação do edital e submissão dinâmica de propostas até a avaliação por pares, gestão de recursos, classificação automatizada e integração das equipes aprovadas.

---

## 2. Stack Técnica e Qualidade de Engenharia

| Camada | Tecnologias e Práticas |
| :--- | :--- |
| **Core** | PHP 8.3 (`declare(strict_types=1)`), Laravel |
| **UI & Painéis** | Filament PHP (Multi-Panel), Livewire, Alpine.js, Tailwind CSS (TALL Stack) |
| **Formulários Dinâmicos** | LaraZeus Bolt (estendido com validação customizada, visibilidade condicional e progresso em tempo real) |
| **Autorização & Flags** | Spatie Laravel Permission, Filament Shield, Laravel Pennant |
| **Processamento Assíncrono** | Laravel Horizon, Queues, Mailables e Scheduled Artisan Commands |
| **Documentos & PDFs** | `Smalot\PdfParser` (extração automatizada de dados de editais), geração de PDFs oficiais (atas de homologação, rankings, termos de aceite com log de IP e termos de desligamento) e renderização AST do Tiptap |
| **Qualidade & CI/CD** | GitHub Actions rodando Larastan (PHPStan), Laravel Pint, suítes Pest (Unit, Feature e Browser Flows) e Docker |

---

## 3. Arquitetura Multi-Painel e Separação de Domínio

Para evitar vazamento de permissões e manter os fluxos de cada perfil desacoplados, a aplicação foi estruturada em **4 painéis isolados do Filament**, governados por **RBAC com 8 perfis de acesso** e habilitados dinamicamente via **Laravel Pennant**.

```mermaid
flowchart TB
    subgraph Panels["Arquitetura Multi-Painel (Filament + Pennant Feature Flags)"]
        direction LR
        Admin["Painel Admin<br/>(Gestores, Jurídico, Planejamento, Analistas)"]
        Prof["Painel Docente<br/>(Professores / Coordenadores de Projeto)"]
        Eval["Painel Avaliador<br/>(Banca Interna e Externa)"]
        Stud["Painel Discente<br/>(Bolsistas e Voluntários)"]
    end

    subgraph Core["Camada de Aplicação (Action-Oriented Architecture)"]
        Actions["Domain Actions & Concerns<br/>(Editais, Inscrições, Avaliações, Classificação, Recursos)"]
        Services["Domain Services<br/>(Fórmulas, PDFs, Parsing, Prazos, Equipes)"]
        Jobs["Filas Assíncronas (Laravel Horizon)<br/>(Notificações, Logs de Acesso, E-mails Transacionais)"]
        Cron["Comandos Agendados<br/>(Transição de Status de Editais, Expiração de Convites)"]
    end

    Panels --> Actions
    Actions --> Services
    Actions --> Jobs
    Cron --> Services

    erDiagram
    USERS ||--o{ REGISTRATIONS : "submete (coordenador)"
    USERS ||--o{ EVALUATOR_INVITATIONS : "recebe"
    USERS ||--o{ EVALUATIONS : "realiza"
    USERS ||--o{ TEAM_MEMBERS : "participa"

    CALLS ||--o{ REGISTRATIONS : "recebe"
    CALLS ||--o{ EVALUATOR_INVITATIONS : "convida banca"
    CALLS }o--|| EVALUATION_TEMPLATES : "usa modelo de nota"
    CALLS }o--|| DYNAMIC_FORMS : "define formulário"

    EVALUATION_TEMPLATES ||--o{ EVALUATION_CRITERIA : "contém"

    REGISTRATIONS ||--o{ APPEALS : "possui recursos"
    REGISTRATIONS ||--o{ EVALUATIONS : "avaliada por"
    REGISTRATIONS ||--o{ TEAM_MEMBERS : "aloca equipe"
    REGISTRATIONS ||--o| FORM_RESPONSES : "armazena respostas"

    USERS {
        bigint id PK
        string name
        string email
        json knowledge_areas
        int proposals_limit
        boolean is_external
    }

    CALLS {
        bigint id PK
        string title
        string status
        string process_type
        int scholarship_quota
        string scoring_formula
        datetime starts_at
        datetime ends_at
    }

    REGISTRATIONS {
        bigint id PK
        bigint call_id FK
        bigint user_id FK
        string protocol_number
        string status
        decimal final_score
        int ranking_position
    }

    APPEALS {
        bigint id PK
        bigint registration_id FK
        string protocol_number
        string status
        text justification
        text decision_notes
    }

    EVALUATOR_INVITATIONS {
        bigint id PK
        bigint call_id FK
        bigint evaluator_id FK
        string status
        string accepted_ip_address
        datetime accepted_at
        datetime expires_at
    }

    EVALUATIONS {
        bigint id PK
        bigint registration_id FK
        bigint evaluator_id FK
        json criteria_scores
        decimal calculated_score
        text feedback
        string status
    }

    EVALUATION_TEMPLATES {
        bigint id PK
        string name
        string formula_expression
    }

    EVALUATION_CRITERIA {
        bigint id PK
        bigint template_id FK
        string label
        decimal max_score
        decimal weight
    }

    TEAM_MEMBERS {
        bigint id PK
        bigint registration_id FK
        bigint user_id FK
        string role
        string bond_type
        string approval_status
    }

    DYNAMIC_FORMS {
        bigint id PK
        string name
        json schema
    }

    FORM_RESPONSES {
        bigint id PK
        bigint registration_id FK
        json answers
    }

    erDiagram
    USERS ||--o{ REGISTRATIONS : "submete (coordenador)"
    USERS ||--o{ EVALUATOR_INVITATIONS : "recebe"
    USERS ||--o{ EVALUATIONS : "realiza"
    USERS ||--o{ TEAM_MEMBERS : "participa"

    CALLS ||--o{ REGISTRATIONS : "recebe"
    CALLS ||--o{ EVALUATOR_INVITATIONS : "convida banca"
    CALLS }o--|| EVALUATION_TEMPLATES : "usa modelo de nota"
    CALLS }o--|| DYNAMIC_FORMS : "define formulário"

    EVALUATION_TEMPLATES ||--o{ EVALUATION_CRITERIA : "contém"

    REGISTRATIONS ||--o{ APPEALS : "possui recursos"
    REGISTRATIONS ||--o{ EVALUATIONS : "avaliada por"
    REGISTRATIONS ||--o{ TEAM_MEMBERS : "aloca equipe"
    REGISTRATIONS ||--o| FORM_RESPONSES : "armazena respostas"

    USERS {
        bigint id PK
        string name
        string email
        json knowledge_areas
        int proposals_limit
        boolean is_external
    }

    CALLS {
        bigint id PK
        string title
        string status
        string process_type
        int scholarship_quota
        string scoring_formula
        datetime starts_at
        datetime ends_at
    }

    REGISTRATIONS {
        bigint id PK
        bigint call_id FK
        bigint user_id FK
        string protocol_number
        string status
        decimal final_score
        int ranking_position
    }

    APPEALS {
        bigint id PK
        bigint registration_id FK
        string protocol_number
        string status
        text justification
        text decision_notes
    }

    EVALUATOR_INVITATIONS {
        bigint id PK
        bigint call_id FK
        bigint evaluator_id FK
        string status
        string accepted_ip_address
        datetime accepted_at
        datetime expires_at
    }

    EVALUATIONS {
        bigint id PK
        bigint registration_id FK
        bigint evaluator_id FK
        json criteria_scores
        decimal calculated_score
        text feedback
        string status
    }

    EVALUATION_TEMPLATES {
        bigint id PK
        string name
        string formula_expression
    }

    EVALUATION_CRITERIA {
        bigint id PK
        bigint template_id FK
        string label
        decimal max_score
        decimal weight
    }

    TEAM_MEMBERS {
        bigint id PK
        bigint registration_id FK
        bigint user_id FK
        string role
        string bond_type
        string approval_status
    }

    DYNAMIC_FORMS {
        bigint id PK
        string name
        json schema
    }

    FORM_RESPONSES {
        bigint id PK
        bigint registration_id FK
        json answers
    }
