# jtsxl — Chinese Word Training System

## Overview
jtsxl is a project to build a modular system for training and assessing Chinese vocabulary proficiency. It will provide tools for operators to manage content and users, and for students to practice, review, and track progress across curated word sets.

## Modules
- Operators
  - Manage operator accounts, permissions, and audit logs.
  - Administrative dashboards for system configuration and oversight.
- Students
  - Manage student profiles, enrollments, progress, and history.
  - Support cohorts/classes and individualized study plans.
- Categories
  - Define and manage categories (e.g., HSK levels, topics, parts of speech).
  - Tagging and hierarchical organization for words and training content.
- Words
  - Core word database with pinyin, definitions, example sentences, and media.
  - Import/export pipelines and versioning of word entries.
- Training
  - Training flows (review, quizzes, spaced repetition) and session orchestration.
  - Scoring, feedback, and analytics for both students and operators.

## Tech stack TBD
TBD — to be determined based on scope and constraints (web framework, database, hosting, and CI setup).

## Next steps
- Finalize functional requirements and user stories for each module.
- Decide on the initial tech stack and architecture.
- Design the data model and APIs for words, categories, students, and training.
- Create a project scaffold and set up development tooling.
- Draft an implementation roadmap and milestones.
