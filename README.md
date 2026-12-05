# Kisaan Sahayak — AI Farming, Weather & Fair Price Companion for Bihar Farmers

**Built for PromptWars x Quad Patna (AgriTech Bihar) | Hack2Skill, Google for Developers & Quad AI**

---

## 1. The Problem (Post-APMC Bihar Reality)
Since Bihar repealed its APMC Act in 2006, smallholder farmers lack regulated mandis for transparent daily price discovery. As a result, farmers frequently sell paddy, wheat, maize, pulses, and vegetables at the farm gate to local middlemen (*bicholiyas*) at 10–18% below Minimum Support Price (MSP) because they cannot easily compare true net earnings across nearby village *haats*, government PACS procurement centers, and district wholesale hubs.

Furthermore, farmers in rural Bihar face three major barriers with existing digital tools:
- **Entry-Level Smartphones:** Heavy web apps lag on budget Android devices.
- **Patchy Field Connectivity:** Mobile networks drop frequently in agricultural fields.
- **Actionable Local Guidance:** Farmers need immediate decisions on irrigation (*patwan*), grain drying before PACS procurement, and seasonal vegetable selection—not raw data dashboards.

---

## 2. Our Solution
**Kisaan Sahayak** is an ultra-lightweight, mobile-first, offline-resilient web application built specifically for smallholder farmers in Bihar. Addressing **Stage 02 (Growing)** and **Stage 03 (Selling: Fair Pricing & Finding Buyers)** of the crop cycle, it empowers farmers with live GPS weather advisories, a searchable seasonal vegetable calendar, and a net-profit buyer comparator.

### Key Features
1. **First-Open Bilingual Experience (English / Hindi):**
   - Greets users with an immediate **English / Hindi** language selector dialog (defaulting to English for seamless accessibility and evaluation) with a live `EN | हिंदी` header toggle.
2. **Live GPS Weather & Farmer Action Alert:**
   - Uses browser Geolocation and the **Open-Meteo API** (with automatic fallback to Hisua, Nawada, Bihar) to display live temperature, humidity, and 24-hour rain probability.
   - Translates weather metrics into plain-English farmer alerts—advising when to pause irrigation (*patwan*) before rain or sun-dry grain below the 17% moisture threshold for PACS acceptance.
3. **Fair Price & Net Profit Buyer Comparator:**
   - Compares three local selling channels side-by-side—**Local Village Haat / Farm Gate**, **Block PACS (Official 2026-27 MSP)**, and **District Wholesale Hub**.
   - Automatically calculates **Net Take-Home Profit** after deducting distance-based transport costs (`(Rate × Quantity) - (Distance_km × ₹16/km)`) and highlights the highest-earning option.
   - Supports official 2026-27 MSP benchmarks (Paddy ₹2,441/qtl, Wheat ₹2,585/qtl, Masoor ₹7,000/qtl, Mustard ₹6,200/qtl) and moisture grading deductions.
4. **AI Selling & Negotiation Advisor (Gemini API + Offline Fallback):**
   - Generates 3 concise selling tips explaining why the top buyer wins, how to prevent moisture deductions, and how to use MSP benchmarks during negotiation, paired with a **1-tap WhatsApp Buyer Offer** copy button.
5. **Searchable Bihar Seasonal Vegetable & Month Guide:**
   - Includes a real-time search bar and season filter pills (**Rabi**, **Kharif**, **Zaid / Garma**) covering 10 popular Bihar vegetables (Potato, Cauliflower, Tomato, Green Peas, Spinach, Onion, Okra, Bitter Gourd, Bottle Gourd, Brinjal) with best sowing months, harvest timelines, and local cultivation tips.
6. **Crowdsourced Local Haat Rate Updater & Offline Caching:**
   - Lets farmers report today's local *haat* price in their block, immediately updating the comparison engine and persisting data in `localStorage` for zero-signal field use.

---

## 3. Tech Stack
- **Frontend:** Semantic HTML5, Mobile-First Responsive CSS3, Vanilla JavaScript (ES6+)
- **Weather & Geolocation:** Browser Geolocation API, Open-Meteo Forecast API, OpenStreetMap Nominatim
- **AI Advisory:** Google Gemini API (`gemini-2.5-flash`) with deterministic offline rule-based fallback
- **Offline Storage:** Browser `localStorage` state persistence for patchy network resilience
- **Deployment:** GitHub Pages

---

## 4. How to Run
1. Open the live deployed link on any mobile or desktop browser.
2. Or run locally by cloning this repository and opening `index.html`:
   ```bash
   git clone [https://github.com/](https://github.com/)<sudhanshurajbarnwal>/kisaan-sahayak.git
   cd kisaan-sahayak
