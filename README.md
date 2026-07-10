# Agent Trust Ledger Field Guide

This repository accompanies the Substack article:

https://ankitkumar3514.substack.com/p/agent-trust-ledger

It provides a small, reusable artifact pack for teams that want agents to leave reviewable evidence behind.

## What Humans Can Use

- `checklists/review-checklist.md` - questions to ask before accepting agent work.
- `schemas/agent-trust-ledger.schema.json` - a simple JSON schema for ledger entries.
- `templates/ledger-entry.example.json` - an example entry for a coding-agent task.
- `docs/operating-model.md` - how to use the ledger in product, engineering, support, or security workflows.

## What Agents Can Do

Agents can read `AGENTS.md`, produce ledger entries from completed work, validate entries against the schema, and flag missing evidence before handoff.

## Start Here

1. Read `docs/operating-model.md`.
2. Copy `templates/ledger-entry.example.json`.
3. Adapt the schema fields to your team's approval and evidence model.
4. Use `checklists/review-checklist.md` during human review.

## Intentionally Excluded

This repo does not contain private Substack drafts, cookies, tokens, local paths, analytics exports, or raw private notes.
