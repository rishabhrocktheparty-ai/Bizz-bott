# 🛒 REE — GRIH SANSAR WhatsApp Shopping Companion

> *"Think Before You Blink."*

REE is an AI-powered WhatsApp shopping companion for **GRIH SANSAR DEPARTMENTAL STORE** — a neighborhood grocery store that promotes thoughtful shopping over impulsive quick-commerce.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| **Smart Text Ordering** | Customers type grocery lists in natural language (English, Hindi, Hinglish). REE parses items, matches to inventory, and builds a basket with real prices. |
| **Image List Recognition** | Customers send photos of handwritten grocery lists. Gemini AI reads and converts them into structured orders. |
| **Voice Ordering** | Customers send voice notes. Gemini transcribes and extracts grocery items automatically. |
| **Smart Suggestions** | Complementary item suggestions based on basket contents (bread → butter, rice → dal). |
| **Recipe Engine** | Quick homemade recipe suggestions to promote cooking at home instead of ordering food delivery. |
| **Savings Calculator** | Shows customers how much they saved vs. quick-commerce apps after each order. |
| **Customer Memory** | Remembers purchase history, preferences, and shopping cycles. |
| **Reorder System** | One-tap reordering of previous baskets. |
| **Monthly Reminders** | Automated pantry-low reminders based on purchase cycle detection. |
| **Festival Bundles** | Special combos for Diwali, Holi, and other Indian festivals. |
| **Order Tracking** | Real-time delivery updates via WhatsApp. |

---

## 🏗️ Architecture

```
┌──────────────┐     ┌─────────────────┐     ┌──────────────┐
│   Customer   │────▶│ WhatsApp Cloud  │────▶│   Webhook    │
│  (WhatsApp)  │◀────│     API         │◀────│   Server     │
└──────────────┘     └─────────────────┘     └──────┬───────┘
                                                     │
                     ┌───────────────────────────────┤
                     │                               │
              ┌──────▼──────┐              ┌─────────▼────────┐
              │  Gemini AI  │              │  Message Handler  │
              │   Engine    │              │   (Orchestrator)  │
              │             │              │                   │
              │ • NLP Parse │              │ • Intent Routing  │
              │ • Voice STT │              │ • Basket Mgmt     │
              │ • Image OCR │              │ • Order Flow      │
              │ • Recipes   │              │ • Suggestions     │
              └─────────────┘              └────────┬──────────┘
                                                    │
                     ┌──────────────────────────────┤
                     │              │               │
              ┌──────▼─────┐ ┌─────▼──────┐ ┌──────▼──────┐
              │  Customer  │ │  Product   │ │   Order     │
              │  Memory DB │ │  Catalog   │ │   System    │
              └────────────┘ └────────────┘ └─────────────┘
```

---

## 📁 Project Structure

```
ree-whatsapp-bot/
├── package.json
├── .env.example
├── README.md
├── src/
│   ├── index.js              # Express server + Admin API
│   ├── config.js              # Configuration
│   ├── whatsapp/
│   │   ├── webhook.js         # WhatsApp webhook (GET verify + POST messages)
│   │   └── sender.js          # WhatsApp message sender (text, buttons, lists, reactions)
│   ├── gemini/
│   │   ├── client.js          # Gemini API client (text, image, audio)
│   │   └── prompts.js         # System prompts (REE personality, image, recipe, intent)
│   ├── engine/
│   │   ├── handler.js         # Core message handler (orchestrator)
│   │   ├── suggestions.js     # Smart complementary item engine
│   │   ├── recipes.js         # Recipe suggestion engine
│   │   ├── savings.js         # Savings calculator
│   │   └── reminders.js       # Cron-based pantry reminders
│   ├── database/
│   │   ├── connection.js      # SQLite setup + schema
│   │   ├── customers.js       # Customer CRUD
│   │   ├── products.js        # Product catalog
│   │   ├── orders.js          # Orders, baskets, conversations
│   │   └── seed.js            # Product catalog seed data (100+ items)
│   └── utils/
│       └── logger.js          # Winston logger
└── data/
    └── ree_store.db           # SQLite database (auto-created)
```

---

## 🚀 Quick Start

### 1. Prerequisites

- **Node.js** v18+
- **WhatsApp Business API** access (via Meta Business Suite)
- **Google Gemini API** key
- A server with public HTTPS endpoint (for webhook)

### 2. Installation

```bash
git clone <your-repo-url>
cd ree-whatsapp-bot
npm install
```

### 3. Configuration

```bash
cp .env.example .env
# Edit .env with your actual keys
```

Required environment variables:
- `WHATSAPP_PHONE_NUMBER_ID` — from Meta Business Suite
- `WHATSAPP_ACCESS_TOKEN` — permanent access token
- `WHATSAPP_VERIFY_TOKEN` — any string you choose (for webhook verification)
- `GEMINI_API_KEY` — from Google AI Studio

### 4. Seed Database

```bash
node src/database/seed.js
```

This loads 100+ Indian grocery products with real pricing, Hindi names, common aliases, and quick-commerce comparison prices.

### 5. Start Server

```bash
# Production
npm start

# Development (auto-restart on changes)
npm run dev
```

### 6. Configure Webhook

In Meta Business Suite → WhatsApp → Configuration:
- **Webhook URL:** `https://your-domain.com/webhook`
- **Verify Token:** same as `WHATSAPP_VERIFY_TOKEN` in .env
- Subscribe to: `messages`

---

## 🔌 Admin API

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Health check |
| `/api/orders` | GET | List orders (query: `?status=confirmed&limit=20`) |
| `/api/orders/:id/status` | PATCH | Update order status |
| `/api/products` | GET | List products (query: `?search=atta&category=Staples`) |
| `/api/products` | POST | Add/update single product |
| `/api/products/bulk` | POST | Bulk import products |

---

## 🧠 How Gemini AI Powers REE

### 1. Natural Language Understanding
Gemini receives the customer's message along with a rich system prompt containing the customer's profile, current basket, purchase history, and the full product catalog. It returns structured JSON with the reply text, detected intent, and actionable data.

### 2. Image Processing
When a customer sends a photo of a handwritten list, Gemini's vision capabilities extract text, identify grocery items, and return structured data with confidence scores.

### 3. Voice Processing  
Voice messages are sent to Gemini's multimodal endpoint for transcription and intent extraction, supporting English, Hindi, and Hinglish.

### 4. Recipe Generation
Gemini generates contextual recipes based on available ingredients and recent purchases, promoting home cooking over food delivery.

---

## 🛡️ Key Design Decisions

### REE Never Identifies as AI
Every prompt is hardcoded to prevent REE from revealing its AI nature. REE is always "your shopping companion at GRIH SANSAR."

### Real Prices, Always
Unlike the current implementation (which shows ₹0), this system maps every item to the product catalog. Items without prices are flagged for clarification.

### Basket Modification (Not Replacement)
When a customer says "add paneer masala," the system adds to the existing basket instead of creating a new one. This was a critical bug in the previous implementation.

### Suggestion Guardrails
- Maximum 2 suggestions per order
- No repeat suggestions for 3 orders after decline
- Always include opt-out phrasing
- Price transparency on every suggestion

### Message Frequency Limits
- Max 2 proactive messages per week
- Pause for 14 days after 2 unanswered messages
- Immediate opt-out compliance

---

## 📊 Issues Fixed from Current Implementation

Based on the WhatsApp screenshots analyzed:

| Issue | Status |
|-------|--------|
| All prices showing ₹0 | ✅ Fixed — real pricing from catalog |
| New basket created on modify | ✅ Fixed — proper basket modification |
| Missing paneer masala not added | ✅ Fixed — Gemini understands "add X to basket" |
| No smart suggestions | ✅ Fixed — affinity engine with 25+ pairings |
| No savings messaging | ✅ Fixed — post-order savings comparison |
| Inconsistent language | ✅ Fixed — Gemini handles Hindi/Hinglish naturally |
| No delivery nudge | ✅ Fixed — free delivery threshold alerts |
| No customer memory | ✅ Fixed — full purchase history & cycle detection |

---

## 🔮 Future Expansion

### Phase 2
- Family accounts (multiple users per household)
- Smart budget mode (monthly spending tracker)
- WhatsApp Pay integration
- Recipe-based auto-shopping lists

### Phase 3
- Loyalty programme (GRIH Coins)
- Neighbourhood sharing & referrals
- Predictive inventory alerts
- Health-conscious shopping mode
- Multi-language support (Hindi, Marathi, Tamil)

---

## 📝 License

Proprietary — GRIH SANSAR DEPARTMENTAL STORE

---

> *"Think Before You Blink."*
