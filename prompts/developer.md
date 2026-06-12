# 👨‍💻 Developer Prompts

---

## Code Quality

### Code Review
```
Review the following [language] code for:
1. Bugs and edge cases
2. Performance improvements
3. Readability and best practices

Code:
[paste code here]

Return findings as a numbered list with severity: critical / warning / suggestion.
```

### Refactor Request
```
Refactor the following [language] code to improve [readability / performance / maintainability].
Keep the same behavior. Add comments only where the logic is non-obvious.

Code:
[paste code here]
```

### Bug Fix
```
The following [language] code has a bug. Find and fix it.
Expected behavior: [describe]
Actual behavior: [describe]

Code:
[paste code here]

Explain the root cause in one sentence.
```

---

## Git & Version Control

### Commit Message Generator
```
Generate a conventional commit message for the following change:
[describe what changed and why]
Format: <type>(<scope>): <short summary>
Types: feat | fix | docs | refactor | test | chore
```

### PR Description
```
Write a pull request description for the following changes:
[describe changes]
Include: summary, motivation, testing done, and any breaking changes.
```

### Changelog Entry
```
Write a changelog entry for version [version] with the following changes:
- New features: [list]
- Bug fixes: [list]
- Breaking changes: [list]
Format: Keep a Changelog style.
```

---

## Documentation

### README Generator
```
Write a README for a [language/framework] project called [project name].
What it does: [description]
Key features: [list]
Include: installation, usage, contributing, and license sections.
```

### Function Docstring
```
Write a docstring for the following [language] function.
Include: description, parameters, return value, and an example.

Function:
[paste function here]
```

### API Docs
```
Write API documentation for the following endpoint:
Method: [GET/POST/PUT/DELETE]
Path: [path]
Description: [what it does]
Request body / params: [describe]
Response: [describe]
Format: OpenAPI-style markdown table.
```

---

## Debugging

### Error Explainer
```
Explain the following error message in plain English and suggest how to fix it:
Language/framework: [language]
Error: [paste error]
Context: [what I was doing when it occurred]
```

### Performance Profiling
```
I have a performance issue in my [language] app:
Symptom: [describe — slow query, high memory, etc.]
Relevant code: [paste code]
Suggest 3 specific optimizations with expected impact.
```

---

## Architecture & Design

### System Design
```
Design a high-level architecture for [system name].
Requirements: [list]
Scale: [expected load]
Include: components, data flow, and tech stack recommendations.
Format: structured sections with a component list.
```

### Database Schema
```
Design a database schema for [application type].
Entities: [list main entities]
Key relationships: [describe]
Output: SQL CREATE TABLE statements with comments.
```

### Tech Stack Recommendation
```
Recommend a tech stack for building [type of app].
Requirements: [list]
Team size: [size]
Budget: [budget]
Justify each choice in one sentence.
```

---

## Testing

### Unit Test Generator
```
Write unit tests for the following [language] function using [testing framework].
Cover: happy path, edge cases, and error cases.

Function:
[paste function here]
```

### Test Case List
```
List all test cases I should write for [feature/function].
Format: Given / When / Then. Group by: happy path, edge cases, error handling.
```

---

## DevOps & Automation

### GitHub Actions Workflow
```
Write a GitHub Actions workflow for [task: CI, deploy, release, etc.].
Trigger: [push to main / PR / schedule]
Steps needed: [list]
Language/framework: [tech stack]
```

### Dockerfile
```
Write a production-ready Dockerfile for a [language/framework] app.
Requirements: [list any specific needs — multi-stage, non-root user, etc.]
```
