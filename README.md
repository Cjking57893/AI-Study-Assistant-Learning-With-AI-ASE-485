# AI-Study-Assistant-Learning-With-AI-ASE-485

# Learning with AI

**Author:** Cody King
**Course:** ASE 485 – Applied Software Engineering Capstone

---

## Overview

This repository documents how I use AI as a learning and development tool throughout my capstone project, StudyPal — an AI-powered study assistant that helps students generate flashcards and quizzes from their uploaded notes.

My focus areas involve integrating a third-party AI model into a full-stack application and building a CI/CD pipeline to automate testing and deployment. Both are areas I had no prior experience with before this project.

AI is used to help me understand new concepts, evaluate technical approaches, and work through implementation challenges — not as a replacement for learning or problem-solving.

---

## Topic 1: Integrating AI Within Software

### Why I Need to Learn This

StudyPal's core feature is AI-powered generation of flashcards and quiz questions from user-uploaded notes. This requires calling an external language model (Mistral Small 3 via HuggingFace's Inference API), crafting effective prompts, parsing structured output, and handling the constraints of working with an LLM in a production application.

Building this integration involves understanding:

- How to communicate with LLM APIs and handle their responses
- How to write system and user prompts that produce consistent, usable output
- How to work within model constraints like token limits and context windows
- How to parse unstructured AI output into structured application data

### What I Want to Learn

- **LLM API Integration**: How chat completion APIs work, request/response structure, authentication, and error handling
- **Prompt Engineering**: Crafting system prompts that constrain output format and ensure the model only uses provided content
- **Token Management**: Understanding tokenization, context window limits, and how to budget tokens between input content and generated output
- **Output Parsing**: Strategies for reliably extracting structured data (flashcards, quiz questions) from free-form AI text responses
- **Failure Handling**: Dealing with malformed responses, empty results, API rate limits, and model downtime gracefully

### How I Learn with AI

- Research how chat completion APIs differ from traditional REST APIs and what patterns work best
- Ask AI to explain tokenization and how context window size affects what content can be processed
- Brainstorm prompt structures and evaluate which formats produce the most consistent, parseable output
- Debug issues where the model returns unexpected formats or ignores prompt instructions
- Evaluate trade-offs between different models (size, speed, cost, quality) for the specific use case of educational content generation

AI helps me build intuition for a technology I have no prior experience with, while I make the architectural and implementation decisions myself.

---

## Topic 2: CI/CD (Continuous Integration / Continuous Deployment)

### Why I Need to Learn This

StudyPal is a full-stack application with a React frontend, Express backend, and PostgreSQL database deployed to Heroku. Without CI/CD, every deployment is a manual, error-prone process — and there's no safety net to catch broken code before it reaches production.

Setting up a proper CI/CD pipeline is important for:

- Automatically running tests on every push to catch regressions early
- Ensuring code quality standards are met before merging pull requests
- Automating the deployment process so releases are consistent and repeatable
- Reducing the risk of shipping broken code to users

### What I Want to Learn

- **Pipeline Configuration**: Setting up GitHub Actions workflows for automated testing and deployment
- **Test Automation**: Running backend and frontend test suites automatically on push and PR events
- **Environment Management**: Handling environment variables, secrets, and database connections in CI/CD environments
- **Deployment Automation**: Automating Heroku deployments triggered by successful builds on the main branch
- **Build Validation**: Ensuring the TypeScript project compiles and builds cleanly before deployment

### How I Learn with AI

- Research CI/CD concepts and how GitHub Actions workflows are structured
- Ask AI to explain the differences between CI and CD, and when each matters
- Evaluate different pipeline strategies (test on every push vs only on PRs, deploy on merge to main, etc.)
- Troubleshoot workflow configuration issues like environment setup, caching, and secret management
- Understand best practices for keeping pipelines fast and reliable

AI accelerates my understanding of DevOps concepts that are new to me, while I configure and own the pipeline decisions for my project.
