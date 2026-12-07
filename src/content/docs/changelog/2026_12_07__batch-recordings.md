---
title: "Create recordings in batches"
slug: changelog/2026-12-07-batch-recordings
description: "Record multiple versions of a page in one request with shared settings and per-recording variations."
section: Changelog
tableOfContents: false
changelog:
  date: '2026-12-07'
  anchor: batch-recordings
sidebar:
  hidden: true
---

Create desktop and mobile recordings of the same page with one call to `POST /v1/recording/batch`. Set the page URL, duration, and scroll actions once in `default_options`, then supply the viewport for each recording in `variations`.

Say a pull request changes three landing pages. Your CI job identifies the changed pages, deploys a preview, then sends their preview URLs in one batch with a shared scroll action. The job posts a single PR comment linking each page to its recording, so reviewers can watch all three scroll past and spot a sticky header covering a call to action.

The API returns a recording ID, status URL, and media URL for each variation in the order you sent them. Each variation uses its usual recording credits, including repeated variations. [Batch recording example](/getting-started/using-the-api/#batch-recording-creation)

[All updates](/changelog/)
