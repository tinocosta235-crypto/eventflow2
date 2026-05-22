# Phorma (EventFlow) — Documento di Specifica Funzionale e Tecnica

### Richiesta di Preventivo per Sviluppo Software

| | |
|---|---|
| **Progetto** | Phorma — Piattaforma SaaS B2B per la gestione professionale di eventi (codename `eventflow`) |
| **Tipo documento** | Capitolato tecnico-funzionale a corredo di Richiesta di Offerta (RDO/RFP) |
| **Destinatario** | Software House / Fornitore di sviluppo |
| **Versione** | 1.0 |
| **Data** | 22 maggio 2026 |
| **Riservatezza** | Documento confidenziale — uso riservato alle parti in fase di offerta |

---

## 1. Premessa e scopo del documento

Il presente documento descrive in modo organico la soluzione **Phorma** (di seguito anche "la Piattaforma"), una piattaforma SaaS B2B multi-tenant per la gestione end-to-end di eventi destinata ad **agenzie di event management**.

Lo scopo del documento è duplice:

1. **Fornire al Fornitore** tutte le informazioni funzionali, tecniche e architetturali necessarie a comprendere l'ambito di lavoro;
2. **Consentire la formulazione di un preventivo dettagliato** sulle lavorazioni, articolato per moduli e fasi, secondo la struttura di stima proposta al §12.

Il Fornitore è invitato a formulare l'offerta utilizzando lo schema di Work Breakdown Structure (WBS) e la tabella di stima riportati al §12, integrandoli con eventuali osservazioni tecniche, rischi e proposte migliorative.

> **Nota sullo stato dell'arte.** Esiste già un prototipo funzionante (MVP) che implementa gran parte dei moduli descritti. Il Fornitore dovrà indicare in offerta se intende: (a) **proseguire e industrializzare** la base di codice esistente, oppure (b) **riscrivere** specifici moduli. Le due opzioni vanno quotate separatamente ove rilevante (cfr. §12.4).

---

## 2. Visione e obiettivi di business

### 2.1 Visione
Phorma vuole essere il **sistema operativo dell'evento**: un'unica piattaforma in cui un'agenzia gestisce l'intero ciclo di vita di un evento — dalla creazione del form di iscrizione fino all'analisi post-evento — riducendo l'uso di fogli di calcolo, email manuali e strumenti scollegati.

### 2.2 Obiettivi misurabili
- Ridurre il tempo di set-up di un nuovo evento del **70%** tramite template e automazioni.
- Centralizzare comunicazioni email con **tracciamento** (aperture, click, bounce) e mittenti verificati.
- Automatizzare attività ripetitive tramite **agenti AI** (reportistica, audit dei form, suggerimenti di flusso, drafting email).
- Garantire **isolamento multi-tenant** e conformità **GDPR** by design.

### 2.3 Modello di vendita
SaaS in abbonamento, multi-tenant, con piani (`FREE` / a salire). Ogni cliente = un'organizzazione (tenant) con propri utenti, eventi e dati completamente segregati.

---

## 3. Attori e ruoli

### 3.1 Utenti interni (back-office agenzia)
Gerarchia ruoli (RBAC) crescente: **VIEWER < MEMBER < ADMIN < OWNER**.

| Ruolo | Permessi sintetici |
|-------|--------------------|
| **VIEWER** | Sola lettura di eventi, iscrizioni, analytics |
| **MEMBER** | Gestione operativa eventi, form, email, hospitality, check-in |
| **ADMIN** | Gestione team, integrazioni, impostazioni org, mittenti email |
| **OWNER** | Pieno controllo, fatturazione, cancellazione org, esportazioni GDPR |

### 3.2 Utenti esterni
- **Partecipante / iscritto**: compila il form di registrazione pubblico (senza autenticazione), riceve email, effettua check-in.
- **Membro del team invitato**: accede tramite link di invito con token.

### 3.3 Attori non umani
- **Agenti AI**: producono *proposte* sottoposte ad approvazione umana (human-in-the-loop).
- **Sistemi esterni**: Resend (email), Anthropic (AI), Google/Microsoft (calendar/identity), Salesforce (CRM), provider viaggi/hospitality.

---

## 4. Ambito funzionale — Moduli

Di seguito i moduli funzionali della Piattaforma. Ciascuno è corredato da descrizione, funzionalità e note per la stima.

### 4.1 Autenticazione, Organizzazioni e Team
- Registrazione nuova organizzazione (signup) e login (email/password con hashing bcrypt).
- Gestione sessione e ruoli (NextAuth, sessioni JWT con `organizationId` e `role`).
- **Inviti team** via token monouso con scadenza; pagina pubblica di accettazione invito.
- Gestione membri: assegnazione/modifica ruolo, rimozione.
- Impostazioni organizzazione: nome, slug, logo, sito, piano.
- **Profilo utente**: dati personali, cambio password.

### 4.2 Gestione Eventi
- CRUD eventi (titolo, date, location, descrizione, slug pubblico, capienza, stato).
- **Duplicazione evento** (clonazione configurazione completa).
- **Generazione evento assistita da AI** (da prompt a struttura evento).
- Dashboard evento con KPI sintetici.
- Tutto scoped per `organizationId`.

### 4.3 Form Builder & Registrazione pubblica
- **Costruttore di form** drag&drop con tipologie campo configurabili (testo, select, checkbox, ecc.), campi obbligatori, ordinamento.
- **Plugin di registrazione**: tema form, sessioni/agenda, opzioni di registrazione modulari.
- **Pagina pubblica `/register/[slug]`** senza autenticazione, responsive, validazione lato server.
- Gestione **liste d'attesa** (waitlist) con promozione automatica.
- Conferma iscrizione via email transazionale.

### 4.4 Masterlist & Gestione Partecipanti
- Vista tabellare delle iscrizioni con filtri/ricerca.
- **Import partecipanti da file** (Excel/CSV) con anteprima e mappatura colonne.
- **Export** partecipanti; template di importazione scaricabile.
- Operazioni **bulk** (azioni massive).
- Gestione campi dinamici per iscrizione (`RegistrationField`).
- Gruppi evento (`EventGroup`) per segmentazione.

### 4.5 Email Studio (comunicazioni)
- **Email builder** drag&drop a blocchi (canvas) con branding org (header/footer globali).
- CRUD **template email** per evento; template plain-text o JSON builder.
- **Campagne** email e **invio massivo in batch** (Resend Batch API, batch da 100).
- **Mittenti verificati** (`OrgEmailSender`): verifica dominio via Resend Domains API, gestione record DNS, mittente di default per org, stati PENDING/VERIFIED/FAILED.
- **Tracciamento** eventi email via webhook Resend (OPEN/CLICK/BOUNCE/SPAM/DELIVERED) con validazione HMAC.
- **Unsubscribe** B2C: token HMAC firmato, pagina pubblica di disiscrizione, filtro automatico in invio.
- Email transazionali predefinite: conferma iscrizione, conferma/promozione waitlist, reminder evento, email custom.
- **Email test** e **email scoring** assistito da AI.

### 4.6 Hospitality (alloggi)
- **Libreria hotel** org-scoped con tipologie camera (`RoomType`).
- **Allotment** per evento (`HotelAllotment`): contingenti camere.
- **Assegnazione camere** ai partecipanti (`RoomAssignment`).
- Integrazioni hospitality (predisposizione provider esterni: Booking, Amadeus).

### 4.7 Travel (viaggi e percorsi)
- **Risorse viaggio riutilizzabili** (`TravelResource`).
- **Percorsi compositi** (`TravelRoute`): tappe ordinate (`RouteStep`) di tipo `TRAVEL` o `ACCOMMODATION`, parametri (location/data di partenza, ospiti extra, visibilità, richieste di modifica).
- **Assegnazione percorsi ai gruppi** (`RouteGroupAssignment`, relazione M:N).
- Gestione viaggi legacy per-partecipante (`TravelEntry`).

### 4.8 Check-in
- App di **check-in con QR code** (scansione `jsqr`, generazione `qrcode`).
- Generazione **badge** partecipante.
- Registro check-in (`CheckIn`).

### 4.9 Analytics & KPI
- **Configurazione KPI** per evento (`KpiConfig`).
- **Snapshot KPI** storicizzati (`KpiSnapshot`) per trend.
- Dashboard analytics con pannello AI.
- Benchmark a livello organizzazione.

### 4.10 Event Flow Builder (automazioni)
- **Canvas visuale** di costruzione flussi (`@xyflow/react`) con nodi e istanze (`FlowNodeInstance`).
- **Trigger ed esecuzione** flussi (runtime), storico run.
- **Task ad azione manuale** (`ManualActionTask`) con policy.
- **Generazione flusso assistita da AI** e **demo pack**; template di flusso; modalità test.
- Contratto nodo documentato (estensibilità).

### 4.11 Layer Agenti AI
- Agenti specializzati: **report**, **email-tracker**, **form-audit**, **flow-consultant**, **score-monitor**, **email-draft**, **chat** conversazionale evento-scoped.
- **Context RAG** (`buildEventAgentContext`) con cache DB (TTL 5 min) che aggrega dati evento.
- **Pattern agentic loop** con tool use.
- **Workflow proposte** (`AgentProposal`, stati PENDING/approvato/rifiutato) con coda di approvazione umana e log azioni (`AgentActionLog`).
- Modelli differenziati per task (Sonnet per ragionamento, Haiku per task leggeri).

### 4.12 Integrazioni
- **Google** e **Microsoft**: OAuth (connect/callback), `OrgIntegration` con stati CONNECTED/EXPIRED/REVOKED.
- **Salesforce**: contratto di integrazione CRM (mock V1) per export iscrizioni.
- **API Key** per integrazioni in/out.
- Predisposizione provider: Amadeus, Booking, WhatsApp, Telegram.

### 4.13 GDPR, Audit & Compliance
- **Esportazione/cancellazione dati GDPR** a livello org.
- **Audit log** (`AuditLog`) delle azioni sensibili, con consultazione.
- Pagine legali statiche: Privacy Policy, Termini di Servizio.

---

## 5. Requisiti non funzionali

| Categoria | Requisito |
|-----------|-----------|
| **Multi-tenancy** | Isolamento completo dei dati per `organizationId`; nessun accesso cross-tenant; enforcement applicativo tramite helper `requireMember`/`requireOwner`. |
| **Sicurezza** | Hashing password bcrypt; token HMAC firmati (unsubscribe, webhook); validazione webhook Resend; OAuth per integrazioni; protezione OWASP Top 10. |
| **Rate limiting** | Limitazione richieste (Upstash Redis / Ratelimit) su endpoint sensibili e pubblici. |
| **Performance** | Caching contesto AI (TTL 5 min); invio email in batch; query Prisma org-scoped indicizzate. |
| **Scalabilità** | Architettura serverless-ready (Next.js App Router); pooling DB Supabase (porta 6543 in prod). Piano di scalabilità a 3 tier documentato. |
| **Affidabilità** | Retry con backoff esponenziale su operazioni di rete; logging strutturato. |
| **Accessibilità & UX** | UI in **italiano**, componenti Radix UI accessibili, design system coerente (brand `#7060CC`). |
| **i18n** | Interfaccia attualmente in italiano; predisposizione per internazionalizzazione (da valutare in offerta). |
| **Osservabilità** | Logging, audit trail, tracciabilità eventi email; predisposizione monitoring. |
| **Conformità** | GDPR (export/cancellazione, opt-out, privacy/terms). |

---

## 6. Stack tecnico richiesto

| Layer | Tecnologia | Versione |
|-------|-----------|----------|
| Framework | Next.js (App Router) | 16 |
| UI | React | 19 |
| Linguaggio | TypeScript (strict) | 5 |
| ORM | Prisma | 5/7 |
| Database | PostgreSQL (Supabase) | — |
| DB Adapter | `@prisma/adapter-pg` / `pg` | — |
| Auth | NextAuth | 5 (beta) |
| Styling | Tailwind CSS | 4 |
| Componenti UI | Radix UI | — |
| Email | Resend (+ Batch API, Domains API, Webhooks) | — |
| AI | Anthropic Claude (Sonnet 4.6 / Haiku 4.5) | — |
| Flow canvas | `@xyflow/react` | 12 |
| Drag & drop | `@dnd-kit` | — |
| State | Zustand | 5 |
| Rate limit / cache | Upstash Redis + Ratelimit | — |
| File import/export | `xlsx` | — |
| QR | `qrcode` + `jsqr` | — |

> Il Fornitore può proporre varianti tecnologiche motivate; ogni deviazione dallo stack sopra deve essere esplicitata e quotata.

---

## 7. Architettura di sistema

### 7.1 Vista logica
```
┌────────────────────────────────────────────────────────────┐
│                    Client (Browser)                          │
│   Next.js App Router · React 19 · Tailwind 4 · Radix UI      │
│   Flow canvas (xyflow) · Email/Form builder (dnd-kit)        │
└───────────────────────────┬──────────────────────────────────┘
                            │  HTTPS
┌───────────────────────────▼──────────────────────────────────┐
│              Next.js Route Handlers (API)                     │
│   Auth (NextAuth) · RBAC (requireMember/requireOwner)        │
│   Eventi · Form · Email · Hospitality · Travel · Flow · AI    │
│   Rate limiting (Upstash) · Audit · GDPR                     │
└───┬───────────┬───────────┬───────────┬───────────┬──────────┘
    │           │           │           │           │
┌───▼───┐  ┌────▼────┐  ┌───▼────┐  ┌───▼─────┐  ┌──▼────────┐
│Postgres│  │ Resend  │  │Anthropic│ │ Upstash │  │ OAuth/CRM │
│Supabase│  │ (email) │  │  (AI)   │ │ (Redis) │  │G/MS/SFDC  │
│ Prisma │  └─────────┘  └─────────┘ └─────────┘  └───────────┘
└────────┘
```

### 7.2 Pattern architetturali
- **API-first**: ogni funzione esposta tramite Route Handler con autorizzazione org-scoped.
- **Human-in-the-loop AI**: gli agenti non eseguono azioni dirette ma generano proposte approvabili.
- **Event-driven email tracking**: webhook in ingresso aggiornano lo stato di consegna.
- **Caching del contesto AI** per contenere costi e latenza.

### 7.3 Modello dati (sintesi)
~36 modelli Prisma. Aggregati principali:
- **Organization** → UserOrganization, Event, Hotel, OrgEmailSender, OrgEmailTemplate, OrgIntegration, OrgInvite.
- **Event** → Registration, FormField, EmailTemplate, EmailSendLog (→ EmailTrackingEvent), EventGroup, HotelAllotment (→ RoomAssignment), TravelResource, TravelRoute (→ RouteStep, RouteGroupAssignment), AgentProposal, AgentActionLog, AgentContextCache, KpiConfig, KpiSnapshot, FlowNodeInstance, ManualActionTask, EventPlugin, CheckIn.
- **Autenticazione**: User, Account, Session, VerificationToken.

Lo schema completo (`prisma/schema.prisma`, ~676 righe) e l'SQL (`schema.sql`) sono disponibili come allegati tecnici.

---

## 8. Inventario API (alto livello)

La Piattaforma espone ~95 endpoint (Route Handlers). Aree principali:
- `auth/*`, `org/*` (team, inviti, mittenti email, hotel, settings, GDPR, audit, AI proposals)
- `events/*` (CRUD, duplicate, ai-generate, masterlist, badge, crm/salesforce)
- `events/[id]/emails/*` (template, campaigns, send batch)
- `events/[id]/hospitality/*`, `travel/*`, `routes/*`, `travel-resources/*`
- `events/[id]/flow/*` (CRUD, generate, runs, tasks, template, test, policy, demo-pack)
- `events/[id]/ai/*` (agents: report, email-tracker, form-audit, flow-consultant, score-monitor, email-draft; chat, analyze, approvals, proposals)
- `events/[id]/analytics/*`, `kpi-config`
- `participants/*` (CRUD, bulk, import-file, export, template)
- `register/[slug]`, `checkin`, `unsubscribe`, `webhooks/resend`
- `integrations/*` (google, microsoft, apikey)

L'elenco dettagliato degli endpoint con metodi e payload sarà fornito come allegato (Swagger/contratto API da formalizzare in fase 1).

---

## 9. Interfaccia utente e Design System

- **Layout**: TopNav fissa (h-56px) + sidebar contestuale (w-224px) + area principale.
- **Brand**: viola Phorma `#7060CC`; card bianche con bordo tenue; loading con spinner.
- **Componenti**: tutti su Radix UI, wrappati in `@/components/ui/*` (Card, Button, Badge, Input, Textarea, Toast, ecc.).
- **Lingua**: tutti i testi UI in **italiano**.
- **Stati con badge colorati**: green=confermato, yellow=in attesa, red=annullato/errore, purple=waitlist.
- **Builder visuali**: Flow Builder (canvas nodi), Email Builder (blocchi), Form Builder (drag&drop).

Il Fornitore dovrà rispettare il design system esistente o, in alternativa, proporre un design system equivalente da validare.

---

## 10. Vincoli, assunzioni e dipendenze

### 10.1 Vincoli
- Stack tecnologico vincolato (cfr. §6) salvo deroghe motivate.
- Conformità GDPR obbligatoria.
- UI in italiano.

### 10.2 Assunzioni
- Le chiavi/account dei servizi terzi (Supabase, Resend, Anthropic, OAuth, Upstash) sono forniti dal Committente.
- L'hosting di produzione (es. Vercel + Supabase) è a carico/scelta del Committente, salvo diversa proposta.

### 10.3 Dipendenze esterne
- **Resend** (deliverability, verifica dominio DNS).
- **Anthropic** (disponibilità modelli, costi a consumo).
- **Provider OAuth** Google/Microsoft (configurazione app).
- **Salesforce / Amadeus / Booking / WhatsApp / Telegram**: integrazioni opzionali/future.

---

## 11. Criteri di accettazione e qualità

- **Test**: copertura unit/integration sui moduli critici (auth, multi-tenancy, invio email, billing-ready); E2E sui flussi chiave (registrazione → email → check-in).
- **Type safety**: `tsc --noEmit` senza errori (esclusi conflitti noti `@types/pg`/adapter documentati).
- **Sicurezza**: revisione OWASP, test isolamento multi-tenant, validazione token/webhook.
- **Performance**: tempi di risposta API e invio batch entro soglie da concordare in SLA.
- **Documentazione**: README, guida deploy, contratto API, runbook QA.
- **Definizione di "Done"** per funzionalità: implementata + testata + documentata + revisionata.

---

## 12. Struttura per la stima e richiesta di preventivo

Il Fornitore è invitato a **quotare per fasi e per modulo**. Si propone la seguente WBS. Le colonne *Effort (gg/uomo)* e *Importo* sono da compilare a cura del Fornitore.

### 12.1 Fasi di progetto (WBS macro)

| # | Fase | Descrizione | Effort (gg) | Importo € |
|---|------|-------------|-------------|-----------|
| F0 | **Discovery & Setup** | Analisi requisiti, formalizzazione contratto API, setup ambienti (dev/staging/prod), CI/CD, schema DB | | |
| F1 | **Core platform** | Auth, multi-tenancy/RBAC, organizzazioni, team, inviti, impostazioni | | |
| F2 | **Eventi & Form & Registrazione** | CRUD eventi, duplicazione, form builder, pagina pubblica, waitlist | | |
| F3 | **Partecipanti & Masterlist** | Tabella, import/export, bulk, gruppi, campi dinamici | | |
| F4 | **Email Studio** | Builder, template, mittenti verificati (DNS/Resend), invio batch, tracking webhook, unsubscribe | | |
| F5 | **Hospitality & Travel** | Hotel, allotment, room assignment, travel resources, routes/steps, gruppi | | |
| F6 | **Check-in** | App QR, badge, registro | | |
| F7 | **Analytics & KPI** | Config KPI, snapshot, dashboard | | |
| F8 | **Flow Builder** | Canvas, runtime, run, task manuali, policy, test | | |
| F9 | **AI Layer** | Agenti, context RAG, proposte/approvazioni, chat, scoring | | |
| F10 | **Integrazioni** | Google, Microsoft, Salesforce, API key | | |
| F11 | **GDPR / Audit / Legal** | Export/cancellazione, audit log, privacy/terms | | |
| F12 | **Hardening & Go-live** | Sicurezza, performance, rate limiting, test E2E, deploy, documentazione | | |
| | **TOTALE** | | | |

### 12.2 Voci accessorie da quotare separatamente
- Project management e coordinamento.
- QA dedicata e test automatizzati.
- Migrazione dati / seed iniziale.
- Manutenzione evolutiva e correttiva (canone mensile).
- SLA e supporto post go-live.
- Formazione utenti / handover.

### 12.3 Modello di ingaggio
Indicare la modalità proposta: **a corpo (fixed price)** per fase, **time & material**, o modello **misto** (discovery a T&M, sviluppo a corpo). Specificare tariffe giornaliere per seniority.

### 12.4 Opzione "base esistente"
Indicare separatamente l'effort per **riuso/industrializzazione dell'MVP esistente** rispetto a uno **sviluppo from scratch**, per ciascun modulo ove rilevante.

### 12.5 Tempistiche
Fornire un **cronoprogramma** (Gantt sintetico) con milestone, dipendenze e data stimata di go-live.

---

## 13. Deliverable attesi dal Fornitore

1. **Offerta tecnico-economica** con WBS compilata (§12) e cronoprogramma.
2. **Proposta architetturale** con eventuali deviazioni motivate.
3. **Piano di QA e test**.
4. **Codice sorgente** versionato, **documentazione tecnica**, **contratto API**.
5. **Guida deploy** e runbook operativo.
6. **Sessioni di handover** e formazione.

---

## 14. Modalità di risposta

Il Fornitore è pregato di inviare l'offerta comprensiva di: WBS valorizzata, cronoprogramma, modello di ingaggio, referenze su progetti analoghi (SaaS multi-tenant, integrazioni email/AI), e CV sintetici del team proposto. Restiamo a disposizione per una sessione di Q&A tecnica e per la consegna degli allegati (schema Prisma/SQL, inventario API, screenshot UI).

---

*Documento riservato — Phorma / EventFlow. Tutti i diritti riservati.*
