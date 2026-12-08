This workflow is an **AI Ad Creative & Copy Coordinator Agent** that automatically generates fresh ad copy, creative briefs, and asset plans every week with zero manual effort.

**Schedule:**

* Runs automatically every **Monday at 9:00 AM**, with the option to trigger manually anytime.

**How It Works (Step-by-Step):**

1. **Data Collection:** Pulls campaign data from the `Database` tab in Google Sheets—including campaign name, platform (Facebook/Meta), product, audience, offer, current headline and copy, asset name, run duration, CTR, and ROAS.
2. **Ad Fatigue Check & Spec Sizing (Code-Based):** Evaluates campaign run duration and ROAS using deterministic code (zero AI guesswork) to assign creative statuses and exact platform dimensions (e.g., Meta image `1080x1080`, video `1080x1350`):
* **Refresh_Now:** ROAS below 1.5 or running for more than 21 days (urgent new creative needed)
* **Scale_Creative:** ROAS of 4.0 or higher (create more variations of winning ads)
* **Refresh_Soon:** Running for more than 14 days
* **Keep_Testing:** All other active campaigns


3. **Batch Packaging:** Consolidates all campaign data into a single structured payload before sending it to the AI, ensuring cohesive, full-account processing in one pass rather than fragmented individual outputs.
4. **AI Content Generation (Gemini):** Analyzes the packaged data to produce 5 core creative deliverables:
* **Copy Variations:** 2 new headlines, primary text options, and CTAs per campaign.
* **Creative Briefs:** Clear direction on hooks, angles, formats, and visual concepts for each campaign.
* **Asset Plan:** Maps which asset belongs to which campaign, along with exact dimensions and status (New Needed / Approved).
* **Testing Plan:** Defines which variations to A/B test against each other and how success will be measured.
* **Performance Notes:** Reviews ROAS and CTR to summarize campaign health and recommend next steps.


5. **Structured Sheet Logging:** Organizes the outputs across 5 separate tabs in Google Sheets—**Copy_Variations** (10 rows), **Creative_Briefs**, **Asset_Plan**, **Testing_Plan**, and **Performance_Notes** (5 rows each).

**Client Benefits:**

* **Proactive Fatigue Prevention:** Flags aging ads before performance drops and immediately supplies replacement copy and creative direction.
* **Error-Free Specifications:** Uses deterministic logic to guarantee accurate creative dimensions and status tags.
* **End-to-End Creative Organization:** Keeps ad copy, visual briefs, asset tracking, and A/B testing structured in one live workspace so campaigns stay fresh every week.
