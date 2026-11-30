<div align="center">

# 💎 Pérola API

**Marketplace e agendamento SaaS para salões de beleza e bem-estar em Cabo Verde 🇨🇻**

Backend em **Java 26 · Spring Boot 4 · Spring Modulith 2 · PostgreSQL 18**, desenhado para que **o overbooking seja impossível por construção**.

![Java](https://img.shields.io/badge/Java-26-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.0-6DB33F?logo=springboot&logoColor=white)
![Spring Modulith](https://img.shields.io/badge/Spring_Modulith-2.0-6DB33F?logo=spring&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1?logo=postgresql&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-migrations-CC0200?logo=flyway&logoColor=white)
![Testcontainers](https://img.shields.io/badge/Testcontainers-tests-2496ED?logo=docker&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI-3.1-85EA2D?logo=openapiinitiative&logoColor=black)

</div>

---

## 📌 O problema

Em Cabo Verde, marcar um serviço de beleza ainda passa por chamadas, mensagens e agendas em papel. Os salões perdem clientes por marcações duplicadas e os clientes não conseguem ver horários livres.

**Pérola** digitaliza todo o ciclo: o cliente descobre serviços, vê horários reais e marca em segundos; o salão gere equipa, agenda e carteira de clientes num só lugar.

## ✨ Funcionalidades

| Área | O que faz |
| :--- | :--- |
| 🔐 **Identidade** | Registo/login por email e Google, JWT com refresh tokens rotativos, papéis `OWNER` / `EMPLOYEE` / `CUSTOMER` |
| 🏪 **Negócio** | Onboarding de salão, vitrine pública por `slug`, categorias (espaços mistos), catálogo de serviços, equipa e atribuição de serviços |
| 🔎 **Marketplace** | Pesquisa pública de salões e serviços por ilha, cidade e categoria; avaliações verificadas |
| 🗓️ **Agenda** | Perfis de horário semanal, pausas, férias/ausências, feriados oficiais de Cabo Verde e **abertura mensal** da agenda |
| ⏱️ **Disponibilidade** | Motor de slots determinístico que cruza horários, pausas, ausências e marcações existentes |
| 📅 **Reservas** | Marcação autenticada ou **Guest Booking** (sem conta), ciclo de vida completo, reagendamento com aprovação, cancelamento e avaliações pós-serviço |
| 👥 **CRM de clientes** | Carteira de clientes por salão, notas internas e classificação VIP automática |
| 📧 **Notificações** | Emails transacionais (Thymeleaf) disparados por eventos de domínio |
| 🖼️ **Media** | Upload de imagens com validação e leitura com cache imutável |

## 🧠 Decisões de engenharia que merecem destaque

### 1. Anti-overbooking garantido pela base de dados
Em vez de confiar em locks aplicacionais, a regra vive no PostgreSQL com uma **constraint de exclusão GiST**: dois intervalos sobrepostos para o mesmo profissional não podem coexistir, por mais concorrentes que sejam os pedidos. A violação (`SQLState 23P01`) é traduzida para `409 Conflict` com um problema tipado:

```json
{
  "type": "https://perola.cv/errors/slot-already-booked",
  "title": "Horário já ocupado",
  "status": 409
}
```

### 2. Monólito modular, com fronteiras verificadas
Cinco módulos (`identity`, `business`, `schedule`, `booking`, `notifications`) com dependências **acíclicas** declaradas em `@ApplicationModule` e validadas com **Spring Modulith**. Os módulos comunicam por serviços públicos, DTOs e **eventos de domínio**. Nunca partilham repositórios. Onde um ciclo surgiria (nota média de avaliações), a dependência é invertida com uma *port*.

```mermaid
graph LR
    Booking --> Schedule
    Booking --> Business
    Booking --> Identity
    Schedule --> Business
    Business --> Identity
    Booking -. eventos .-> Notifications
```

### 3. Multi-tenancy por salão
`OWNER` e `EMPLOYEE` são papéis **por salão** (memberships), não globais. Um `TenantFilter` valida o cabeçalho `X-Business-Id` contra as memberships do token e popula um `TenantContext`. Todas as queries de gestão filtram por esse `business_id`; o acesso entre salões devolve `403`.

### 4. Motor de slots puro e testável
O `SlotCalculationEngine` é uma **função pura**: recebe janelas de trabalho e intervalos ocupados e devolve slots livres. O `AvailabilityService` orquestra a recolha de dados. Resultado: lógica complexa de datas testável sem Spring nem base de dados.

### 5. Auditoria imutável e snapshots
- `appointment_histories` é *append-only*: cada transição de estado gera uma linha (quem, quando, de/para).
- A marcação guarda um **snapshot** do nome, preço e duração do serviço, para que alterações futuras do catálogo não reescrevam o passado.

### 6. Tempo tratado com rigor
Instantes em `TIMESTAMPTZ`/UTC, horários semanais em `TIME`, convertidos com o fuso do negócio (`Atlantic/Cape_Verde`, UTC-1). A API responde sempre em ISO-8601 com offset.

### 7. Contrato de erros uniforme
Todos os erros seguem **RFC 7807** (`application/problem+json`) via `GlobalExceptionHandler`, com `invalidParams` em falhas de validação.

## 🏗️ Arquitetura

```
src/main/java/cv/perola/
├── core/                  # Segurança (JWT, TenantFilter), exceções, config, storage
└── modules/
    ├── identity/          # Utilizadores, auth, clientes
    ├── business/          # Salões, serviços, equipa, categorias, media
    ├── schedule/          # Horários, ausências, feriados, abertura mensal, motor de slots
    ├── booking/           # Marcações, reagendamento, avaliações, CRM
    └── notifications/     # Listeners de eventos + emails
        └── (em cada módulo) controllers · usecase · validator · service · domain · repository · dto · mapper
```

Cada operação de negócio é um **use case** dedicado, com **validadores** próprios. Os controllers só fazem routing, validação e mapeamento.

## 🛠️ Stack

| Camada | Tecnologia |
| :--- | :--- |
| Linguagem / Runtime | Java 26 |
| Framework | Spring Boot 4, Spring Web, Spring Data JPA, Spring Security 7, Spring Validation |
| Modularidade | Spring Modulith 2 |
| Base de dados | PostgreSQL 18 (`btree_gist`), Flyway (8 migrações) |
| Autenticação | JWT (JJWT), Google OIDC, BCrypt |
| Documentação da API | springdoc-openapi (Swagger UI) |
| Email | Spring Mail + Thymeleaf |
| Testes | JUnit 5, Mockito, Spring Security Test, **Testcontainers** |
| Infra local | Docker Compose |

## 🚀 Como correr

**Pré-requisitos:** JDK 26 (ou 21+ com ajuste do `java.version`), Docker.

```bash
# 1. Variáveis de ambiente
cp .env.example .env        # preencher DB_*, JWT_SECRET (>= 32 bytes), STORAGE_*

# 2. Base de dados (PostgreSQL 18 na porta 5435)
docker compose up -d

# 3. Aplicação
./mvnw spring-boot:run
```

- API: `http://localhost:8080`
- Swagger UI: `http://localhost:8080/swagger-ui.html`
- Health: `http://localhost:8080/actuator/health`

```bash
./mvnw clean compile   # compilar
./mvnw test            # testes (os de integração precisam de Docker)
```

## 🔌 Amostra da API

| Método | Endpoint | Acesso |
| :--- | :--- | :--- |
| `GET` | `/api/v1/marketplace/businesses` | Público |
| `GET` | `/api/v1/availability/slots` | Público |
| `POST` | `/api/v1/appointments` | Público (Guest Booking) ou autenticado |
| `PATCH` | `/api/v1/appointments/{id}/reschedule` | Cliente ou profissional envolvido |
| `POST` | `/api/v1/appointments/{id}/confirm` | JWT + `X-Business-Id` (`OWNER`/`EMPLOYEE`) |
| `POST` | `/api/v1/schedule/employees/{id}/monthly/open` | JWT + `X-Business-Id` |
| `GET` | `/api/v1/businesses/{id}/customers` | JWT + `X-Business-Id` (CRM) |

A API é versionada com o versionamento nativo do Spring Framework 7 (`/api/v1/...`) e documentada em OpenAPI.

## 🔄 Ciclo de vida de uma marcação

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> CONFIRMED: confirmação (auto ou manual)
    PENDING --> CANCELLED
    CONFIRMED --> RESCHEDULE_PENDING: proposta de novo horário
    RESCHEDULE_PENDING --> CONFIRMED: aceite / rejeitada
    CONFIRMED --> COMPLETED
    CONFIRMED --> CANCELLED
    COMPLETED --> [*]: avaliação libertada
```

## 🧪 Qualidade

- Cerca de **500 métodos de teste** espelhando a estrutura de pacotes: unitários (Mockito) e de integração (Testcontainers com PostgreSQL real).
- Regras de segurança e multi-tenancy com testes negativos (tenant alheio, header em falta, token inválido).
- Injeção por construtor, DTOs imutáveis (`record`), sem entidades JPA expostas nos controllers.
- Schema evoluído apenas por migrações Flyway versionadas; `ddl-auto: validate`.

## 🗺️ Roadmap

- [x] Identidade, JWT e multi-tenancy
- [x] Negócio, catálogo, categorias, equipa e media
- [x] Agenda, abertura mensal e motor de slots
- [x] Reservas atómicas com GiST, ciclo de vida, reagendamento e avaliações
- [x] Guest Booking, CRM de clientes e notificações por email
- [ ] Teste de concorrência (20 threads no mesmo slot → 1 × `201` e 19 × `409`)
- [ ] Hardening de segurança: validação criptográfica do ID token Google, remoção de defaults de segredos, rate limiting, CORS
- [ ] Pipeline de CI, Dockerfile e perfil de produção
- [ ] Storage de ficheiros em objeto remoto (S3/R2)
- [ ] Pagamentos (vinti4) e relatórios *(pós-MVP)*

## 👤 Autor

**Leonildo Gomes** — Backend Engineer
[GitHub: @Leonildo-Gomes](https://github.com/Leonildo-Gomes)

---

<div align="center">
<sub>Construído em Cabo Verde 🇨🇻 com foco em correção, clareza e arquitetura sustentável.</sub>
</div>
