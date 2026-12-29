# Changelog

## 0.1.0 (unreleased)

First experimental version. It supports `blood` 0.0.26 only.

- Create and read scrapes, batches, crawls, maps, answers and searches, and update their metadata.
- List batch items and crawl pages, cancel a batch, and retrieve stored content.
- Walk all pages of a list with a page budget and a check for repeated cursors.
- Wait for a batch or a crawl with a time budget.
- Send a request to any other endpoint with `raw_request`.
- Name every failure with its own type.

Planned for 0.2.0: webhooks, monitors, schedules, files, feedbacks, rate limits and billing. Until
then, reach these endpoints with `raw_request`.
