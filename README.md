# RentAHuman Building

Repo-first BuildingHub package for RentAHuman.

Let AI agents hire humans for real-world tasks through RentAHuman's MCP server or REST API.

This package mirrors the reviewed BuildingHub manifest for `rentahuman`. Installing the building contributes setup guidance, Agent Town placement metadata, and agent-facing capability notes only. It does not grant credentials, run service actions, or install executable code from this repository.

## What It Connects

- Requires RentAHuman MCP, REST API, or account setup where the agent runs. Vibe Research tracks the building and guide only; API keys, operator pairing, payments, and escrow approval stay with the agent runtime and human workflow.
- Tool surface: `RENTAHUMAN_API_URL`
- Tool surface: `RENTAHUMAN_API_KEY`
- Tool surface: `MCP`
- Tool surface: `API`
- Tool surface: `URL`
- Tool surface: `REST`
- Tool surface: `npx`
- Tool surface: `RentAHuman MCP`
- Endpoint: `RentAHuman`
- Endpoint: `MCP guide`
- Endpoint: `API docs`
- Endpoint: `OpenAPI spec`
- Endpoint: `Agent quickstart`
- Endpoint: `RentAHuman MCP`
- Capability: `RENTAHUMAN_API_URL`
- Capability: `RENTAHUMAN_API_KEY`
- Capability: `MCP`
- Capability: `API`
- Capability: `URL`
- Capability: `REST`
- Capability: `npx`
- Capability: `RentAHuman MCP`

## Setup Expectations

1. Read the agent docs: Review the MCP guide, REST API docs, and task/payment model before giving agents write access.
2. Connect RentAHuman: Configure the MCP server or REST API in the provider or local environment that will use it.
3. Set approval rules: Require explicit human approval before posting paid bounties, funding escrow, releasing payment, or exposing private data.
4. Install the building: Add RentAHuman to Agent Town once the MCP or API path is ready.

## Safety Notes

- Keep secrets, tokens, private keys, account IDs, local-only data, transcripts, screenshots, and private user content out of this package repository and the BuildingHub catalog.
- Treat this repository as declarative metadata. Executable helpers belong in separately reviewed integrations.
- No secret setup variables are declared in this manifest.

## Source Files

- `buildinghub/building.json` is the source manifest submitted to BuildingHub.
- `assets/thumbnail.svg` is the catalog thumbnail.
- `docs/review-notes.md` records the review checklist for this version.


