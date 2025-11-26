# Real Estate Intelligence Agent

A full real-estate investment analysis system built using **n8n**, **Zillow (RapidAPI)**, **custom JavaScript financial modeling**, **OpenAI/OpenRouter LLMs**, **Google Sheets**, and **Gmail**.  
This agent fetches fresh listings, calculates investment metrics, generates an AI summary report, and emails it automatically.

---

## 🚀 Features
- Pulls live listings from Zillow (via RapidAPI)
- Filters by user preferences (location, price range, beds, property type)
- Extracts detailed listing attributes
- Runs a complete financial model:
  - Down payment, loan amount, interest  
  - Monthly mortgage payment  
  - Property tax, insurance, maintenance  
  - Cap Rate, Cash-on-Cash ROI  
  - Monthly & annual cash flow
- Aggregates all properties for a portfolio summary
- Uses LLM to generate:
  - Market overview  
  - Top deals by ROI & Cap Rate  
  - Risk flags (negative cash flow, overpriced listings)
- Logs all properties into Google Sheets
- Sends a polished email report via Gmail

---

## 🧰 Tech Stack
- **n8n workflow automation**  
- **Zillow (RapidAPI)**  
- **Custom JavaScript financial model**  
- **OpenAI/OpenRouter LLMs**  
- **Google Sheets API**  
- **Gmail API**

---

## 🔧 Workflow Overview
1. Set search preferences (location, filters, ranges)  
2. Call Zillow API for listings  
3. Split results and parse each property  
4. Run full investment math in a JS node  
5. Aggregate metrics into portfolio insights  
6. Generate written summary via LLM  
7. Append all rows to Google Sheets  
8. Send email report with key highlights

---

## 📂 Suggested Repo Structure
```text
/workflows/real_estate_agent.json  
/README.md
```

📝 Setup

1.Add RapidAPI key (Zillow)

2.Add OpenAI/OpenRouter API key

3.Connect Google Sheets OAuth credentials

4.Connect Gmail OAuth credentials

5.Import the workflow JSON into n8n

6.Update your search preferences in the “Set” node

---

## ▶️ Usage

1. Open your n8n dashboard  
2. Import `real_estate_agent.json`  
3. Add your credentials (RapidAPI, OpenAI, Sheets, Gmail)  
4. Update search filters in the "Set" node  
5. Run once manually to verify  
6. (Optional) Add a Schedule Trigger to run daily

---

## 📊 Output Example

The workflow produces:

- Full property investment metrics  
- ROI, CapRate, monthly & annual cash-flow  
- Portfolio-wide insights  
- AI-written analysis  
- Logged Google Sheets entries  
- Automated Gmail report

---

## ❓ Why I Built This
To automate property analysis so users don’t have to manually compare ROI, Cap Rate, and cash-flow across multiple listings.




