# Gestionale Spese — Backend API

## English overview

The Java and Spring Boot backend for Expense Tracker stores expenses and income in PostgreSQL. It provides JWT authentication, email verification, paginated search, and financial summaries. Local Docker Compose includes PostgreSQL and Mailpit.

[Try Expense Tracker](https://gestionale-spese.vercel.app/) · [Angular frontend](https://github.com/fabiozagaria/expense-tracker-angular) · [Local setup](#avvio-da-un-clone-pulito)

![Versione](https://img.shields.io/badge/versione-1.3.0-blue)
![Java](https://img.shields.io/badge/Java-21-blue)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1-green)
![Stato](https://img.shields.io/badge/perimetro_funzionale-completato-success)

> [!NOTE]
> **Database: PostgreSQL (19 novembre 2026).** Il progetto è passato da MySQL a PostgreSQL per poter usare Neon, che offre un piano gratuito. La demo online usa PostgreSQL su Neon con il profilo `neon`, quindi i dati restano dopo un riavvio del servizio. Verificato il 19 novembre 2026: lo schema su Neon è stato creato da Flyway (V1 alle 18:45 UTC) e un login demo sul backend pubblico alle 20:35 UTC ha scritto il refresh token nel database Neon. In locale il progetto si avvia con PostgreSQL e Docker Compose: vedi le istruzioni di avvio più sotto.

Backend del progetto full stack **Gestionale Spese**: autenticazione con verifica email, gestione delle spese e delle entrate personali, ricerca paginata e riepilogo finanziario.

**Versione corrente: 1.3.0 — aggiornamento del 19 novembre 2026.** Frontend compatibile: **1.2.0**.

Il perimetro funzionale è completato, salvo correzioni di bug, refactoring e funzionalità future da gestire con nuove versioni. Il progetto resta una demo portfolio, con limiti e verifiche residue dichiarati sotto.

- [Applicazione online](https://gestionale-spese.vercel.app/)
- [Frontend Angular](https://github.com/fabiozagaria/expense-tracker-angular)
- [Health backend](https://expense-tracker-api-demo-plb9.onrender.com/health)
- [Portfolio di Fabio Zagaria](https://fabio-zagaria-portfolio.vercel.app/)

Versione 1.3.0 (contratto REST invariato): il database passa da MySQL a PostgreSQL. Migrazione Flyway unica `V1__initial_schema.sql`, username ed email unici senza distinguere maiuscole e minuscole, Testcontainers e Docker Compose su PostgreSQL, profilo `neon` per un database PostgreSQL su Neon al posto del profilo `aiven`. La demo online usa il database Neon.

Versione 1.2.0 (retrocompatibile): nuovo `GET /api/me` con username ed email dell'utente autenticato, usato dalla pagina Impostazioni del frontend per inviare il link di cambio password senza riscrivere l'email.

Versione 1.1.0 (retrocompatibile): reinvio della verifica email e reset password, password fino a 72 byte, rate limiting per IP sugli endpoint pubblici, reuse detection dei refresh token con pulizia dei token scaduti, errori di validazione nel formato `APIError`, elenchi di spese ed entrate limitati a 1000 elementi (header `X-Result-Truncated`), schema del database gestito da Flyway, Swagger UI, test isolati con Testcontainers e CI su GitHub Actions.

Versione 1.0.2: introdotto MapStruct per mappare request, entity e response di spese ed entrate; il contratto REST resta invariato.

## Funzionalità

- CRUD completo di spese ed entrate: creazione, lettura, sostituzione, modifica parziale ed eliminazione.
- Risorse associate all'utente autenticato; lettura, modifica ed eliminazione di risorse altrui restituiscono 404.
- Liste paginate nel database con filtro mese/anno, ricerca e ordine per data e ID.
- Dashboard con totale entrate, totale spese e saldo per proprietario.
- Registrazione, verifica email, BCrypt, JWT Bearer, rotazione del refresh token e logout.
- SMTP/Mailpit in locale e Brevo HTTPS online.
- DTO dedicati, Jakarta Validation, transazioni sui metodi di scrittura e gestione centralizzata degli errori.

## Architettura e struttura

Spring Boot 4.1, Java 21, Spring MVC, Spring Security OAuth2 Resource Server, Spring Data JPA/Hibernate, PostgreSQL, Flyway, Lombok e Maven Wrapper.

Il controller gestisce HTTP e validazione del DTO; il service applica le regole e i confini transazionali; repository ed EntityManager gestiscono la persistenza. L'identità del proprietario deriva dal principal autenticato, non dal payload del client.

| Percorso | Responsabilità |
| --- | --- |
| `src/main/java/io/github/fabiozagaria/expensetracker/controllers/` | Endpoint auth, spese, entrate, dashboard, demo e health |
| `services/` nello stesso package | Logica applicativa, mapping DTO e ricerca tramite `MovementSearch` |
| `services/mail/` | `VerificationEmailSender`, implementazioni SMTP e Brevo |
| `repository/` | Repository JPA, query per proprietario e aggregazioni |
| `model/` | Entità utenti, spese, entrate e token; categorie e ruoli |
| `dto/` | Richieste, risposte e contratto stabile `MovementPage` |
| `security/` | Configurazione Security, JWT, refresh e controllo Origin |
| `exceptions/` | Eccezioni applicative, `GlobalExceptionHandler` e `APIError` |
| `src/main/resources/` | Configurazione base, profili `demo` e `neon`, migrazioni Flyway |
| `src/test/java/` | Test unitari, trasporto email e integrazione con PostgreSQL |
| `docker-compose.yaml` | API, PostgreSQL 17, Redis e Mailpit locali |
| `Dockerfile`, `docker-entrypoint.sh` | Build e avvio Java 21 |
| `render.yaml` | Blueprint Render, configurato per `master` |
| `neon.ts`, `package.json` | Configurazione Neon come codice, letta dalla CLI `neon` (non entra nella build Java) |
| `docs/CONTEXT.md`, `docs/DEPLOYMENT.md` | Contesto tecnico e dettagli/storia delle verifiche |

Spese ed entrate hanno ID `Long`, titolo, importo positivo `BigDecimal`, descrizione facoltativa, categoria enum, data `LocalDate` e proprietario. Titolo: 3–15 caratteri; descrizione: massimo 30; data odierna o passata. Le categorie dei due domini sono distinte.

## Contratto REST

Per entrambi i prefissi `/api/expenses` e `/api/incomes`:

| Metodo | Percorso relativo | Risultato |
| --- | --- | --- |
| GET | prefisso base | Array dei movimenti del proprietario; spese servite anche dalla cache Redis. Spese ed entrate sono al massimo 1000 ciascuna (le più recenti): se ne esistono altre la risposta ha l'header `X-Result-Truncated: true` e si leggono con `/search`, paginato |
| GET | `/search` | Pagina filtrata del proprietario (page, size, mese, query, ordine) |
| GET | `/{id}` | Dettaglio, oppure 404 |
| POST | prefisso base | Creazione, 201 con risposta del movimento |
| PUT | `/{id}` | Sostituzione dei campi modificabili, 200 |
| PATCH | `/{id}` | Modifica dei campi presenti e non null, 200 |
| DELETE | `/{id}` | Eliminazione, 200 con risposta del movimento eliminato |

`GET /api/dashboard/summary` restituisce `totalIncome`, `totalExpense` e `balance`. `GET /api/me` restituisce `username` ed `email` dell'utente del token (mai la password); senza token risponde 401. Gli endpoint `/api/**` richiedono `Authorization: Bearer <access token>`.

### Cache Redis delle spese

`GET /api/expenses` resta disponibile. Le risposte dell'elenco e di `/api/expenses/search` sono memorizzate in Redis per due minuti, separate per proprietario e parametri di ricerca. Le scritture invalidate dopo il commit riguardano solo il proprietario modificato. In caso di errore Redis le letture vanno al database; un errore di invalidazione viene registrato e i dati in cache scadono entro due minuti. Le letture simultanee a una scrittura possono ancora osservare una risposta precedente fino alla scadenza: la cache non garantisce consistenza forte.

Docker Compose include Redis senza esporne la porta sull'host. Fuori da Compose impostare `REDIS_URL` con l'URL di un Redis privato (oppure `rediss://` con TLS). `EXPENSE_CACHE_ENABLED=false` disattiva la cache. Il Blueprint `render.yaml` dichiara un Render Key Value gratuito (`expense-tracker-cache`, Francoforte, solo connessioni interne) e ne passa l'URL al backend come `REDIS_URL`. Il Blueprint non crea nulla finché non viene sincronizzato su Render; il servizio esistente va collegato o aggiornato a mano.

### Ricerca e paginazione

Esempi: `GET /api/expenses/search?page=0&size=10&month=2026-10&order=newest&query=spesa` e `GET /api/incomes/search?page=0&size=10&month=2026-10&order=newest&query=stipendio`. La dashboard usa la ricerca paginata per le spese e combina i risultati con le entrate; non usa più elenchi completi non paginati delle spese.

| Parametro | Comportamento |
| --- | --- |
| `page` | Indice da 0; default 0 |
| `size` | Da 1 a 100; default 10 |
| `month` | Facoltativo, formato `yyyy-MM` |
| `order` | `newest` (default) oppure `oldest`; data e ID nella stessa direzione |
| `query` | Massimo 100 caratteri; testo parziale su titolo/descrizione, senza distinzione maiuscole; oppure importo esatto con punto/virgola o data esatta ISO/`gg/mm/aaaa` |

Mese, ricerca e proprietario sono combinati. Il testo è cercato letteralmente, con escape dei caratteri wildcard SQL. La risposta contiene `content`, `number`, `size`, `totalElements` e `totalPages`. Gli endpoint array preesistenti restano compatibili; i totali della dashboard non dipendono dalla pagina visualizzata.

### Autenticazione

| Metodo | Endpoint | Utilizzo |
| --- | --- | --- |
| POST | `/auth/register` | Crea utente non verificato e invia email |
| POST | `/auth/verify-email?token=...` | Conferma email |
| POST | `/auth/login` | Access token e cookie refresh |
| POST | `/auth/refresh` | Rotazione del refresh e nuovo access token |
| POST | `/auth/logout` | Revoca del refresh e rimozione cookie |
| POST | `/auth/demo` | Accesso condiviso, disponibile nel profilo demo |

JWT di accesso: 15 minuti. Refresh: 7 giorni, cookie HttpOnly con Path `/auth`. Online è Secure e SameSite=Strict. Il logout revoca il refresh; un access token già emesso resta valido fino alla scadenza.

Duplicati username/email: 409. Fallimento dell'invio email: 503 `EMAIL_DELIVERY_FAILED` e rollback della registrazione. La verifica email è necessaria prima del login.

Brevo riceve testo e HTML con link valido per 10 minuti; il backend richiede una risposta `201` con `messageId` prima di accettare l'invio. Questa conferma non dimostra la consegna in inbox. Configurazione, timeout, assenza di retry automatici e limiti transazionali sono descritti in [EMAIL.md](docs/EMAIL.md). Il contratto pubblico, le variabili `MAIL_FROM`/`MAIL_PROVIDER` e la registrazione online restano compatibili con la versione 1.0.0.

### Rate limiting

Le `POST` agli endpoint pubblici di `/auth` sono limitate **per indirizzo IP** con un token bucket (Bucket4j) in memoria. Superata la soglia la risposta è `429` con header `Retry-After` (secondi) e corpo `APIError` con `errorName` `RATE_LIMITED`.

| Categoria | Endpoint | Soglia |
|---|---|---|
| Login | `/auth/login` | 10 al minuto |
| Demo | `/auth/demo` | 30 al minuto |
| Email | `/auth/register`, `/auth/resend-verification`, `/auth/forgot-password` | 5 all'ora (condivisa) |
| Token | `/auth/verify-email`, `/auth/reset-password` | 10 al minuto |
| Sessione | `/auth/refresh`, `/auth/logout` | 30 al minuto |

La capacità è la raffica consentita; i token tornano in modo continuo. `RATE_LIMIT_ENABLED=false` lo spegne. Limiti da conoscere:

- **Stato in memoria, per processo**: con più istanze ogni istanza conta per conto suo. Per il deploy attuale (istanza singola) è esatto; un riavvio azzera i contatori.
- **IP dietro proxy**: l'IP è quello visto dal server. Nel profilo `demo` è attivo `server.forward-headers-strategy=native`, così Tomcat legge `X-Forwarded-For` solo se arriva da un proxy interno. Se in un altro deploy la configurazione manca, tutti i client condividono l'IP del proxy e quindi lo stesso bucket.
- Il limite è per IP e non per account: non protegge da un attacco distribuito su molti IP.

### Documentazione OpenAPI (Swagger)

Il contratto REST è documentato in modo navigabile con springdoc:

| Risorsa | Indirizzo |
|---|---|
| Swagger UI | `/swagger-ui.html` |
| Specifica OpenAPI (JSON) | `/v3/api-docs` |

Sono pubbliche e non richiedono token. `SWAGGER_ENABLED=false` spegne entrambe le risorse. Per provare gli endpoint protetti: `POST /auth/login`, copiare l'`accessToken` e inserirlo con **Authorize**.

**Nel deploy demo** la Swagger UI è raggiungibile all'indirizzo del backend, da linkare nel portfolio:

`https://expense-tracker-api-demo-plb9.onrender.com/swagger-ui.html`

Basta eseguire `POST /auth/demo` (Try it out, Execute), copiare l'`accessToken` della risposta e inserirlo in **Authorize**: da lì si provano tutti gli endpoint sui dati dell'account demo. Note:

- **Avvio a freddo**: sul piano gratuito di Render il servizio si sospende dopo un periodo di inattività e il primo accesso può richiedere circa un minuto.
- **Controllo d'origine**: nel profilo `demo` le `POST /auth/*` accettano solo `Origin` uguale a `FRONTEND_URL`. Se la Swagger UI è attiva è ammessa anche l'origine pubblica del backend (`API_PUBLIC_URL`, nel profilo `demo` il valore di Render sopra), perché da lì parte il "Try it out". Se si spegne Swagger, resta solo il frontend. Un altro dominio, come un'anteprima Vercel, non è ammesso.
- **Altro dominio**: per servire la UI anche dal dominio del frontend (`gestionale-spese.vercel.app/swagger-ui.html`) basta aggiungere in `vercel.json` del frontend le rewrites di `/swagger-ui.html`, `/swagger-ui/*` e `/v3/api-docs/*` verso il backend: le richieste avrebbero `Origin` uguale a `FRONTEND_URL`, senza altre modifiche.
- Un `<iframe>` nel portfolio non funziona senza altre modifiche: Spring Security invia `X-Frame-Options: DENY`. Si usa un link.

## Deploy attuale

| Componente | Configurazione |
| --- | --- |
| Frontend | Vercel: `https://gestionale-spese.vercel.app` |
| Backend | Render: `expense-tracker-api-demo`, profilo `demo` |
| Database | H2 in memoria (profilo `demo`); PostgreSQL su Neon con TLS verificato col profilo `neon` (`demo,neon`) |
| Email online | Brevo via HTTPS; registrazione abilitata |
| Proxy | Vercel inoltra `/health`, `/auth/*` e `/api/*` a Render |

Il Blueprint versionato indica `master`, e dallo storico dei deploy Render del 12 novembre 2026 risulta Auto-Deploy dei commit di `master` (merge `40dbcc7`, messo online il 10 novembre). Il deploy del successivo commit solo documentale `d4e5aca` è fallito per timeout, perché dal 10 novembre sera l'istanza non si collega più al database.

Variabili principali del deploy: `SECRET_KEY`, `DEMO_PASSWORD`, `SPRING_PROFILES_ACTIVE=demo`, `FRONTEND_URL=https://gestionale-spese.vercel.app`, `MAIL_PROVIDER=brevo`, `BREVO_API_KEY`, `MAIL_FROM` e `REGISTRATION_ENABLED=true`. Per puntare la demo a Neon si aggiungono il profilo `neon` (`SPRING_PROFILES_ACTIVE=demo,neon`), `DB_URL` (endpoint diretto, senza `-pooler`), `DB_USERNAME` e `DB_PASSWORD`: vedere [deploy](docs/DEPLOYMENT.md). Segreti esclusivamente nell'ambiente.

La demo online usa `demo,neon`: i dati stanno su PostgreSQL Neon e restano dopo un riavvio. Con il solo profilo `demo` il database è H2 in memoria: schema, account condiviso e dati di esempio si ricreano a ogni avvio e la registrazione resta chiusa anche se `REGISTRATION_ENABLED=true` (la riapre il profilo `neon`). Il pulsante **Prova la demo** usa un account condiviso: usare dati fittizi. Gli account personali restano separati tramite i controlli del backend. Render può richiedere un'attesa al risveglio; `/health` conferma HTTP, non tutte le dipendenze.

## Avvio da un clone pulito

Eseguire i comandi dalla radice del repository. Scegliere uno dei due percorsi: il backend usa la porta 8080 e non va avviato contemporaneamente con Compose e Maven.

### A. Ambiente completo con Docker Compose

Prerequisiti: Docker Engine/Docker Desktop avviato, Docker Compose v2 e accesso HTTPS ai registry delle immagini e a Maven Central. Non servono JDK o PostgreSQL installati sull'host.

1. Creare `.env` a partire dal modello, soltanto se il file non esiste già:

   ```bash
   cp .env.example .env
   ```

   In PowerShell usare `Copy-Item .env.example .env`.

2. Compilare tutte le variabili prima dell'avvio:

   | Variabile | Utilizzo |
   | --- | --- |
   | `DB_PASSWORD` | Password dell'utente PostgreSQL applicativo `expense_tracker`, proprietario del database |
   | `SECRET_KEY` | Chiave JWT casuale di almeno 32 byte, da mantenere stabile tra i riavvii |

   Usare valori propri, senza commettere `.env`, già ignorato da Git e dal contesto Docker. Se disponibile, `openssl rand -hex 32` genera una chiave casuale adatta a `SECRET_KEY`. Le variabili già esportate nella shell hanno precedenza sui valori di `.env`.

3. Validare, costruire e avviare:

   ```bash
   docker compose config --quiet
   docker compose build
   docker compose up -d
   ```

Compose include già backend, PostgreSQL 17, Redis e Mailpit. Configura il backend verso `postgres:5432` e `mailpit:1025`; PostgreSQL non espone la porta 5432 sull'host. Il backend attende gli healthcheck di PostgreSQL e Redis, mentre per Mailpit attende l'avvio del container.

- Backend: `http://localhost:8080`; controllo HTTP: `http://localhost:8080/health`.
- Mailpit: `http://localhost:8025`, per leggere le email di verifica.
- Frontend Angular, avviato separatamente: `http://localhost:4200`, origine e destinazione dei link di verifica configurate nello stack.

Controllare stato e log:

```bash
docker compose ps
docker compose logs --tail=100 backend postgres mailpit
```

`/health` conferma che il processo HTTP risponde; verificare anche login e lettura dati per controllare il database. Un errore di download legato a proxy o certificati va risolto configurando l'ambiente, mantenendo attiva la verifica TLS.

Arrestare senza eliminare i volumi:

```bash
docker compose down
```

Il volume PostgreSQL conserva i dati. Un volume MySQL di versioni precedenti non viene riutilizzato: `docker volume rm` sul vecchio `mysql_data` lo elimina, dopo aver salvato i dati che servono. Le password di inizializzazione vengono applicate al primo avvio di un database vuoto: cambiare `.env` non aggiorna le credenziali di un volume già inizializzato. In quel caso occorre riallineare le credenziali con una procedura amministrativa, conservando i dati.

### B. Backend nativo con Maven

Prerequisiti: **JDK 21 completo** (`java` e `javac`, con `JAVA_HOME` coerente), PostgreSQL raggiungibile e accesso HTTPS a Maven Central. Il Maven Wrapper incluso scarica Maven; non serve installarlo separatamente. Per registrare utenti serve anche SMTP compatibile con la configurazione locale: porta 1025, senza autenticazione e senza TLS.

Predisporre su un'istanza PostgreSQL di sviluppo un utente dedicato e un database di sua proprietà (i test non lo usano: hanno un container proprio). Esempio da eseguire come amministratore (`psql -U postgres`), sostituendo la password segnaposto:

```sql
CREATE ROLE expense_tracker LOGIN PASSWORD 'SOSTITUIRE_CON_PASSWORD_LOCALE';
CREATE DATABASE expense_tracker OWNER expense_tracker;
```

Se database o utente esistono già, verificarne configurazione e permessi senza ricrearli. Lo schema è gestito da **Flyway** (`src/main/resources/db/migration`): all'avvio l'applicazione applica le migrazioni mancanti al database indicato e Hibernate (`ddl-auto=validate`) si limita a verificare che lo schema corrisponda alle entità. Le migrazioni sono scritte per PostgreSQL; i database MySQL delle versioni precedenti non vengono convertiti. Per modificare lo schema si aggiunge un nuovo file `V<n>__descrizione.sql`, mai si modifica uno già applicato.

Per Mailpit si può usare un'installazione locale oppure, se Docker è disponibile, avviare solo un container SMTP temporaneo in un altro terminale:

```bash
docker run --rm --name expense-tracker-mailpit-local -p 127.0.0.1:1025:1025 -p 127.0.0.1:8025:8025 axllent/mailpit
```

Il comando non monta volumi; `Ctrl+C` lo arresta. Non avviarlo se Mailpit del percorso Compose occupa già le stesse porte. L'interfaccia è `http://localhost:8025`. Senza un servizio SMTP raggiungibile la registrazione non può completarsi; i link ricevuti puntano al frontend Angular locale.

**Il file `.env` viene letto da Docker Compose, non automaticamente da Spring Boot avviato con Maven.** Impostare le variabili nella stessa shell che esegue Maven. Sostituire i segnaposto prima di procedere:

Linux/macOS:

```bash
export DB_URL='jdbc:postgresql://127.0.0.1:5432/expense_tracker'
export DB_USERNAME='expense_tracker'
export DB_PASSWORD='SOSTITUIRE_CON_PASSWORD_LOCALE'
export SECRET_KEY='SOSTITUIRE_CON_CHIAVE_CASUALE_DI_ALMENO_32_BYTE'
export MAIL_HOST='localhost'
```

Windows PowerShell:

```powershell
$env:DB_URL='jdbc:postgresql://127.0.0.1:5432/expense_tracker'
$env:DB_USERNAME='expense_tracker'
$env:DB_PASSWORD='SOSTITUIRE_CON_PASSWORD_LOCALE'
$env:SECRET_KEY='SOSTITUIRE_CON_CHIAVE_CASUALE_DI_ALMENO_32_BYTE'
$env:MAIL_HOST='localhost'
```

`DB_PASSWORD` e `SECRET_KEY` sono obbligatorie. I default sono `DB_URL=jdbc:postgresql://127.0.0.1:5432/expense_tracker`, `DB_USERNAME=expense_tracker` e `MAIL_HOST=localhost`. La porta SMTP predefinita è 1025; un servizio con autenticazione/TLS richiede configurazione aggiuntiva. Il PostgreSQL dello stack Compose non è raggiungibile dall'host tramite porta 5432 con il Compose attuale.

### Compilazione, test e avvio nativo

I test di integrazione usano un **PostgreSQL 17 usa-e-getta avviato da Testcontainers** (la versione predefinita di Neon): serve solo **Docker in esecuzione**. Il container è condiviso da tutti i test e viene rimosso a fine esecuzione. Le impostazioni dei test hanno la precedenza su `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` e `SECRET_KEY`, quindi i test non toccano mai il database di sviluppo né quello della demo. L'invio email nei test di autenticazione è simulato e Redis non è necessario (se non raggiungibile la cache viene saltata).

Compilare, eseguire i test e produrre il JAR (le variabili del database non servono ai test):

```bash
./mvnw clean verify && ./mvnw spring-boot:run
```

In PowerShell:

```powershell
./mvnw.cmd clean verify
if ($LASTEXITCODE -ne 0) { throw 'Build Maven non riuscita.' }
# Avviare solo dopo aver verificato che la build sia riuscita.
./mvnw.cmd spring-boot:run
```

Lo stesso `./mvnw verify` gira a ogni push e pull request nella GitHub Action `.github/workflows/ci.yml`, insieme a una build dell'immagine Docker.

Il backend risponde su `http://localhost:8080`; arrestarlo con `Ctrl+C`. `FRONTEND_URL` ha default `http://localhost:4200` e controlla CORS e link di verifica. Per provare registrazione e verifica dal browser avviare anche il frontend Angular.


## Verifiche e limiti

Verifiche del **25 ottobre 2026**, con le righe del **10 novembre 2026** per la versione 1.1.0 e del **19 novembre 2026** per il passaggio a PostgreSQL:

| Verifica | Esito |
| --- | --- |
| Suite backend completa dopo il passaggio a PostgreSQL (19 novembre), Java 21 e PostgreSQL 17 Testcontainers | 124 test passati, zero fallimenti/errori/skipped |
| Suite backend completa, versione 1.2.0 (10 novembre), Java 21 e MySQL 8.0 Testcontainers | 122 test passati, zero fallimenti |
| Percorso reale Impostazioni → email → nuova password → login sul sito pubblico, versione 1.2.0 (10 novembre) | Confermato dal proprietario |
| CI GitHub Actions su master, versione 1.1.0 (10 novembre) | Riuscita |
| Suite Angular, frontend 1.1.0 (10 novembre) | 87 test passati |
| Build Angular production, frontend 1.1.0 (10 novembre) | Riuscita; restano gli avvisi di budget |
| Suite backend completa, Java 21.0.13 e MySQL 8.0.46 temporaneo | 14 test passati, zero fallimenti/errori/skipped |
| Suite Angular (25 ottobre) | 62 test passati |
| Build Angular production | Riuscita; avvisi budget iniziale e CSS login/dashboard |
| Registrazione online con email reale | Confermata dal proprietario |
| Caricamento delle nuove liste online | Confermato dal proprietario |
| Correzione link entrate dalla dashboard | Deploy Vercel confermato |

La suite include autenticazione/sessione, CRUD e isolamento spese, CRUD entrate e accessi altrui respinti, ricerca mese/testo/importo/data, contesto applicativo, flusso demo e trasporto Brevo simulato. I test su database (MySQL fino al 10 novembre, PostgreSQL dal 19 novembre) hanno usato un database temporaneo locale, senza dati online; non attestano copertura di ogni caso limite o un audit di sicurezza.

Restano aperti il controllo visivo sistematico desktop/mobile nei due temi, il percorso completo nel browser locale con Angular e Mailpit e la build/avvio integrali del Compose originale in un ambiente senza i problemi TLS del proxy della precedente prova. La versione funzionale è conclusa; nuove funzionalità sono rinviate a versioni future.


## Versioning e manutenzione

Prima versione funzionalmente conclusa: **1.0.0**, riferimento **25 ottobre 2026**. Versioni correnti: backend **1.3.0**, frontend **1.2.0**. POM e nome JAR nel Dockerfile sono allineati; il cambio dei manifest non crea automaticamente un tag Git o una GitHub Release.

- **PATCH** (`1.0.1`): correzioni compatibili e manutenzione/refactoring senza cambiare il contratto pubblico.
- **MINOR** (`1.1.0`): nuove funzionalità compatibili.
- **MAJOR** (`2.0.0`): modifiche incompatibili del contratto pubblico.

## Autore

**Fabio Zagaria · fabiozagariadev** — Junior Backend Developer con competenze full stack.

[Portfolio](https://fabio-zagaria-portfolio.vercel.app/) · [GitHub](https://github.com/fabiozagaria)
