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
```

### Organização do Código

Em vez de sobrecarregar Models ou Controllers, a regra de negócio é encapsulada em uma arquitetura orientada a **Actions** e **Services**:

- `app/Actions/{Domain}/Domain/`: lógica pura de domínio, Traits/Concerns coesas, DTOs `readonly` imutáveis e helpers.
- `app/Actions/{Domain}/FilamentActions/`: camada de adaptação de UI (modais, slide-overs, schemas de formulário e notificações).
- `app/Enums/`: mais de 20 Backed Enums em PHP 8.3 implementando contratos de UI do Filament (`HasLabel`, `HasColor`, `HasIcon`) como fonte única de verdade para rótulos, cores, ícones e transições de estado.

---

## 4. Modelo de Domínio (Diagrama Entidade-Relacionamento)

O schema relacional isola a configuração de editais, respostas de formulários dinâmicos, pontuação de avaliação por pares, auditoria de recursos e alocação de equipes pós-aprovação:

```mermaid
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
```

---

## 5. Ciclo de Vida de Inscrições e Recursos (Máquina de Estados)

As submissões aplicam validação de completude em tempo real, geração automática de protocolo e histórico auditável de contestações:

```mermaid
stateDiagram-v2
    [*] --> DRAFT: Criação / Rascunho Parcial
    DRAFT --> SUBMITTED: Validação de Completude + Protocolo
    SUBMITTED --> APPROVED: Homologação (Gestor)
    SUBMITTED --> REJECTED: Indeferimento com Justificativa
    APPROVED --> IN_ANALYSIS: Distribuição para Avaliadores
    IN_ANALYSIS --> OPEN: Classificação Final e Aprovação
    IN_ANALYSIS --> REJECTED: Indeferimento Pós-Avaliação
    REJECTED --> IN_REVIEW: Recurso Interposto (Protocolo)
    IN_REVIEW --> IN_ANALYSIS: Recurso Deferido
    IN_REVIEW --> REJECTED: Recurso Indeferido
    OPEN --> [*]: Gestão de Equipe e Execução
```

---

## 6. Principais Desafios de Engenharia e Soluções

### 1. Extração Automatizada de Dados de PDFs de Editais
- **Desafio:** gestores precisavam redigitar manualmente metadados extensos (título, subtítulo, modalidade, cotas de bolsas e descrições) após subir o PDF oficial do edital.
- **Solução:** pipeline de extração (`ExtractOpeningDocument` → `FilterExtractedData` → `ExtractPdfDataAction`) usando `Smalot\PdfParser` e heurísticas de regex priorizadas para fazer parsing, normalizar e pré-preencher campos reativos sem sobrescrever valores já editados pelo usuário.

### 2. Formulários Dinâmicos Multi-Etapas com Progresso em Tempo Real
- **Desafio:** cada edital define perguntas e anexos próprios, exigindo um motor flexível que permita salvar rascunhos parciais mas bloqueie envios finais incompletos.
- **Solução:** extensão do LaraZeus Bolt dentro de um wizard vertical em abas, com avaliadores customizados de visibilidade condicional (`EvaluateBoltFieldVisibility`) e completude por aba (`EvaluateBoltTabCompletion`) — incluindo inspeção de JSON/AST para editores rich-text Tiptap — atualizando indicadores em tempo real e persistindo respostas/anexos atomicamente via transações de *batch upsert*.

### 3. Governança de Bancas, Distribuição de Avaliadores e Fórmulas Dinâmicas
- **Desafio:** garantir avaliação por pares imparcial, equilíbrio entre avaliadores internos/externos, limite de carga por avaliador e fórmulas de pontuação customizáveis por edital.
- **Solução:**
  - **Alertas de equilíbrio da banca:** checagens automáticas avisando gestores quando o quórum mínimo ou o balanceamento interno/externo não é atingido.
  - **Distribuição manual e aleatória:** filtro de avaliadores elegíveis por áreas de conhecimento armazenadas em JSON respeitando o teto individual (`proposals_limit`).
  - **Auditabilidade jurídica:** registro de timestamp e endereço IP (`accepted_ip_address`) no aceite de convites, expiração automática de convites vencidos via comandos agendados e geração automática de Termo de Desligamento em PDF ao remover um avaliador.
  - **Motor de fórmulas configurável:** suporte a templates de avaliação, critérios ponderados e fórmulas matemáticas validadas (`EvaluationFormulaValidationService`) alimentando diretamente a tela de classificação e os PDFs oficiais.

### 4. Gestão de Equipes Pós-Aprovação e Controle de Cotas de Bolsas
- **Desafio:** após a aprovação, coordenadores precisam montar equipes de docentes e estudantes respeitando o teto de bolsas de cada edital e coletando documentação específica por chamada.
- **Solução:** fluxo de candidatura estudantil e gestão de equipe com resolução automática de vínculo (`ResolveStudentBondForTeamAction`, atribuindo status de bolsista ou voluntário conforme vagas disponíveis), upload dinâmico de documentos por edital e aprovação/rejeição individual com registro de justificativa.

### 5. Automação de Ciclo de Vida e Performance com Filas
- **Desafio:** manter status de editais sincronizados com cronogramas multi-etapas e disparar convites/notificações em lote sem travar requisições HTTP.
- **Solução:** processamento assíncrono de e-mails transacionais, notificações de status e logs de acesso no Laravel Horizon, combinado com comandos Artisan agendados (`calls:update-statuses` e `invitations:expire`) para manter consistência autônoma de estados.

---

## 7. Governança de Código e Pipeline de CI

Todo pull request é validado via GitHub Actions (`.github/workflows/laravel.yml`) garantindo padrões de produção:

- **Análise Estática:** verificação estrita de tipos e contratos com **Larastan (PHPStan)**.
- **Padronização de Código:** formatação automatizada com **Laravel Pint**.
- **Testes Automatizados:** suíte **Pest** cobrindo fluxos de autenticação, recursos Filament e interações *end-to-end* no navegador.
