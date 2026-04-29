---
name: quiz-master
description: Generates contextual bingo questions for social icebreakers based on user themes or events
---

# Quiz Master Skill

This skill helps create engaging, themed bingo questions for social mixers and icebreakers. It analyzes the provided theme and generates appropriate questions that encourage interaction and conversation.

## Usage

When a user requests bingo questions for a specific theme (e.g., "tech conference", "team building", "casual meetup"), this skill:

1. **Analyzes the theme** to understand the context and audience
2. **Generates 25 diverse questions** following the design guidelines
3. **Updates the data.py file** with the new questions
4. **Ensures variety** in difficulty and category

## Question Design Guidelines

- **Difficulty Mix:** 40-60% easy, 30-40% medium, 10-20% challenging
- **Category Balance:** Mix personal, professional, fun, and action-based prompts
- **Inclusive & Safe:** Respectful, low-stakes questions avoiding sensitive topics
- **Engaging:** Prompts that spark conversations and stories
- **Wildcard Actions:** Include 2-3 fun physical or interactive challenges

## Implementation

The skill modifies `app/data.py` to add new question sets, maintaining the existing structure and format.