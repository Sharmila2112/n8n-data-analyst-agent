# n8n Google Sheets AI Agent

**A chat-based AI agent that reads and updates a task tracker in Google Sheets. Ask what's overdue, what to focus on, or tell it to add or update a task.**

![n8n](https://img.shields.io/badge/n8n-AI%20Agent-EA4B71?logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--5--mini-412991?logo=openai&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-tools-34A853?logo=googlesheets&logoColor=white)

## How it works

```mermaid
flowchart LR
    U[Chat message] --> A[AI Agent<br/>GPT-5-mini]
    A <--> M[Window memory]
    A <-->|tool| R[Get rows<br/>Google Sheets]
    A <-->|tool| W[Append or update row<br/>Google Sheets]
    A --> U2[Answer in chat]
```

- **Trigger:** n8n chat.
- **Agent:** OpenAI chat model with short-term memory. Today's date goes into the prompt so it can reason about deadlines.
- **Tools:** the agent decides when to call two Google Sheets tools.
  - *Get row(s)* to read the tracker.
  - *Append or update row* to add a task or change its status, due date or notes. Rows are matched on the `Task` column, and the field values are filled in by the model (`$fromAI`).

The system prompt tells the agent to give short, precise answers, **highlight overdue and upcoming tasks**, and suggest next actions.

## Example prompts

- "What's overdue right now?"
- "Which tasks are due this week?"
- "Mark *Prepare slides* as Done."
- "Add a task *Book venue*, due 2026-12-20, status To Do."

## Setup

1. In n8n, go to **Workflows → Import from File** and choose `workflows/data-analyst-agent.json`.
2. Create a Google Sheet with a `Tasks` tab and the columns **Task | Status | Due date | Notes**.
3. Add your own OpenAI and Google Sheets credentials.
4. In both Google Sheets nodes, select your spreadsheet and the `Tasks` tab. The export contains a placeholder (`YOUR_SHEET_ID`).
5. Open the chat and ask a question.

## Ideas for extension

- Daily scheduled summary of overdue tasks by email
- A delete or archive tool
- Validating status values against a fixed list

## Author

**Sharmila Abdulrazak**, AI/ML Engineer
[Portfolio](https://portfolio-blush-one-fekkbazkqg.vercel.app/) · [GitHub](https://github.com/Sharmila2112)
