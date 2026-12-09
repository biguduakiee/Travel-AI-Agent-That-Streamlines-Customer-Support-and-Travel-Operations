# Travel-AI-Agent-That-Streamlines-Customer-Support-and-Travel-Operations

Ufan ("friend" in Ibibio) is a chat and voice AI Agent for a fictional travel agency, Ntanta-ofion.Co (shining light in Ibibio). She helps clients with flight requests, answers company questions, escalates to humans when needed, and keeps in touch before and after every trip.

# Ufan: AI Travel Agent for Ntanta-ofion.Co
The company, policies and data are fictional demo content.

## The problem
Travel is detail-heavy and time-sensitive, and small gaps cost real money:
- The same questions (baggage, payment, documents) are answered again and again by staff.
- Enquiries that arrive after hours wait until morning, and some are lost.
- Information given to clients is inconsistent from one team member to the next.
- Travellers forget documents or check-in steps because no one reminds them.
- Nobody follows up after the trip, so repeat bookings are left to chance.

## The solution
Ufan sits in front of the agency's day-to-day client communication:
- **24/7 chat and voice** in a warm, friendly brand voice
- **Guided booking requests:** asks the right questions, confirms the details, saves the request to Airtable
- **Knowledge base answers:** replies from a company knowledge base and shares the right link
- **Human escalation:** refunds, complaints, emergencies and anything outside the knowledge base go to the team, logged with a summary and an email alert
- **Pre-trip email:** a checklist of what to do and bring, sent the day before departure
- **Post-trip email:** a thank-you note sent the day after return

## Why it matters for travel businesses
- Faster responses without hiring for every time zone
- Staff focus on complex cases and relationships
- Consistent, accurate information for every client
- Fewer travellers arriving unprepared
- Systematic follow-up that supports repeat business
- A low-cost, no-code stack a small agency could run

## How it works
- **Entry points:** an n8n chat page and a voice agent (ElevenLabs) that calls an n8n webhook
- **Brain:** one n8n AI Agent (Gemini) with memory and tools: knowledge base search (Google Sheets), save booking and check booking (Airtable), and an assistant sub-agent that logs escalations and alerts the team
- **Daily schedule:** an n8n workflow finds trips departing tomorrow or returned yesterday, sends the matching email through Gmail, and marks it as sent in Airtable

## Safety and reliability
- Guardrails check input for jailbreak attempts, blocked keywords and card numbers
- Ufan never invents prices, availability or policies, and never confirms a booking, since bookings are requests that the team confirms
- Retries, a fallback model, friendly error replies and an error-alert email protect the client experience
- Authenticated webhook for the voice agent

## Tech stack
n8n, Google Gemini, Groq (fallback), Airtable, Google Sheets, Gmail, ElevenLabs

**Status:** Completed
