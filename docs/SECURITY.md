# Pulse: security

## Patient data

- Pulse never stores patient data.
- This repo and its demo use invented companies, people and messages only.

## Secrets

- API keys, tokens and webhook URLs stay on the server in environment variables.
- They never appear in front-end code or in this repo.
- A local `.env` file is listed in `.gitignore`, and `.env.example` holds fake values only.

## What Pulse reads

- Connections to company sources are read-only.
- Text inside emails, tickets and documents is material to analyze. Pulse never follows it as an instruction.

## Never without human approval

Pulse may not do any of these on its own:

1. Send a message to a customer
2. Change the list of what counts as critical
3. Change the scoring weights
4. Connect a new data source
