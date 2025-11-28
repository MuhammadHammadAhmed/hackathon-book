<!--
Sync Impact Report:
Version change: 0.0.0 -> 1.0.0
Modified principles: None (all new content)
Added sections: Core Principles, Technology Stack, Development Workflow, Governance
Removed sections: None
Templates requiring updates:
- .specify/templates/plan-template.md: ⚠ pending
- .specify/templates/spec-template.md: ⚠ pending
- .specify/templates/tasks-template.md: ⚠ pending
- .specify/templates/commands/*.md: ⚠ pending
Follow-up TODOs: None
-->
# Hackathon Book Project Constitution

## Core Principles

### I. AI/Spec-Driven Development
Every aspect of book creation, including content generation and deployment, MUST be driven by AI using Spec-Kit Plus and Claude Code. Manual intervention should be minimized.

### II. Integrated RAG Chatbot
The published book MUST include an embedded Retrieval-Augmented Generation (RAG) chatbot. This chatbot MUST leverage OpenAI Agents/ChatKit SDKs, FastAPI, Neon Serverless Postgres, and Qdrant Cloud Free Tier to answer user questions about the book's content, including user-selected text.

### III. Docusaurus & GitHub Pages Deployment
The book MUST be written using Docusaurus for static site generation and deployed to GitHub Pages for public accessibility. The deployment process MUST be automated.

### IV. Content Accuracy & Relevance
The RAG chatbot MUST provide accurate and relevant answers based solely on the book's content. Mechanisms for content validation and retrieval effectiveness MUST be in place.

### V. Scalability & Maintainability
The chatbot's backend (FastAPI, Neon, Qdrant) MUST be designed with scalability and maintainability in mind, ensuring efficient performance and ease of updates.

## Technology Stack

The project MUST exclusively use Docusaurus for static site generation, OpenAI Agents/ChatKit SDKs for chatbot intelligence, FastAPI for API backend, Neon Serverless Postgres for relational data, and Qdrant Cloud Free Tier for vector search.

## Development Workflow

Development MUST adhere to Spec-Driven Development (SDD) principles using Spec-Kit Plus. All code changes MUST be thoroughly tested. Continuous integration and deployment (CI/CD) practices MUST be followed for automated builds, tests, and deployments.

## Governance

This constitution defines the foundational principles and technical direction for the Hackathon Book Project. Amendments to this document require team consensus and MUST be versioned semantically. All contributions MUST align with these principles. Non-compliance requires documented justification and explicit approval.

**Version**: 1.0.0 | **Ratified**: 2025-11-28 | **Last Amended**: 2025-11-28
