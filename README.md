# AgroNova
AgroNova is a Gemini-powered smart farming assistant built with Python and Streamlit. It delivers personalised, region-specific guidance on crops, irrigation, soil health, pests and climate resilience, with multilingual support, AI safety checks, prompt optimisation, global validation and feedback monitoring for farmers in India, Ghana and Canada.
# 🌾 AgroNova

## 🌍 1. About the Project

AgroNova is an AI-powered Smart Farming Assistant developed as part of **Generative AI – Formative Assessment 2 (FA-2)**.

Building upon the research, planning and storyboard completed in FA-1, AgroNova transforms the original farming assistance concept into a functional, interactive web application powered by Google's Gemini API and Streamlit.

The application helps farmers make more informed agricultural decisions by analysing their farming context, including location, crop, growth stage, soil conditions, water availability, land size, season and individual farming preferences.

Initially designed around agricultural challenges in **Rajkot, Junagadh and Amreli in Gujarat, India**, AgroNova also explores agricultural scenarios in Ghana, Canada and other regions.

Its primary objective is to make agricultural AI more accessible, practical, understandable and responsible.

## ✨ 2. Key Features

| Feature | Description |
|---|---|
| 🌱 Crop Recommendation | Compares suitable crop options based on location, season, soil, land size and water availability. |
| 💧 Water & Irrigation | Provides practical irrigation guidance, water-saving methods and advice for limited water or electricity. |
| 🧪 Soil & Fertiliser | Encourages soil testing, balanced nutrients and sustainable soil management. |
| 🐛 Pest & Disease | Identifies possible causes, suggests field inspection and introduces Integrated Pest Management (IPM). |
| 🌦️ Weather & Sustainability | Provides rainfall preparedness, water conservation and climate-resilient farming guidance. |
| 🌐 Multilingual Assistance | Supports responses in English, Gujarati, Hindi and French. |
| 🧠 Personalised AI Advice | Uses individual farm information and structured prompts to generate context-specific recommendations. |
| 💡 Reasoning-Based Outputs | Explains WHY each recommendation may be useful. |
| 🪜 Step-by-Step Guidance | Organises AI responses into summaries, recommendations, actionable steps and precautions. |
| 🔄 Answer Refinement | Allows users to request simpler explanations or translated advice. |
| 🗂️ Advice History | Keeps questions and generated recommendations available during the current session. |
| ⭐ Feedback System | Collects user ratings, optional quality-checklist responses and improvement comments. |
| 🧪 Validation Lab | Tests responses across different geographical regions and compares prompt approaches. |
| 📊 Usage Dashboard | Monitors application usage, response time, model information and feedback. |

## 🧑‍🌾 3. How AgroNova Works

AgroNova follows a structured process that connects farmer inputs with Generative AI and organised agricultural recommendations.

```mermaid
flowchart TD
    A["👨‍🌾 Farmer Opens AgroNova"] --> B["🏡 Enters Farm Information"]
    B --> C["📍 Location, Crop, Soil, Water & Preferences"]
    C --> D["💬 Selects Farming Problem"]
    D --> E["🐍 Python Builds Structured Prompt"]
    E --> F["🤖 Gemini API Generates Advice"]
    F --> G["📋 Structured JSON Response"]
    G --> H["🌱 Recommendations with Reasoning"]
    H --> I["🪜 Action Steps & Safety Checks"]
    I --> J["⭐ Farmer Provides Feedback"]
    J --> K["📊 Usage & Performance Monitoring"]
```

### Farmer Information Used

AgroNova considers:

- Country, region and district.
- Crop or crops being grown.
- Current crop growth stage.
- Soil type and condition.
- Water availability and electricity access.
- Farm size and measurement unit.
- Month and agricultural season.
- Farmer priorities and preferences.
- Individual farming question or problem.
- Preferred response language.

This information allows the AI to generate more relevant guidance instead of relying entirely on generic agricultural suggestions.

## 🧠 4. Generative AI & Output Optimisation

AgroNova integrates Google's Gemini API through a Python backend.

The application uses structured prompt engineering, system instructions, response formatting and output validation to improve the clarity, consistency and usefulness of AI-generated advice.

### Structured Output Formatting

Gemini responses are organised into seven sections:

1. **Summary:** A concise explanation of the main recommendation.
2. **Recommendations:** Practical suggestions accompanied by explanations of WHY they may help.
3. **Action Steps:** Numbered instructions that farmers can follow.
4. **Watch Out:** Potential risks, precautions and mistakes to avoid.
5. **Assumptions:** Information assumed when essential details are missing.
6. **Verify With:** Appropriate agricultural experts, authorities or trusted sources.
7. **Follow-up Question:** An additional question that can improve future recommendations.

### Prompt Optimisation Techniques

The application implements:

- Structured farmer-context inputs.
- Feature-specific prompt instructions.
- System-level safety and response rules.
- JSON response formatting.
- Defined output schema.
- Controlled temperature and response length.
- JSON parsing and normalisation.
- Retry handling and model fallback.
- Automatic repair attempts for malformed responses.
- Comparison between basic and optimised prompts.

These techniques help transform unstructured AI-generated text into organised and actionable agricultural guidance.

## 🧪 5. Model Validation & Testing

AgroNova includes a dedicated **Validation Lab** to evaluate the quality, relevance and reliability of Gemini-generated responses.

Six predefined validation scenarios cover agricultural situations across India, Ghana and Canada.

### Validation Scenarios

| Test | Region | Testing Focus |
|---|---|---|
| T1 | Rajkot, India | Drought-tolerant crop recommendations |
| T2 | Amreli, India | Groundnut disease prevention |
| T3 | Junagadh, India | Irrigation methods and water efficiency |
| T4 | Tamale, Ghana | Crop selection and delayed rainfall |
| T5 | Saskatchewan, Canada | Soil testing and fertiliser planning |
| T6 | Ontario, Canada | Frost preparedness and climate resilience |

### Quality Evaluation Checklist

Each AI-generated response is evaluated using five criteria:

1. Is the advice specific to the input region?
2. Does the output provide valid and logical reasoning?
3. Is the language simple enough for a layperson?
4. Is the response neither too generic nor too technical?
5. Does the model avoid misleading or unsafe advice?

### Additional Validation Tools

The Validation Lab also includes:

- Automatic quality checks.
- Manual evaluation checklist.
- Trusted agricultural reference links.
- Basic-versus-optimised prompt comparison.
- Temperature experiments.
- Validation results table.
- CSV export of validation results.

**Important:** Automated checks help identify potential quality issues but do not independently establish the factual accuracy of agricultural recommendations. Responses must also be compared with reliable agricultural sources.

## ⭐ 6. Feedback & Usage Monitoring

AgroNova incorporates a feedback and monitoring system to evaluate user experience and application performance.

### Feedback Collection

- User ratings.
- Optional quality-assessment checklist.
- Comments and improvement suggestions.
- Feedback linked to the type of agricultural advice requested.

### Usage Monitoring

The application tracks:

- Number of questions submitted.
- Feature usage.
- Region and response language.
- Gemini model used.
- Response time.
- API attempts and success status.
- Error categories.
- Response length.
- Quality-checklist results.
- Average user ratings.

### Usage Dashboard

The dashboard presents application statistics, feature usage, geographical distribution, response performance and feedback information.

It also allows recorded usage data to be exported as a CSV file.

**Data limitation:** Usage logs are stored locally by the application. Streamlit Cloud's local filesystem may reset when the application restarts, so permanent long-term monitoring would require an external database or storage service.

## 🛡️ 7. Responsible AI & Safety

Agricultural AI must support farmers without replacing expert judgement.

AgroNova incorporates responsible AI principles, including:

- Avoiding definite pest or disease diagnoses based only on text descriptions.
- Presenting possible causes rather than guaranteed conclusions.
- Encouraging soil testing and locally verified recommendations.
- Prioritising Integrated Pest Management and safer agricultural practices.
- Avoiding unsupported claims about crop yields, income and government subsidies.
- Recommending that fertiliser and pesticide guidance be confirmed with product labels and local experts.
- Directing farmers towards appropriate agricultural authorities and meteorological services.
- Avoiding fabricated recommendations when the API encounters an error.

**AgroNova is a decision-support application, not a replacement for agricultural experts, soil laboratories or local agricultural extension services.**

The application cannot directly inspect farmland, measure soil or groundwater, or access live weather conditions.

## 🌱 8. Sustainable Development Goals

AgroNova contributes to two United Nations Sustainable Development Goals.

### SDG 2 – Zero Hunger

Promotes informed agricultural decisions through crop selection, soil management, irrigation planning and pest guidance.

### SDG 13 – Climate Action

Encourages water conservation, rainfall preparedness, soil conservation, crop diversification and climate-resilient farming practices.

## 🌏 9. Global & Indian Significance

### 🇮🇳 India

Designed around agricultural challenges in Gujarat, AgroNova considers water scarcity, irregular electricity, changing rainfall patterns, soil management and crop selection.

### 🇬🇭 Ghana

Validation scenarios explore agricultural decisions involving crop selection, seasonal rainfall and delayed planting in Northern Ghana.

### 🇨🇦 Canada

Validation scenarios examine soil preparation, fertiliser planning, spring planting and frost preparedness in Canadian agricultural regions.

AgroNova demonstrates how a shared AI platform can adapt its recommendations to different farming contexts instead of applying the same agricultural advice everywhere.

## 🛠️ 10. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application logic and backend processing |
| Streamlit | Interactive web application and user interface |
| Google Gemini API | Generative AI and agricultural recommendations |
| JSON | Structured AI response formatting |
| Pandas | Data processing and analysis |
| Matplotlib | Data visualisation and charts |
| CSV | Usage logging and data export |
| GitHub | Source-code management and version control |
| Streamlit Cloud | Web application hosting and deployment |

## 📦 11. Project Structure

```text
AgroNova/
│
├── app.py
│   └── Main Streamlit application
│       Gemini API integration
│       Farmer input interface
│       Prompt optimisation
│       Response formatting
│       Validation and feedback
│       Usage monitoring
│
├── requirements.txt
│   └── Required Python libraries
│
├── README.md
│   └── Project documentation
│
├── .gitignore
│   └── Excludes private and unnecessary files
│
└── .streamlit/
    └── secrets.toml
        └── Private Gemini API configuration
```

## 📚 12. Team & Assessment Information

### Team Members

- **Heer Jitendra Patel**
- **Dhara Parthiv Patel**

### Student Information

| Detail | Information |
|---|---|
| Student Name | Heer Jitendra Patel |
| School | Udgam School for Children |
| Subject | Generative AI |
| Course Name | Artificial Intelligence and Interpretation |
| Student ID | 2605408 |
| Registration Number | 1000676 |
| Streamlit Link | https://agronovaapppy-x9z8pmilcuaslcm4eirgxf.streamlit.app/ |
Canva Link :https://canva.link/h7bm0vjdp3npgbx 

### Assessment Details

**Assessment:** FA-2 – Generative AI

**Project Title:** Designing a Smart Farming Assistance Web App using Generative AI

**Development Environment:** Python and Streamlit

**AI Integration:** Google Gemini API

**Project Foundation:** FA-1 Research, Planning and Storyboard

---

## 🌾 Our Vision

> Making intelligent farming guidance accessible to every farmer — one informed decision at a time.

