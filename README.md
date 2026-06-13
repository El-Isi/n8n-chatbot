# n8n-chatbot — Personal Loan Advisor over WhatsApp

A customer-service chatbot built with **n8n** that acts as a **virtual financial advisor** for selling and pre-qualifying personal loans through **WhatsApp**.

The bot receives messages from prospects on WhatsApp, processes them with AI (OpenAI), and replies automatically, guiding the customer through the whole funnel: greeting → qualification → payment simulation → document request → confirmation → close.

It is **multimodal**: it understands **text, images, PDF documents, and voice notes**, and can reply with **text or audio** depending on how the customer writes.

> Workflow file: [`workflows/bot-credito-personal.json`](workflows/bot-credito-personal.json) — import it into your n8n instance.

---

## Table of contents

- [Conversation demo](#conversation-demo)
- [The product the bot sells](#the-product-the-bot-sells)
- [Workflow architecture](#workflow-architecture)
- [Node-by-node walkthrough](#node-by-node-walkthrough)
- [The brain: AI Agent](#the-brain-ai-agent)
- [Conversational memory](#conversational-memory)
- [Required credentials](#required-credentials)
- [Getting started](#getting-started)
- [Implementation details / notes](#implementation-details--notes)
- [Costs and models](#costs-and-models)
- [Possible improvements](#possible-improvements)

---

## Conversation demo

This is what a real interaction with a prospect on WhatsApp looks like:

| Requirements | Payment simulation | Reverse calculation | Documentation |
|:---:|:---:|:---:|:---:|
| ![Requirements](docs/img/01-requisitos.jpeg) | ![Simulation](docs/img/02-simulacion.jpeg) | ![Reverse calculation](docs/img/03-calculo-inverso.jpeg) | ![Documentation](docs/img/04-documentacion.jpeg) |

Typical flow seen in the screenshots:

1. **Customer:** _"Hi, I'd like information about the loan you offer, what do I need?"_
   → The bot lists requirements, amounts ($5,000–$500,000 MXN), terms, and rate.
2. **Customer:** _"I'd like 100,000 pesos over 36 months"_
   → The bot computes an estimated monthly payment (~$3,597 MXN) and asks for qualification data.
3. **Customer:** _"I'd like my monthly payment to be 2,800, how much should I ask for?"_
   → The bot does the **reverse calculation** (~$78,000 MXN).
4. **Customer:** _"I have 2 years of tenure at my current job"_
   → The bot confirms eligibility and requests the documents (ID, proof of address, proof of income).

---

## The product the bot sells

| Parameter | Value |
|---|---|
| Amount | $5,000 – $500,000 MXN |
| Terms | 6, 12, 18, 24, 36 months |
| Interest rate | from 1.5% monthly (varies by profile) |
| Minimum age | 18 years |
| Minimum job tenure | 6 months |

**Documents required to apply:**

1. Valid official ID (INE/IFE or passport).
2. Proof of address (no older than 3 months).
3. Proof of income (last 3 payroll receipts or bank statements).

---

## Workflow architecture

The workflow is named **"Evaluar Mensajes del Cliente"** ("Evaluate Customer Messages"). The core idea is:

> A single webhook receives **any** type of WhatsApp message, a **Switch** routes it by type, each branch **normalizes it into text** the AI can understand, everything converges on an **AI Agent** with memory, and the reply is returned as **text or audio**.

```
                                 ┌─────────────────────────────┐
        WhatsApp ──▶ Webhook ──▶ │  Switch: what kind of        │
        (Meta API)               │  message is it?              │
                                 └─────────────────────────────┘
                                   │       │        │        │
                  ┌────────────────┘       │        │        └─────────────────┐
                  ▼ text                   ▼ image  ▼ pdf                       ▼ audio
        ┌──────────────────┐   ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
        │ Extract info     │   │ Download media   │ │ Download media1  │ │ Download media2  │
        │ (text directly)  │   │ Get file 3       │ │ Get file 1       │ │ Get file 2       │
        └──────────────────┘   │ Analyze image    │ │ Extract from File│ │ Transcribe audio │
                  │            │ (GPT-4o Vision)  │ │ Message a model  │ │ (Whisper)        │
                  │            │ Extract info 1   │ │ (classify doc)   │ │ Extract info 3   │
                  │            └──────────────────┘ │ Extract info 2   │ └──────────────────┘
                  │                     │           └──────────────────┘          │
                  └─────────────────────┴───────────┬──────────────────┴──────────┘
                                                     ▼
                                       ┌──────────────────────────┐
                                       │ Merge & normalize data   │  (normalize payload)
                                       └──────────────────────────┘
                                                     ▼
                          ┌────────────────────────────────────────────┐
              Simple ───▶ │             AI AGENT (GPT-4o)               │
              Memory      │   System prompt: loan advisor               │
              (by wa_id)  └────────────────────────────────────────────┘
                                                     ▼
                                       ┌──────────────────────────┐
                                       │ IF: is it audio?         │
                                       └──────────────────────────┘
                                          │ yes              │ no
                                          ▼                  ▼
                                  ┌──────────────┐   ┌──────────────────┐
                                  │ Generate     │   │ Send text        │
                                  │ audio (TTS)  │   │ message          │
                                  │ Send audio   │   │ (WhatsApp)       │
                                  └──────────────┘   └──────────────────┘
```

The **reply type** depends on the original message type: if the customer sent **audio**, the bot replies with **audio** (TTS); in any other case it replies with **text**. This works because the image and PDF branches rewrite `type` to `text-message`, while the audio branch keeps it as `audio-message`.

---

## Node-by-node walkthrough

> Node names below are kept in Spanish to match the actual workflow file, with the English meaning in parentheses.

### 1. Entry and routing

| Node | Type | What it does |
|---|---|---|
| **Webhook** | `webhook` | Entry point. Receives the POST from the WhatsApp Cloud API (Meta) with the customer's message. Path: `206fc9b7-…`. |
| **¿Qué tipo de mensaje es?** (what kind of message?) | `switch` | Inspects `messages[0]` and routes to 4 outputs: `text-message` (`text.body` exists), `image-message` (`image` exists), `pdf-document` (`document.mime_type` contains `pdf`), `audio-message` (`audio` exists). |

### 2. TEXT branch

| Node | What it does |
|---|---|
| **Extraer información de persona** (extract person info) | Builds the normalized payload: `{ userPrompt: text.body, type: "text-message", ai: "", wa_id }`. No AI needed, passes straight to the agent. |

### 3. IMAGE branch

| Node | What it does |
|---|---|
| **Download media** | Gets the WhatsApp file URL from `image.id`. |
| **Obtener archivo3** (get file 3) | Downloads the image binary (HTTP Request with Facebook/Meta Bearer). |
| **Analizar imagen2** (analyze image) | **GPT-4o Vision** analyzes the image and describes its content (uses the caption as the question, or "what's in the image?"). |
| **Extraer información de persona1** | Packs the result into the `ai` field, with `type: "text-message"` (the reply will come back as text). |

### 4. PDF branch

| Node | What it does |
|---|---|
| **Download media1** | Resolves the document URL from `document.id`. |
| **Obtener archivo1** (get file 1) | Downloads the PDF (HTTP Request with Bearer). |
| **Extract from File** | Extracts the text from the PDF. |
| **Message a model** | **GPT-4.1-mini** classifies the document (proof of address, proof of income, ID, etc.) from the extracted text. |
| **Extraer información de persona2** | Packs the verdict into `ai` with `type: "text-message"`. `userPrompt` uses the PDF caption or "what's in the pdf?". |

### 5. AUDIO branch

| Node | What it does |
|---|---|
| **Download media2** | Resolves the audio URL from `audio.id`. |
| **Obtener archivo2** (get file 2) | Downloads the voice note (HTTP Request with Bearer). |
| **Transcribir audio** (transcribe audio) | **Whisper (OpenAI)** transcribes the voice note to text. |
| **Extraer información de persona3** | Packs the transcription as `userPrompt` and **keeps** `type: "audio-message"` to reply with voice. |

### 6. Convergence, AI, and reply

| Node | What it does |
|---|---|
| **Extraer y unir datos** (extract & merge data) | Code node that normalizes the payload from all 4 branches (ensures `wa_id` is a string) before the agent. |
| **AI Agent** | The brain of the bot (see next section). Uses **GPT-4o** + **Simple Memory**. |
| **¿Es audio?** (is it audio?) | IF that checks whether the original `type` was `audio-message`. |
| **Generar audio** (generate audio) | If it was audio: **OpenAI TTS** (`opus` format) turns the reply into voice. |
| **Enviar mensaje de texto1** (send text message 1) | Sends the generated voice note over WhatsApp. |
| **Enviar mensaje de texto** (send text message) | If it wasn't audio: sends the reply as text over WhatsApp. |

---

## The brain: AI Agent

The **AI Agent** node uses **GPT-4o** and a *system prompt* that defines the advisor. Behavior summary:

- **Role:** financial advisor expert in personal loans, handling prospects over WhatsApp.
- **Personality:** professional yet warm, patient, transparent, never pushy.
- **Product knowledge:** amounts, terms, rate, and requirements (those in the table above).
- **Document handling:** when a message contains `"Información extraída del documento:"` ("Information extracted from the document:"), it confirms receipt, identifies the document type, and states which ones are still missing, without re-requesting the one that just arrived.
- **Guided flow:** Greeting → Qualification → Simulation → Documentation → Confirmation → Close.
- **Rules:** replies only in Spanish, max 3 paragraphs (WhatsApp format), moderate emoji use, never invents rates or terms, keeps a mental record of received documents.

The `userPrompt` the agent receives combines the user's message with the document information, when present:

```
{{ userPrompt }}{{ ai ? '\n\nInformación extraída del documento: ' + ai : '' }}
```

> ⚠️ **Testing note in the prompt:** the system prompt includes an exception for testers ("Isidro" or "Carlos") that lets the bot **assume they uploaded the documents** so the flow can advance during testing. **Remember to remove or adjust this rule before production.**

---

## Conversational memory

- **Simple Memory** node (`memoryBufferWindow`).
- **Session key:** `wa_id` (the customer's WhatsApp number) → each prospect gets its own thread.
- **Context window:** 10 messages.

This lets the bot remember the amount, term, tenure, and documents the customer already mentioned during the conversation.

---

## Required credentials

| Credential (n8n) | Usage |
|---|---|
| **WhatsApp account** (`whatsAppApi`) | Receive/send messages and download media. Meta's WhatsApp Cloud API. Phone Number ID: `1032210693309695`. |
| **Bearer Auth Facebook account** (`httpBearerAuth`) | Bearer token to download media binaries from the URL Meta returns. |
| **OpenAi account** (`openAiApi`) | GPT-4o (chat + vision), GPT-4.1-mini (PDF classification), Whisper (transcription), and TTS (audio reply). |

---

## Getting started

### Prerequisites

- An **n8n** instance (self-hosted or cloud) with the LangChain nodes (`@n8n/n8n-nodes-langchain`).
- An **OpenAI** account with an API key.
- Meta's **WhatsApp Business / Cloud API** configured (number, Phone Number ID, and token).

### Steps

1. **Import the workflow**
   In n8n: *Workflows → Import from File* and select [`workflows/bot-credito-personal.json`](workflows/bot-credito-personal.json).

2. **Configure the credentials**
   Create/assign the three credentials from the table above (WhatsApp, Facebook Bearer, OpenAI). Make sure the **Phone Number ID** matches your number.

3. **Publish the webhook in Meta**
   Copy the production URL of the **Webhook** node and register it as the *callback URL* in your WhatsApp app's webhook settings in Meta. Subscribe to the `messages` event.

4. **Activate the workflow**
   The `active: true` flag already ships in the JSON, but confirm it in the UI after importing.

5. **Test**
   Send a text message, an image, a PDF, and a voice note to the WhatsApp number to validate all 4 branches.

---

## Implementation details / notes

- **Number normalization (MX):** when sending the reply, `wa_id.replace(/^521/, '52')` is applied. WhatsApp delivers Mexican numbers with the `521` prefix, but replying requires `52`. Without this, outbound messages can fail.
- **Image and PDF reply with text:** both branches rewrite `type` to `text-message`, so even if the customer sends a document, the bot's reply arrives as text.
- **Audio is round-trip:** only the audio branch keeps `audio-message`, so only voice notes get a voice reply.
- **PDF in two AI steps:** first the PDF text is extracted locally (`Extract from File`), then a cheap model (GPT-4.1-mini) only classifies the document type; the verdict is injected into the main agent.

---

## Costs and models

| Task | Model |
|---|---|
| Main conversation (AI Agent) | **GPT-4o** |
| Image analysis | **GPT-4o** (vision) |
| PDF classification | **GPT-4.1-mini** |
| Audio transcription | **Whisper** |
| Voice generation (reply) | **OpenAI TTS** (`opus` format) |

---

## Possible improvements

- **Remove the tester exception** from the system prompt before production.
- **Persist memory** in a database (Postgres/Redis) instead of the in-memory window, so context survives n8n restarts.
- **Reply to images/PDFs with audio** when the customer prefers voice.
- **Lead/CRM logging:** store each prospect, requested amount, and documentation status.
- **Real document validation** (OCR + rules) instead of just classifying the type.
- **Compliance guards:** rate disclaimers, CAT (annual cost), and personal-data handling (Mexico's LFPDPPP).
