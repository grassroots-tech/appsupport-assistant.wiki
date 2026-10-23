# GTM Platform — Application Support Wiki

Welcome. This wiki is the **single source of truth** for supporting the Grassroots Tech Movement (GTM) platform: storefronts for community and ally businesses, where a small Buyer Fee on outside purchases funds community projects through a nonprofit.

It is written for **Application Support engineers**: people who need to know what the system is, how a request moves through it, and what to do when something breaks.

## Pages

| Page | Use it when |
|---|---|
| [[Architecture Overview]] | You need the big picture: what runs where |
| [[Request and Payment Flow]] | A user says a page, checkout or upload failed |
| [[Troubleshooting Runbook]] | Something is broken right now |
| [[Glossary and Escalation]] | You hit an unfamiliar term or need to hand off |

## Ask the wiki

The companion tool **appsupport-assistant** (this repo) searches these pages and answers support questions, citing the page it used. Run `python3 ask.py "your question"`, or add `--ai` to have Amazon Bedrock write the answer.

## Conventions

- Every runbook entry follows **Symptom → Check → Fix → Prevent**.
- Commands assume `kubectl` is pointed at the dev cluster and the namespace is `gtm`.
- No secrets, IPs or account IDs go in this wiki. It is public.

