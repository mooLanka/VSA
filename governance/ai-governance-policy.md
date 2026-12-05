\# AI Governance Policy — VSA



\*\*Project:\*\* VSA — desktop AI assistant (C++ / raylib / Ollama)  

\*\*Repository:\*\* github.com/Siddastiy/VSA  

\*\*AI component:\*\* local LLM `llama3.2:1b` served by Ollama at `http://localhost:11434/api/generate` (`model.cpp`, function `askModel()`)  

\*\*Policy owner:\*\* AI Product Manager  

\*\*Last review:\*\* 05 December 2026  

\*\*Version:\*\* 1.0  



\---



\## 1. Purpose and Scope



VSA is a desktop assistant with a raylib-based graphical interface. It accepts

typed user input, attempts to match it against a whitelist of local commands

stored in `commands.txt` (function `runCommand()` in `commands.cpp`), and, if

no command matches, forwards the raw input as a prompt to a locally hosted

language model (`askModel()` in `model.cpp`). The model's answer is rendered

in the application window as yellow text.



This policy governs all AI-mediated interactions of VSA: prompt construction,

model invocation, command execution, data handling, logging, and human

oversight. It applies to developers, operators, and end users of the

application, and covers both the C++ core and the Python governance layer

(`app/privacy.py`, `app/human\_review.py`, `app/audit\_logger.py`).



\---



\## 2. Data Protection



\- \*\*Local inference only.\*\* User text is sent exclusively to the local Ollama

&#x20; endpoint (`localhost:11434`). No data is transmitted to external or cloud

&#x20; APIs. This significantly reduces the attack surface for data leakage.

\- \*\*PII masking.\*\* Before a request reaches the model, email addresses and

&#x20; phone numbers are detected and replaced with `\[EMAIL]` / `\[PHONE]` by the

&#x20; governance layer (`app/privacy.py`, function `mask\_pii()`). Masking is

&#x20; applied to every input that would otherwise be passed to `askModel()`.

\- \*\*No secrets in prompts or logs.\*\* Passwords, API keys, tokens, and similar

&#x20; secrets must never be included in user prompts, in `commands.txt`, or in

&#x20; audit logs.

\- \*\*Whitelisted command execution.\*\* Program execution is limited to entries

&#x20; listed in `commands.txt`. Adding a new entry requires approval by the

&#x20; Security Team. The current implementation uses substring matching

&#x20; (`runCommand()`), which is a known risk and is mitigated by the whitelist

&#x20; and by audit logging of every `COMMAND\_MATCHED` event.



\---



\## 3. Human Oversight



\- Requests containing sensitive decision keywords (e.g., \*loan, salary, hire,

&#x20; fire, approve, кредит, зарплата, увольнение, одобрить\*) are \*\*not\*\* answered

&#x20; by the AI. They are flagged with status `PENDING\_REVIEW` and routed to a

&#x20; human reviewer (`app/human\_review.py`).

\- The assistant never issues a final decision on financial, employment, legal,

&#x20; or medical matters; it only prepares context for the human reviewer.

\- Changes to the command whitelist (`commands.txt`) and to the governance

&#x20; controls require review by the Compliance Officer before deployment.

\- A real employee dashboard or external approval system is not required; a

&#x20; simulated human review workflow (status `PENDING\_REVIEW` + audit log entry)

&#x20; is sufficient for the current version of the application.



\---



\## 4. Transparency



\- Users are informed that VSA answers are AI-generated: model responses are

&#x20; rendered separately from system messages (yellow text in the raylib UI) and

&#x20; carry an AI-generated disclaimer in the help screen.

\- Users are advised not to enter sensitive personal data. The PII masking

&#x20; layer protects against accidental disclosure but does not replace user

&#x20; caution.

\- Model failures are reported honestly to the user (e.g., \*"Ollama doesn't

&#x20; answer"\*, \*"Model doesn't work"\*) instead of silently returning fabricated

&#x20; output.

\- When a request is routed for human review, the user receives an explicit

&#x20; message: \*"This request requires human review."\*



\---



\## 5. Audit Logging



All key events are recorded with timestamps to `audit.log` via

`app/audit\_logger.py` (`log\_event()`):



| Event | Triggered when |

|---|---|

| `REQUEST\_RECEIVED` | user submits a message (presses Enter) |

| `PII\_MASKING\_TRIGGERED` | email or phone number detected and masked |

| `COMMAND\_MATCHED` | input matched a whitelisted command in `commands.txt` |

| `HUMAN\_REVIEW\_REQUESTED` | request flagged as `PENDING\_REVIEW` |

| `AI\_RESPONSE\_GENERATED` | model returned a successful answer |

| `MODEL\_FAILURE` | Ollama request failed or returned non-200 |



Logs store event types and masked details only — never raw PII, passwords, or

keys. Log files are retained for 90 days. Access is restricted to the DevOps

Engineer and the Security Team.



\---



\## 6. Incident Reporting



\- Any suspected governance or security issue — prompt injection, unexpected

&#x20; program launch via `ShellExecuteA`, PII appearing in logs, model outputting

&#x20; harmful advice — must be reported immediately to the Security Team via the

&#x20; internal incident portal or by opening a GitHub issue tagged `security`.

\- Incidents are classified \*\*Low / Medium / High\*\* (see `governance/risk-register.csv`).

&#x20; High-severity incidents require disabling the affected control path (e.g.,

&#x20; command execution or AI answering) until remediation.

\- The Security Team performs a post-incident review and updates this policy

&#x20; and the risk register accordingly.

\- Automated governance checks run on every push and pull request via the

&#x20; GitHub Actions workflow `.github/workflows/governance-checks.yml`. A failing

&#x20; check blocks the merge until the issue is resolved.

