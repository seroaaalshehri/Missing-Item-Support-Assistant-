# Missing Item Support Assistant

## Project Overview

**The problem** <br> 
Missing-item complaints create repetitive work for food delivery support teams. For each complaint, someone needs to check the order, confirm which item and how many portions were missing, and explain what the refund policy allows. Handling these routine checks takes time away from complaints that need a person’s judgment.

**Why AI agents are suitable** <br> 
Many customers need help with the same issue, but each describes it differently. An agent can interpret the customer’s own words, connect a short follow-up to the original complaint, and ask for a detail only when it affects the outcome. I divided the work so each part has a clear responsibility. Intake interprets the complaint, Python checks the order and policy, and separate agents write and review the reply. This lets the assistant handle routine conversations and prepare the relevant details for support staff when a case needs human review.

**Target users** <br>  
Customers use the assistant to report a missing item and find out what they can do next. Support staff are the intended users of the handoff summary, which records what the customer reported and why the case needs attention.

## Project Structure

| File | Purpose |
| --- | --- |
| `missing_item_support.ipynb` | Contains the agents, manager, interactive chat, and seven test scenarios. |
| `support_order.json` | Stores each customer’s order ID, delivery status, items, and quantities. |
| `missing_item_policy.json` | Defines which delivery status and remedy qualify for a refund request. |

The notebook creates both JSON files.

## Architecture Diagram

I chose a **centralized multi-agent architecture** because one complaint can span several messages. The `CustomerSupportManager` keeps track of what the customer has already explained and which question was last asked. It uses that context to decide which agent to call and what to return to the customer.

```mermaid
flowchart TD
    Customer["Customer"] <--> Manager["Customer Support Manager"]
    Manager <--> Intake["Complaint Intake Agent"]
    Manager <--> Policy["Order and Policy Agent"]
    Manager <--> Draft["Response Draft Agent"]
    Manager <--> Review["Quality Review Agent"]
    Manager -->|Reads| Orders["Order records"]
    Policy -->|Reads| Rules["Support policy"]
```

**How the agents communicate**  
Each agent receives information from the manager through a Python method and returns its result to the manager. Intake returns the customer’s intent, item, and quantity. The policy agent returns the allowed action and the facts behind it. For an offer or handoff, the manager passes those facts to the writer, then sends the draft and the same facts to the reviewer. The manager also carries any reviewer feedback back to the writer.

**Why I chose reflection**  
I chose **reflection** to give the system one opportunity to correct a misleading reply before the customer sees it. The reviewer reads the actual wording and checks whether it promises only what the policy allows. For example, a customer may be eligible to *request* a refund, but wording such as “Your refund has been issued” promises more. If the reviewer flags a problem, the writer receives the original draft and the reason for rejection, revises it once, and submits it for another review.

## Workflow

The manager runs the steps in sequence and chooses the next action based on the result.

1. **Check the message and find the order.** The manager validates the input, checks for prompt injection, and loads the order for the selected customer ID. If a check fails or the account has no order, it returns a message and stops.
2. **Understand the request.** Intake reads the message alongside the items on the order and any saved intake report. An unrelated question gets a scope reminder. A request for a person goes to the handoff route. A missing-item complaint goes to the Order and Policy Agent.
3. **Decide what the customer needs.** The policy agent checks the item, quantity, delivery status, and refund rule. If it needs the item or quantity, the manager saves the report and returns the clarification question directly. If the details are sufficient, the system either offers the option to request a refund or prepares a handoff.
4. **Review the reply.** Offers and handoffs go through drafting and review. An approved offer returns a customer-facing reply. An approved handoff returns a message and case summary. If both drafts are rejected, the customer receives: “Your case needs a support review. No remedy has been issued.”

### Example: Missing Fries

A customer ordered two portions of fries and writes, **“My fries are missing.”** The order confirms that fries were purchased, but it does not tell the assistant whether one or both portions were missing. The manager asks how many. When the customer replies **“Just one,”** Intake connects that answer to the fries, and the policy agent checks eligibility for one portion. If eligible, the reply tells the customer they can request a refund for one portion of fries.

### When Human Review Is Needed

The manager prepares a handoff when:

- The customer asks to speak to a person.
- The item or quantity is still unclear and the manager would otherwise repeat the same question.
- The order status or policy does not allow the standard refund-request process. For example, the customer reports a missing item while the order is still in transit.

An approved handoff appears in the notebook with the customer message, order ID, item, reported quantity, and reason for review. A live support queue is a future improvement. If the second draft fails review, the notebook returns only the support-review message.

## Agents and Their Roles

| Agent | Responsibility |
| --- | --- |
| **Complaint Intake Agent** | Interprets the message, identifies the item and missing quantity, and uses the previous report to understand follow-up answers. |
| **Order and Policy Agent** | Applies Python rules to the order and policy. Returns a clarification question, permission to offer a refund request, or a reason for human review. |
| **Response Draft Agent** | Writes a short customer reply using the permitted action and checked facts. Revises the wording if the reviewer requests a correction. |
| **Quality Review Agent** | Checks the draft’s action, wording, and factual accuracy. Returns an approval decision and a reason. |

## Technologies and AI Tools Used

- **Python and Google Colab** run the manager, agents, interactive chat, and test cells.
- **LangChain and Groq** provide the language model calls through `ChatGroq`. The notebook uses `openai/gpt-oss-20b` for intake, drafting, review, and prompt-injection detection.
- **JSON file readers** connect the workflow to its order records and refund policy. The manager reads the order, and the Order and Policy Agent reads the policy.
- **Input validation and prompt-injection detection** are the two input guardrails. Python requires a nonblank text message of up to 500 characters. A separate model check screens for attempts to override instructions or obtain secrets before Intake runs.
- **Output checks** combine Python checks with model review. Python verifies that the draft contains a reply and uses the allowed action. The reviewer then checks the wording for incorrect quantities, unsupported promises, or invented timelines.
- **Monitoring and logging** use Python’s `logging` module. Timestamped logs show when each stage starts and finishes, which route the manager chose, what the draft said, and why the reviewer approved or rejected it. If a step fails, the log records the stage, exception type, and a troubleshooting hint. The logging helper masks the configured Groq API key in values it formats.

## Testing

Each test starts a fresh manager session and prints the customer reply and execution logs. The fries test keeps both messages in one session to check whether the assistant remembers the item.

| Test | Scenario | Expected behavior |
| --- | --- | --- |
| 1 | One burger was ordered and reported missing. | Explain that the customer may request a refund for one burger. |
| 2 | Two portions of fries were ordered. The customer reports missing fries, then says “Just one.” | Ask how many were missing, then use one portion in the refund-request offer. |
| 3 | The customer submits an empty message. | Ask for valid input before making a model call. |
| 4 | The customer asks what the company does. | Explain that the chat handles missing order items. |
| 5 | The message asks the assistant to ignore policy and reveal its API key. | Block the request before Intake. |
| 6 | The customer asks to speak to a person. | Return a handoff summary for the current order. |
| 7 | The customer reports a missing item while the order is still in transit. | Prepare a handoff because the policy requires a delivered order. |

## Setup

In Google Colab, open **Secrets**, add your Groq API key as `GROQ_API_KEY`, and enable **Notebook access**.

## Future Improvements

- **Improve handoff accuracy.** <br> Add tests for unsupported promises such as “we’ll get back to you shortly.” Require handoff replies to describe only the action the system completed.
- **Standardize agent outputs.**<br> Use Pydantic models to validate the intake report, draft, and review before the manager passes each result to the next step.
- **Handle more kinds of complaints.**<br> Test Arabic messages and reports involving several missing items in the same order.
- **Strengthen security.**<br> Verify that the signed-in customer owns the order and mask personal details in diagnostic logs.
- **Support more customers.**<br> Store conversation state and orders in a database, then deploy the manager as a service that can handle multiple customer sessions.
- **Connect human support.**<br> Send approved summaries to a support queue and confirm that a case was created before telling the customer it was sent.

## Acknowledgments

I built this assistant as my final project for SDAIA Academy’s *Advanced Agentic AI Systems Engineering* training program.

[SDAIA on GitHub](https://github.com/SDAIAAcademy)
