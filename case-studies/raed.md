# RAED: follow-up that keeps the context

[Back to portfolio](../README.md)

**Role:** System design and integrations  
**Scope:** Company research, qualification, outreach, email follow-up, and scheduling

The problem was not writing a single email. It was keeping research, outreach, replies, and the next action connected after work moved across tools. I designed RAED around that workflow and integrated Gmail and Google Calendar.

## How a lead moves through the system

| Step | Output that the next step uses |
| --- | --- |
| Research | A short company brief and an explanation of why the company might be a fit |
| Qualification | A decision on whether the evidence is strong enough to personalize outreach |
| Outreach | A message based on the qualifying evidence and the communication history |
| Follow-up | The last response and a proposed next action; scheduling enters the workflow when a call is relevant |

The boundary I care about is the jump from an inference to a commitment. The system can organize evidence and suggest a next step. Where the evidence is thin or a reply requires a commercial decision, that decision belongs with the operator.

## Illustrative example

A fictional logistics company advertises a manual quote-request process. Rather than assume its current tools are broken, RAED can use the public observation as context for a narrow question about how requests reach the team. If the company responds with a constraint the initial research did not capture, the reply becomes the basis for the next step.

The example uses synthetic information and is not a transcript. This case study does not publish customer records, actual messages, outreach metrics, or private source code.
