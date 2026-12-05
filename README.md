# KisanHaat Bihar AI — Fair Price & Buyer Finder for Bihar Farmers

Offline-first AI Fair Price &amp; Buyer Finder for Bihar farmers—comparing local haat rates, PACS MSP procurement, and wholesale hubs after transport costs.
**Built for PromptWars x Quad Patna (AgriTech Bihar) | Hack2Skill & Google for Developers**

## 1. The Problem (Post-APMC Bihar Reality)
Since Bihar repealed its APMC Act in 2006, smallholder farmers lack regulated mandis for transparent daily price discovery. As a result, farmers often sell paddy, wheat, maize, and pulses at the farm gate to local middlemen (*bicholiyas*) at 10–18% below Minimum Support Price (MSP) because they cannot easily compare net earnings across nearby village *haats*, government PACS procurement centers, and district wholesale hubs.

Additionally, existing AgriTech apps fail in rural Bihar due to:
- Heavy JavaScript frameworks that lag on budget Android smartphones.
- Patchy 2G/4G mobile internet in agricultural fields.
- Complex dashboards that ignore transport deductions and moisture rules.

## 2. Our Solution (Crop Cycle Stage 03: Selling — Fair Pricing & Finding Buyers)
**KisanHaat Bihar AI** is an ultra-lightweight , offline-ready web application built specifically for basic smartphones and low-connectivity environments in Bihar. It helps farmers calculate their **true Net Take-Home Profit** after transport expenses and connects them with the best local buyer.

### Key Features
- **Net Profit Buyer Comparator:** Compares three real selling channels side-by-side—**Local Village Haat**, **Block PACS (Official 2026-27 MSP)**, and **District Wholesale Hub**—automatically deducting distance-based transport costs (`Distance × ₹16/km`) to highlight the highest net take-home payout.
- **Official 2026-27 MSP & Moisture Grading:** Benchmarks farmer quotes against official 2026-27 MSP rates (Paddy ₹2,441/qtl, Wheat ₹2,585/qtl, Masoor ₹7,000/qtl, Mustard ₹6,200/qtl) and adjusts for grain moisture (< 17% FAQ standard vs. high moisture).
- **AI Selling & Negotiation Advisor (Gemini API + Smart Fallback):** Generates 3 clear, actionable selling tips in simple English—explaining why the top buyer wins, how to prevent moisture deductions, and providing a **1-tap WhatsApp/SMS Buyer Offer** message.
- **Crowdsourced Local Haat Rate Updater:** Enables farmers to report live daily *haat* prices in their district/block, immediately updating the comparison engine and caching rates locally.
- **Offline-First Field Mode:** Uses `localStorage` caching and zero external dependencies so previously loaded market comparisons and crowdsourced rates work with zero internet signal.

## 3. Tech Stack
- **Frontend:** Semantic HTML5, Responsive Mobile-First CSS3, Vanilla JavaScript (ES6+)
- **AI Integration:** Google Gemini API (`gemini-2.5-flash`) with deterministic offline rule-based fallback
- **Offline Storage:** Browser `localStorage` state persistence for zero-network reliability
- **Hosting:** GitHub Pages

## 4. How to Run Locally
1. Clone this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<sudhanshurajbarnwal>/kisanhaat-bihar-ai.git
