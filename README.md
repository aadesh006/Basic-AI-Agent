# Basic AI Research Agent

**Tool-Calling LLM Agent for Automated Research & Structured Output**

---

## Overview

**Basic AI Research Agent** is a lightweight, command-line AI agent built using **LangChain** and **Google Gemini**.  
The agent performs autonomous research on a given topic by dynamically calling external tools such as web search and Wikipedia, then produces a **structured research summary** that is automatically saved to disk.

This project demonstrates:
- Tool-calling agents
- Structured LLM outputs using schemas
- Multi-tool orchestration
- Practical agent workflows (search → reason → store)

---

## What This Agent Does

Given a research query, the agent will:

1. Decide which tools are necessary
2. Perform web search and/or Wikipedia lookup
3. Synthesize information using an LLM
4. Output results in a **strict structured format**
5. Persist results to a text file with timestamps

The entire pipeline runs **autonomously after a single user prompt**.

---

## Project Structure

```text
aadesh006-basic-ai-agent/
├── main.py               # Agent setup & execution
├── Tools.py              # Tool definitions (search, wiki, save)
├── requirement.txt       # Python dependencies
├── research_output.txt   # Saved research results
└── README.md             # Project documentation
