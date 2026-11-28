# Text-to-SQL Analytics

## Introduction

This project helped a five-person IT team at George Mason University answer reporting questions without waiting days for someone to write or revise a SQL query. I built an AI-powered Text-to-SQL platform that translated questions written in plain language into analytical SQL, with auditable, read-only access to the reporting database.

## Table of Contents

- [How it works](#how-it-works)
- [Data modeling and testing](#data-modeling-and-testing)
- [Technologies used](#technologies-used)
- [Results](#results)
- [Repository contents](#repository-contents)

## How it works

1. A team member asks a reporting question in plain language.
2. The platform translates the question into SQL for the relational reporting database.
3. The query runs through read-only access, so it can retrieve data without changing database records. Access is auditable for review.
4. The query results give the team a starting point for answering the reporting question.

## Data modeling and testing

- Designed relational schemas, table relationships, joins, and validation rules for reporting workflows.
- Refactored complex analytical SQL and legacy transformations to improve maintainability.
- Documented database and application workflows so the team could understand how the reporting logic was organized.
- Used Python, Playwright MCP, and GitHub Copilot to automate test generation and regression validation before release.

## Technologies used

SQL, Python, Playwright MCP, and GitHub Copilot.

## Results

Reporting turnaround dropped from **2–3 days to minutes** for the five-person IT team.

## Repository contents

This repository contains the project write-up. Source code, datasets, and setup instructions have yet to be added.
