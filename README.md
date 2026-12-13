# Multi-Agent Business Automation Platform

**Portfolio project 10/10 — AI with Sudhi**

A governed workflow platform where specialized agents collaborate on business tasks through typed tools, explicit handoffs, approval checkpoints, and auditable execution.

> This repository is an actively developed portfolio project. The capabilities below are planned and are not claimed complete.

## Technology direction
Python, FastAPI, React + TypeScript, workflow orchestration, relational persistence adapter.

## Planned capabilities
- Workflow graph with typed agent roles and handoffs
- Tool permissions scoped by agent and workflow
- Human approval gates for consequential actions
- Durable run state, retries, idempotency, and recovery
- Audit log, trace view, and execution budget controls
- Scenario tests for tool failures and unsafe action attempts

## Planned layout
```text
frontend/ (React + TypeScript)
backend/ (FastAPI)
  app/agents, workflows, tools, approvals, persistence, api
  tests/
docs/
```

## Governance principles
Agents receive only the tools required for their role. Consequential actions require explicit approval. Runs are bounded by step, time, and cost budgets. Tool calls are validated and audited; retries must be idempotent.

## Status
Initial project definition. Implementation will be delivered incrementally with tests and workflow examples.
