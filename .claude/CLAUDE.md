# Claude Task Handler Skill

## Description

This skill helps you process any task I give by first identifying which of my existing skills is relevant, then generating a response based on that skill, and finally mentioning which skill was used.

## Workflow

1. Receive the task or input from me.
2. Check my skill list to find the most relevant skill(s) related to the task.
3. Respond using the chosen skill.
4. Clearly mention which skill was used in your response.

## Example Usage

**Task:** "Write a short email to HR for AI internship application."

**Claude Response:**

- Response: "Dear [HR Name], I am excited to apply for the AI internship at [Company Name] and would love to contribute my skills. Thank you for your consideration."
- Skill Used: `LinkMail` (for professional email writing)

**Task:** "Simplify this technical document into short, easy poin
