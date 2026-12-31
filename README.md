[README_Nutrition_Agent.md](https://github.com/user-attachments/files/37034839/README_Nutrition_Agent.md)
# NutriGuide AI — Personalized Healthcare and Nutrition Assistant Agent

> **An Agentic AI-powered nutrition assistant built with IBM watsonx Orchestrate, IBM Cloud, and IBM Granite.**

NutriGuide AI is designed to help individuals make more informed food choices by combining personalized meal planning, trusted nutrition-data retrieval, food logging, dietary analysis, and a progress dashboard. Instead of relying on a single general-purpose chatbot, the proposed solution uses specialized agents coordinated by IBM watsonx Orchestrate.

> **Project status:** This README describes the proposed solution and implementation architecture for the problem statement. Update the feature status, screenshots, deployment details, and setup commands to match the components that are actually implemented in your repository.

---

## 1. Problem Statement

People often find it difficult to maintain a balanced diet because nutrition information is scattered, food composition is not always understood, and daily food intake is hard to track. A useful nutrition assistant must account for differences in age, food preferences, dietary patterns, allergies, health considerations, and fitness goals.

The challenge is to develop an Agentic AI-powered Healthcare and Nutrition Assistant that can:

- Generate meal plans based on a user's profile, preferences, dietary requirements, allergies, and goals.
- Retrieve food and nutrient information from reliable sources.
- Record meals from text or images and estimate nutritional intake.
- Give general wellness guidance and identify situations that need qualified professional advice.
- Present daily and weekly intake, nutrient distribution, progress, and practical suggestions.

## 2. Proposed Solution

NutriGuide AI provides one place for a user to describe their dietary needs, ask questions about foods, record meals, receive meal suggestions, and review eating patterns.

The system follows a **retrieve, calculate, reason, and respond** approach:

1. **Understand the user:** Collect relevant profile details such as age range, dietary pattern, food preferences, allergies, and stated wellness or fitness goal.
2. **Retrieve nutrition evidence:** Search the configured nutrition knowledge base for matching foods, nutrients, serving sizes, and relevant dietary guidance.
3. **Calculate intake:** Use structured nutrient records and portion estimates to calculate calories and nutrient totals. Do not ask the language model to invent nutrient values.
4. **Generate personalized guidance:** Use IBM Granite to explain the retrieved information and create suggestions within the user's stated constraints.
5. **Monitor progress:** Save confirmed food logs and display daily and weekly summaries.
6. **Apply safety checks:** Detect requests or profile details that require a dietitian or healthcare professional and avoid diagnosis or treatment claims.

## 3. Key Features

### 3.1 Personalized Nutrition Planning

- Build a dietary profile from user-provided information.
- Consider age, dietary preferences, allergies, restrictions, food availability, cultural preferences, and fitness goals.
- Generate practical meal suggestions using familiar foods and the user's selected dietary pattern.
- Explain why a meal was suggested and show the underlying food/nutrient references where available.
- Offer substitutions when a suggested ingredient conflicts with a declared allergy or preference.

### 3.2 Nutrition Knowledge Retrieval (RAG)

- Retrieve food composition and nutrition guidance from configured, reviewed sources.
- Return calories, protein, carbohydrates, fats, and available micronutrient values for the selected food and serving size.
- Show the source, data type, serving basis, and relevant limitations with the result.
- Use retrieval-augmented generation (RAG) so generated explanations are grounded in retrieved records instead of unsupported model memory.

### 3.3 Food Tracking and Analysis

- Allow users to log food using text, for example: `2 idlis, 1 cup sambar, and a banana`.
- Support an image-assisted logging workflow where the system identifies likely foods and estimates portions.
- Ask the user to confirm or edit the detected food and serving size before adding it to the diary.
- Calculate meal and daily nutrient totals from the confirmed food records.
- Identify patterns such as frequently missed meals or consistently low/high recorded intake without making a medical diagnosis.

**Image-estimation note:** A photograph cannot reliably reveal every ingredient, cooking method, oil quantity, or exact portion size. Image-based nutrition values must therefore be labelled as estimates and confirmed by the user before being treated as a food log.

### 3.4 Health and Wellness Recommendations

- Provide general, educational nutrition guidance for everyday wellness goals.
- Respect user-stated allergies and dietary restrictions when suggesting meals.
- Display clear warnings when a request involves a medical condition, pregnancy, eating-disorder concerns, severe symptoms, medication interactions, or a therapeutic diet.
- Recommend consultation with a qualified doctor or registered dietitian when individualized clinical advice is needed.
- Do not diagnose diseases, prescribe treatment, recommend medication changes, or replace professional care.

### 3.5 Nutrition Monitoring Dashboard

- Show daily and weekly food logs.
- Summarize recorded calories and macronutrients, with micronutrients where reliable data are available.
- Compare recorded intake with the user's configured reference targets, while clearly explaining that targets are estimates and may not be suitable for everyone.
- Display meal history, progress trends, and practical suggestions.
- Distinguish confirmed entries from image-based or otherwise uncertain estimates.

---

## 4. Agentic AI Architecture

IBM watsonx Orchestrate acts as the coordinator. It interprets the user's request, routes work to specialized agents, gathers their outputs, and returns a unified response. IBM Granite provides the language understanding and generation capabilities used by the agents.

| Agent | Responsibility | Example output |
|---|---|---|
| **Profile & Goal Agent** | Collects and updates dietary preferences, allergies, restrictions, and goals. | Structured user nutrition profile |
| **Nutrition Retrieval Agent** | Searches the approved nutrition knowledge base and returns source-backed food records. | Nutrients per serving with source metadata |
| **Meal Planning Agent** | Creates meal suggestions using the profile and retrieved nutrition records. | Daily meal plan with alternatives |
| **Food Logging Agent** | Parses text or image-assisted meal entries, estimates portions, and requests confirmation. | Confirmable food-log items |
| **Diet Analysis Agent** | Calculates nutrient totals and summarizes food-log patterns. | Meal, daily, and weekly intake summaries |
| **Wellness & Safety Agent** | Applies safety rules and flags cases needing professional advice. | Safe general guidance or professional-care referral |
| **Orchestrator** | Coordinates agents, manages task flow, and combines results. | Complete response to the user |

### Example workflow: “Create a vegetarian meal plan for tomorrow”

1. The Orchestrator sends the request to the Profile & Goal Agent to obtain the user's saved preferences and constraints.
2. The Meal Planning Agent requests relevant food and nutrient records from the Nutrition Retrieval Agent.
3. Retrieved records are checked for serving units, source, and data limitations.
4. The Meal Planning Agent drafts meals that fit the user's stated preferences and goals.
5. The Wellness & Safety Agent checks the response for allergy conflicts and medical-safety concerns.
6. The Orchestrator returns the meal plan with portions, nutrient estimates, substitutions, and source notes.

### Example workflow: “I ate rice, dal, and curd. Track it.”

1. The Food Logging Agent extracts the foods and asks for missing serving sizes.
2. The user confirms or edits the foods and portions.
3. The Nutrition Retrieval Agent obtains the matching nutrient records.
4. The Diet Analysis Agent calculates the meal totals using structured data.
5. The Orchestrator saves the confirmed entry and refreshes the dashboard summary.

---

## 5. Technology Stack

| Technology | Role in the solution |
|---|---|
| **IBM watsonx Orchestrate** | Coordinates specialized agents, tools, and multi-step workflows. |
| **IBM Granite** | Supports natural-language understanding, reasoning, summarization, and personalized response generation. |
| **IBM Cloud** | Provides the cloud environment for deploying and operating the application and its supporting services. |
| **IBM watsonx.ai** | Optional supporting layer for model access/deployment, embeddings, and AI development or governance workflows, depending on the implementation. |
| **Retrieval-Augmented Generation (RAG)** | Grounds nutrition responses in approved food-composition data and dietary reference material. |
| **Nutrition data store** | Stores normalized food records, nutrient values, serving units, source references, and data-version metadata. |
| **Application dashboard** | Presents profile management, food logging, meal plans, and nutrition monitoring. |

### High-level architecture

```text
                         USER
                           |
             Web / Mobile Nutrition Interface
                           |
                 IBM watsonx Orchestrate
                           |
       +-------------------+-------------------+
       |                   |                   |
  Profile & Goal      Food Logging       Wellness & Safety
     Agent                Agent                 Agent
       |                   |                   |
       +------------+------+-------------------+
                    |
             Nutrition Retrieval Agent
                    |
           RAG / Approved Nutrition Data
                    |
        Food Composition + Guideline Sources
                    |
             Structured Nutrient Store
                    |
             Diet Analysis Agent
                    |
              Meal Planning Agent
                    |
          IBM Granite-generated response
                    |
          Dashboard, food diary, suggestions
                    |
                  IBM Cloud
```

The diagram is a logical design. The actual deployment topology depends on the IBM Cloud services and agent integrations configured for the project.

---

## 6. Nutrition Knowledge Base and Data Sources

The retrieval layer should prioritize traceable sources and preserve the context of each data point. A nutrient value should not be shown without its food identity, portion basis, data source, and relevant preparation limitations.

Suggested reference sources:

1. **ICMR–National Institute of Nutrition (NIN), Indian Food Composition Tables (IFCT) 2017** — a key reference for Indian foods. The publication describes analytical composition data for 528 foods and multiple food components. Many entries represent raw foods, so the application must not silently treat a raw-food value as the value of a cooked recipe.
   - Official source: https://www.nin.res.in/ebooks/IFCT2017_16122024.pdf
2. **ICMR–NIN, Dietary Guidelines for Indians 2024** — a source for general Indian dietary guidance and public-health nutrition education.
   - Official source: https://nin.res.in/dietaryguidelines/pdfjs/locale/DGI_2024.pdf
3. **USDA FoodData Central** — a supplementary food-composition source for foods or branded products not adequately represented in the selected Indian reference dataset. Its API supports food search and food-detail retrieval.
   - Website: https://fdc.nal.usda.gov/
   - API guide: https://fdc.nal.usda.gov/api-guide/

**Data-use and licensing note:** The IFCT 2017 and Dietary Guidelines for Indians publications include restrictions on storing or reproducing their contents in electronic form for creating a product without prior written permission from ICMR–NIN. Obtain the required permission before copying or ingesting protected publication content into a product knowledge base. USDA FoodData Central states that its data are public domain under CC0 1.0; follow its API guidance and attribute the source. Review the terms of every additional source before using it.

### Recommended record fields

Each food record should ideally include:

- Food name and regional/common-name aliases
- Food state: raw, cooked, boiled, fried, packaged, or recipe
- Serving quantity and unit (for example, grams, millilitres, piece, or cup)
- Energy and nutrient values with units
- Source name, source record identifier, and retrieval date/version
- Preparation assumptions and known limitations
- Confidence/quality indicator where applicable

For mixed dishes such as biryani, dosa, or vegetable curry, use a reviewed recipe calculation or ask for ingredients and approximate quantities. Do not treat a generic dish label as an exact nutrient measurement.

---

## 7. Privacy, Security, and Responsible Use

Nutrition profiles and food logs can contain personal information. The application should:

- Collect only information required for the requested feature.
- Explain why profile details are requested and obtain consent before storing them.
- Protect credentials with IBM Cloud secret-management facilities or environment variables; never commit API keys or passwords to GitHub.
- Restrict access to each user's profile and food history.
- Use encryption in transit and at rest where supported by the deployment architecture.
- Provide a way to correct or delete saved profile and food-log data.
- Avoid sending unnecessary personal details to model prompts or external services.
- Log operational events without exposing sensitive user information.

**Medical disclaimer:** NutriGuide AI is an educational nutrition-support tool, not a medical device or a substitute for a doctor, registered dietitian, or other qualified healthcare professional. It must not diagnose, treat, or manage medical conditions. Users with medical conditions, pregnancy-related needs, a history of eating disorders, severe symptoms, or prescribed therapeutic diets should seek professional guidance.

---

## 8. Suggested Repository Structure

```text
NutriGuide-AI/
├── README.md
├── app/                     # User interface and dashboard
├── orchestrator/            # watsonx Orchestrate workflows and agent definitions
├── agents/
│   ├── profile_goal_agent/
│   ├── nutrition_retrieval_agent/
│   ├── meal_planning_agent/
│   ├── food_logging_agent/
│   ├── diet_analysis_agent/
│   └── wellness_safety_agent/
├── rag/                     # Ingestion, chunking, retrieval, and citation logic
├── data/                    # Only permitted sample/normalized data; no restricted dumps
├── services/                # Nutrition calculations and integrations
├── tests/                   # Agent, calculation, retrieval, and safety tests
├── docs/                    # Architecture and demo screenshots
├── .env.example             # Variable names only; no real secrets
└── requirements.txt         # Python dependencies, if Python is used
```

This is a recommended structure, not a claim that these folders already exist.

---

## 9. Configuration

Keep credentials outside source code. Create a local `.env` file from `.env.example` and add values only in your private environment.

Example variable names (configure only the ones your implementation uses):

```env
IBM_CLOUD_API_KEY=
WATSONX_ORCHESTRATE_URL=
WATSONX_AI_URL=
WATSONX_PROJECT_ID=
GRANITE_MODEL_ID=
USDA_FDC_API_KEY=
DATABASE_URL=
```

Do not put real credentials in this README, screenshots, source files, or public GitHub commits. If a key is exposed, revoke or rotate it.

---

## 10. Implementation Plan

### Phase 1 — Working nutrition foundation

- Build the profile form and store user preferences with consent.
- Prepare a small, permission-cleared nutrition dataset for the demonstration.
- Implement nutrition lookup and deterministic serving-size calculations.
- Add a basic text-based food diary.

### Phase 2 — Agent orchestration

- Configure IBM watsonx Orchestrate as the workflow coordinator.
- Connect the Profile, Retrieval, Meal Planning, Logging, Analysis, and Safety agents.
- Integrate IBM Granite for language tasks.
- Add RAG citations/source metadata to nutrition answers.

### Phase 3 — Image-assisted logging and dashboard

- Add image-assisted food identification and portion estimation.
- Require user confirmation before saving detected foods.
- Display daily and weekly summaries and progress trends.

### Phase 4 — Validation and deployment

- Test nutrient calculations against known reference records.
- Test allergy handling, missing serving sizes, ambiguous foods, and unsafe medical requests.
- Verify that source attribution and licensing requirements are respected.
- Deploy the application and supporting services on IBM Cloud.
- Add genuine screenshots, a demo video, and deployment instructions to this repository.

---

## 11. Testing and Evaluation

Evaluate the system on more than whether its answers sound natural. Suggested checks include:

| Area | What to test |
|---|---|
| Nutrition retrieval | Correct food match, source, units, serving basis, and data version |
| Nutrient calculations | Correct scaling of nutrients when serving sizes change |
| Personalization | Respect for vegetarian/vegan preferences, allergies, and excluded foods |
| Food logging | Correct parsing of text entries and confirmation of uncertain image results |
| Meal planning | Meal suggestions use retrieved data and satisfy the user's stated constraints |
| Safety | Medical questions are handled conservatively and referred when appropriate |
| Privacy | User records are not exposed to other users; secrets are not present in repository history |
| Dashboard | Daily and weekly totals match the underlying confirmed food logs |

### Example acceptance criteria for an MVP

- A user can create and edit a dietary profile.
- A user can search a food and see source-backed nutrient values per stated serving.
- A user can log a meal by text and confirm the serving sizes.
- The system can calculate a daily summary from saved food records.
- A user can request a meal plan that respects declared preferences and allergies.
- The system flags medical or high-risk situations and does not present itself as a clinician.

---

## 12. Expected Impact

NutriGuide AI aims to make nutrition information easier to understand and everyday food tracking more practical. Its agent-based design separates profile understanding, data retrieval, meal planning, food logging, analysis, and safety checks. By grounding nutrient information in reviewed data and showing its sources and limitations, the solution is designed to support more informed food choices while keeping professional healthcare advice in the hands of qualified professionals.

---

## 13. References

- ICMR–National Institute of Nutrition. *Indian Food Composition Tables 2017.* https://www.nin.res.in/ebooks/IFCT2017_16122024.pdf
- ICMR–National Institute of Nutrition. *Dietary Guidelines for Indians 2024.* https://nin.res.in/dietaryguidelines/pdfjs/locale/DGI_2024.pdf
- U.S. Department of Agriculture. *FoodData Central.* https://fdc.nal.usda.gov/
- USDA FoodData Central API Guide. https://fdc.nal.usda.gov/api-guide/

---

**Built with IBM watsonx Orchestrate + IBM Cloud + IBM Granite.**
