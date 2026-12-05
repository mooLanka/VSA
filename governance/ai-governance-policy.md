**AI Governance Policy - VSA**

- **Project:** VSA - desktop AI assistant (C++ / raylib / Ollama)
- **Repository:** github.com/mooLanka/VSA
- **AI component:** local language model `llama3.2:1b` served by Ollama at `http://localhost:11434/api/generate` (`model.cpp`, `askModel()`)
- **Policy owner:** AI Product Manager
- **Version:** 1.0
- **Effective date:** 05 December 2026
- **Next review:** 05 December 2027

1. Purpose and Scope
These safety rules apply to everyone who develops, uses, or runs the VSA application.

VSA reads what you enter. If the entered text matches a command from the permitted list (commands.txt), VSA runs the corresponding program. If not, the text is sent as a question to the language model that runs on your computer, and the response is displayed on the screen.

The main purpose of these rules is to ensure that VSA operates safely, confidentially, and honestly for you. This document explains how data is processed, when human intervention is required, how the system behaves, and how events are recorded.

This policy covers the C++ core of the application (main.cpp, commands.cpp, platform_win.cpp, model.cpp) as well as the governance layer (app/privacy.py, app/human_review.py, app/audit_logger.py) and the command whitelist commands.txt.

2. Data Protection
Local processing. The model runs on your computer, so your texts do not leave it and are not sent anywhere.

Personal data masking. Before a question reaches the model, VSA finds and replaces personal data — such as email addresses and phone numbers — with special labels ([EMAIL], [PHONE]). This way, the model never sees the actual data.

Secrets. Passwords, access keys, and tokens must never appear in requests, in the list of commands, or in logs.

Program execution. VSA can only run programs that are explicitly listed in the approved list (commands.txt). To add a new program, you need to obtain approval from the security team.

3. Human Oversight
No autonomous decisions. VSA does not make final decisions on important issues.

When human review is required. If a request concerns money, loans, salaries, hiring, firing, or other serious decisions, VSA will not respond to it. Such requests are marked as requiring human review (PENDING_REVIEW) and are passed on to a human.

User notification. You will receive a clear message stating that your request needs to be reviewed, rather than an automatic response.

Change control. Changes to the list of permitted commands and to these review rules must be approved by a compliance officer before being implemented.

4. Transparency
AI disclosure. We always inform you that the response comes from artificial intelligence, not from a human. AI responses are displayed separately from system messages.

User caution. VSA warns you not to share personal data, even if there is automatic protection.

Honest failure reporting. If the model cannot provide an answer, VSA honestly reports this rather than making something up.

5. Audit Logging
VSA maintains a simple log of important events with timestamps. The following events are recorded:

A request from the user has been received.

Personal data has been detected and masked.

The request has been flagged for human review.

A command has been found and the program has been launched.

The model has generated a response or failed to do so.

A governance control has been triggered.

Data minimisation. The logs contain only event types and masked data. There are no unprocessed personal data, passwords, or keys.

Retention and access. The logs are stored for ninety days, and only the security and operations teams have access to them.

6. Incident Reporting
What to report. Any suspicious issues — such as query injection attempts, accidental program launches, the discovery of personal data in the log, or harmful advice from the model — must be reported immediately to the security team.

How to report. Messages can be sent via the internal incident portal or as a security issue in the repository (GitHub issue tagged security).

Severity and response. Incidents are rated as low, medium, or high. High-severity incidents require disabling the affected function until it is fixed.

Post-incident review. After each incident, the security team analyzes what happened and updates this policy and the risk register (governance/risk-register.csv) if necessary.

7. Automated Verification
Governance controls are verified automatically. A GitHub Actions workflow (.github/workflows/governance-checks.yml) runs on every push and pull request and checks that:

governance/risk-register.csv exists.

governance/ai-governance-policy.md (this document) exists.

Unit tests for PII protection pass (tests/test_privacy.py).

Unit tests for human oversight pass (tests/test_human_review.py).

Unit tests for audit logging pass (tests/test_audit_logging.py).

The pipeline fails if a required file is missing or a governance test does not pass.

Related documents: governance/risk-register.csv, app/privacy.py, app/human_review.py, app/audit_logger.py, .github/workflows/governance-checks.yml.
