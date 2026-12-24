# Pulse: design decisions

## Home screen

A ranked list of accounts that answers "who needs me today?"

- Color shows the health band.
- Gray means there isn't enough data to judge.
- The default order is weighted by account tier. A toggle switches to the raw score.

## Explain the score

Opening an account shows the top reasons behind its score in plain English.

## Trend

Two consecutive months of decline flags a falling account.

## Approval queue

Drafted next actions wait here until the CSM approves them.

## Alerts

In-app toasts or webhooks such as Slack. No email alerts.

## Data

The demo runs on a small fictional dataset in Postgres, hosted locally. The scoring is written in SQL and Python.

## Not decided yet

- Signal weights
- Score cutoffs for each color band
- How often Pulse checks for changes
- What the app's interface is built with
