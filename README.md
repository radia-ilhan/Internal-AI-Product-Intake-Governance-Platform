AI Idea Intake: methodology and PRD

Problem

AI ideas often arrive as one line ("use AI for CVs"). Engineering cannot act on that. This prototype collects the facts, flags risk and drafts a short PRD for a human to decide on.
This is an assumption from reading a public job description. It is not validated with real users.

Scope

In: intake form, rules-based risk tier, value score, draft stories, human decision, local backlog, CSV.
Out: live AI model, login, real sign-offs, Jira API, shared database, content checking itself.

Rules (my assumptions, not a standard)

• High risk: changes production code, influences decisions about people, or public output with no human review.
• Medium: any of personal data, confidential data, public output, no human review.
• Low: none of these.
• Hours saved = tasks x (minutes now - minutes with AI) / 60, never below 0.
• Value: under 10 h = 1, under 40 h = 2, otherwise 3.
• Score = value / effort. Risk is a gate, not part of the score, so high value cannot cancel high risk.

Sample results

Idea	Hours/month	Value/effort	Score	Risk
CV screening	15	2/2	1	High
Content review	20	2/1	2	Medium
JavaScript agent	13.3	2/3	0.67	High
All inputs are invented for demonstration.

Limitations

• Risk flags are self-declared; a reviewer must verify them.
• Thresholds are untested; calibrate with real requests.
• User stories are a template, to be rewritten after discovery.
• Sign-off boxes only simulate approval. Anyone can tick them.
• Data stays in one browser. Ideas with the same title overwrite each other.

Build disclosure

Built with AI assistance (Claude). The app itself runs fixed rules, chosen so every result can be explained and repeated.

Next steps

Interview 3-5 potential users, test the rules on past requests, then consider an LLM that asks follow-up questions, with rules still deciding the tier.
