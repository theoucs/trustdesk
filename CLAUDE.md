@AGENTS.md

# Trustdesk

Drafts answers to security questionnaires and RFPs from a company's documentation, with a source for every answer. Portfolio project, shown live in interviews: it must stay online and working.

- Live: https://trustdesk.tblabs.dev (Vercel project `trustdesk`, Paris region). Public repo `theoucs/trustdesk`.
- How it works and why: `README.md`, then `docs/COMMENT_CA_MARCHE.md` (every design choice and measurement). Evaluation runs live in `runs/`.
- Models run on the Mistral and Gemini free tiers, with low rate limits (Mistral: 2 requests a minute), which is why Gemini drafts by default.
- The case study at tblabs.dev/work/trustdesk (repo `../tblabs`) quotes numbers from this repo: if a figure changes here, update the page too.
