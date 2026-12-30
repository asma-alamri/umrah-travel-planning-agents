# Umrah Travel Planning Agents

A multi-agent system that plans an Umrah trip within a budget and lets the user approve or adjust the plan.
Built by Asma Al Amri for AI 483 (Agentic AI), University of Prince Mugrin.

## How it develops, step by step
1. A plain chatbot, comparing GPT-3.5-turbo and GPT-4o-mini
2. A reasoning step that finds constraints and missing details
3. A planning step based on that reasoning
4. Tool calling to convert the budget from USD to SAR
5. Three CrewAI agents that work in sequence
6. A human approval loop, with up to three rounds of changes
7. Structured JSON output

| Agent | Role |
|---|---|
| Financial Auditor | Checks the budget and converts currency |
| Resource Procurement Specialist | Estimates hotel and transport costs with tools |
| Travel Strategy Architect | Writes the final itinerary |

## Run
The notebook was written for Google Colab.
1. Add `OPENAI_API_KEY` and `OPENEXCHANGERATE_API_KEY` to Colab Secrets.
2. Upload your own `BudgetCalcHelper.xlsx` with two sheets:
   - `HotelCosts`: `City`, `Hotel-Type`, `Cost`
   - `TransportCosts`: `Origin City`, `Destination City`, `Transport Mode`, `Cost`

The cost file used in the course is not included.

## Limitations
- Itineraries are written by an LLM. Check prices, travel times and permits before relying on them.
- Step 7 demonstrates the output format and uses a fixed example cost.
