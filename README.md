# 🚂 Product Teardown: IRCTC Mobile App
**GrayQuest Product Management Assignment**

**Author:** Amartya Paul  
**Contact:** amartya11221@gmail.com  

## 📌 Project Overview
This project presents a comprehensive product teardown of the **IRCTC mobile app**, focusing strictly on the core user journey of train ticket booking (Search to Checkout). 

The analysis identifies critical user friction points compared to modern fintech/consumer standards and proposes data-driven, AI-integrated solutions to enhance user experience, engagement, and booking completion rates.

## ⚠️ The Core Problem: The "Waitlist Dead-End"
While IRCTC successfully manages immense backend scale and offers diverse payment optionality, the booking funnel suffers a massive drop-off when users encounter a **Waitlisted (WL)** status on direct trains. The app abandons the user at this high-stress moment, providing no assistance in finding viable multi-leg break journeys, forcing them to manually map complex routes or abandon the app entirely.

## 💡 Proposed Solutions
To shift the app from a passive inventory display to an active travel problem-solver, I proposed three key features:
1. **Smart Alternative Routing (AI Agentic Workflow):** Automatically suggests viable multi-leg break journeys when direct routes are full.
2. **Express 1-Click Checkout:** Eliminates repetitive passenger and payment data entry to prevent session timeouts during high-pressure Tatkal hours.
3. **Predictive Waitlist Indicators:** Shows the statistical odds of a ticket confirming to reduce user anxiety and post-booking cancellations.

## 🧠 Technical Highlight: AI Agentic Routing
To solve the waitlist problem autonomously, the teardown outlines an intelligent AI travel agent utilizing:
* **NLP Intent Parsing** to identify logical intermediate transit hubs based on user search failures.
* **Graph Database Traversal (e.g., Neo4j)** to calculate the most time-efficient paths connecting disconnected legs.
* **Concurrent API Validation** via a high-performance backend (e.g., FastAPI) to guarantee real-time seat availability across multiple trains simultaneously.

## 📂 Contents of this Submission
* **`Assignment_Product_2026_AmartyaPaul.pdf`**: The main 2-3 page teardown document containing the full analysis, metrics, and GTM strategy.
* **`User_Journey_Map.png`**: Visual flowchart of the current booking experience vs. the proposed AI routing flow.
* **`GTM_Roadmap.png`**: A phased 12-week Go-To-Market strategy detailing cross-functional ownership and architectural dependencies.

## 🤖 Generative AI Usage Disclosure
* **Tool & Usage:** Gemini was utilized primarily for document structuring and formatting. As an avid Railfan, I am intimately familiar with the real-world friction points users face on IRCTC and the practical reforms required. The core product ideas, identified bottlenecks, and proposed solutions are entirely my own; I used Gemini simply to frame my thoughts into a structured product management format and sequence the technical workflows logically.
* **Prompts Used:** *"Help me structure my product ideas for improving the IRCTC waitlist experience into a professional PM teardown format,"* and *"Provide a logical sequence for presenting an AI agentic workflow."*
