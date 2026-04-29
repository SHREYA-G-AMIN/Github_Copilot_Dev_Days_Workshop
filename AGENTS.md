# Workspace Agents

This file lists the custom agents available in this workspace for specialized tasks.

## Available Agents

### Quiz Master (`quiz-master`)
- **Purpose**: Creates fun and engaging icebreaker questions and bingo prompts
- **Usage**: Describe the theme of questions you want (e.g., "tech conference mixer")
- **Tools**: search, edit
- **File**: `.github/agents/quiz-master.agent.md`

### Pixel Jam (`pixel-jam`)
- **Purpose**: Generates pixel art and visual assets
- **Usage**: Describe the image or icon you need
- **Tools**: image generation tools
- **File**: `.github/agents/pixel-jam.agent.md`

### TDD Agents
- **TDD Green** (`tdd-green`): Focuses on writing tests that pass
- **TDD Red** (`tdd-red`): Focuses on writing failing tests first
- **TDD Refactor** (`tdd-refactor`): Handles refactoring code while maintaining tests
- **TDD** (`tdd`): General TDD workflow management

### UI Review (`ui-review`)
- **Purpose**: Reviews and suggests improvements for user interfaces
- **Usage**: Provide UI code or screenshots for feedback
- **Tools**: analysis tools
- **File**: `.github/agents/ui-review.agent.md`

## How to Use

To invoke an agent, use the format: `@[agent-name] [task description]`

For example: `@quiz-master Create questions for a Python conference`

## Skills

### Quiz Master Skill (`quiz-master`)
- **Purpose**: Generates contextual bingo questions for social icebreakers
- **File**: `.github/skills/quiz-master/SKILL.md`