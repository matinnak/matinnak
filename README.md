<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Hi, I'm Matin – Backend Developer working with Go, Node.js, PostgreSQL, Redis and Docker" src="assets/banner-light.svg" width="100%">
</picture>

## About me

I'm a backend developer who likes turning messy requirements into **clean APIs, well-modelled databases and services that are easy to run and test**. Most of my work is in **Go** and **Node.js**, with **PostgreSQL** and **Redis** underneath and **Docker** + **GitHub Actions** around it.

- 🧱 I care about solid foundations: validation, consistent error responses, migrations and integration tests against real databases
- 🔐 I enjoy authentication and security work: JWT, refresh-token rotation, OAuth 2.0 / OpenID Connect with Keycloak
- 📈 On the side I build tools for crypto trading, like a Telegram signal bot with its own strategy language

## Tech stack

**Languages**&nbsp;
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)

**Backend**&nbsp;
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-0EA5E9?style=flat-square&logo=openapiinitiative&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white)

**Data**&nbsp;
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**DevOps & tools**&nbsp;
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Telegram Bot API](https://img.shields.io/badge/Telegram_Bot_API-26A5E4?style=flat-square&logo=telegram&logoColor=white)

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/matinnak/crypto-signal-bot">📈 Crypto Signal Bot</a></h3>
      <p>Telegram bot that watches crypto markets and sends signals when a strategy fires. Strategies are written in a <b>custom Pine-like language</b> (hand-written lexer, parser and evaluator) on top of <b>TradingView-compatible indicators</b>. Runs free on GitHub Actions with AES-GCM encrypted state.</p>
      <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
      <img src="https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram">
      <img src="https://img.shields.io/badge/Binance_API-F0B90B?style=flat-square&logo=binance&logoColor=black" alt="Binance API">
      <img src="https://img.shields.io/badge/stdlib_only-555555?style=flat-square" alt="Standard library only">
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/matinnak/url-shortener">🔗 URL Shortener</a></h3>
      <p>Short links with <b>Redis caching</b> (sub-millisecond redirects), <b>asynchronous batched click tracking</b>, analytics, strict URL validation (no private or local targets), and expiration management with background cleanup.</p>
      <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
      <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis">
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/matinnak/expense-tracker-api">💰 Expense Tracker API</a></h3>
      <p>Personal finance API with <b>JWT auth and rotating refresh tokens</b>, per-user authorization enforced down to the database, income/expense categories, and <b>monthly & yearly financial summaries</b>.</p>
      <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
      <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT">
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/matinnak/task-management-api">✅ Task Management API</a></h3>
      <p>RESTful task manager with CRUD, categories, a status workflow, <b>multi-field filtering, sorting and pagination</b>, and a consistent JSON response format, backed by integration tests on PostgreSQL.</p>
      <img src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
      <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express">
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
    </td>
  </tr>
</table>

Also: [**keycloak-docker-compose**](https://github.com/matinnak/keycloak-docker-compose), a one-command Keycloak + PostgreSQL setup for local SSO / OpenID Connect development.

## How I build things

| | |
| --- | --- |
| **Tested for real** | Integration and end-to-end tests run against real PostgreSQL and Redis in CI, not only mocks |
| **Predictable APIs** | One response envelope, every validation error reported at once, correct status codes |
| **Secure by default** | Hashed secrets, parameterized SQL, rate limiting, authorization checked in every query |
| **Easy to run** | `docker compose up` and you're running; graceful shutdown, health checks, structured logs |

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/matinnak/matinnak/output/github-snake-dark.svg">
  <img alt="Contribution graph animation" src="https://raw.githubusercontent.com/matinnak/matinnak/output/github-snake.svg" width="100%">
</picture>
