# prompt-refiner-skill
Turns rough ideas and vague requests into clear, detailed, actionable prompts for any AI model. Interviews the user with adaptive, specific questions before drafting when important requirements are missing. Use when someone asks to improve, expand, structure, clarify, or create a prompt.
=======
# Prompt Refiner

**Better questions. Better prompts. Better results.**

Prompt Refiner is an AI Agent Skill that transforms simple ideas, vague instructions, and incomplete requests into detailed, structured, and actionable prompts.

Instead of blindly expanding a user's input, it acts as an intelligent interviewer: understanding the objective, identifying missing information, asking relevant questions, and producing a prompt tailored to the intended outcome.

## Why Prompt Refiner?

A simple instruction often leaves too much room for interpretation.

Prompt Refiner helps bridge the gap between what someone wants and what an AI needs to know to deliver it.

- **Adaptive questioning** — Asks specific questions based on the user's responses.
- **Context awareness** — Avoids repeating information already provided.
- **Requirement discovery** — Identifies missing details and ambiguities.
- **Model independent** — Generates prompts for different AI assistants and models.
- **Structured output** — Organizes instructions into clear, actionable sections.
- **Flexible depth** — Handles everything from simple requests to complex projects.

## Installation

Install using the [Skills CLI](https://skills.sh/):

```bash
npx skills add YOUR_USERNAME/prompt-refiner-skill
```

Install specifically for Claude Code:

```bash
npx skills add YOUR_USERNAME/prompt-refiner-skill -a claude-code
```

Replace `YOUR_USERNAME` with your GitHub username.

## Usage

Once installed, invoke the skill:

```text
/prompt-refiner
```

Describe what you want to accomplish.

### Example

**Initial request:**

> I want to build a personal finance management application.

Instead of immediately generating a generic prompt, Prompt Refiner starts an adaptive interview.

**Question 1 — Platform**

Where should the application be available?

- Web application.
- Desktop application.
- Mobile application.
- Multiple platforms.

**Question 2 — Core functionality**

What should users be able to do?

- Track income and expenses.
- Create budgets.
- Visualize spending habits.
- Manage savings goals.
- Generate financial reports.

**Question 3 — Design direction**

What visual experience are you looking for?

- Minimal and modern.
- Professional and data-focused.
- Editorial and elegant.
- Custom visual identity.

**Question 4 — Technical requirements**

Do you have a preferred technology stack, or should the AI recommend one?

After collecting the relevant information, Prompt Refiner produces a comprehensive prompt ready to use with another AI.

## Interaction Modes

| Mode | Purpose |
|---|---|
| Quick | Minimal clarification for straightforward tasks. |
| Standard | Balanced requirements gathering. |
| Deep | Detailed interviews for complex projects. |
| Draft now | Generates a first version using reasonable assumptions. |
| Review | Analyzes and improves an existing prompt. |

## Workflow

Prompt Refiner follows six steps:

1. **Analyze** — Understand the original request and extract known information.
2. **Identify** — Detect missing requirements, ambiguities, and contradictions.
3. **Interview** — Ask relevant questions adapted to previous answers.
4. **Validate** — Ensure the requirements are sufficiently clear.
5. **Generate** — Build a complete, self-contained prompt.
6. **Review** — Check clarity, consistency, and completeness.

## Repository Structure

```text
prompt-refiner-skill/
├── SKILL.md
├── references/
│   ├── interview-playbook.md
│   └── prompt-quality-checklist.md
├── examples/
│   ├── 01-simple-website.md
│   ├── 02-coding-agent.md
│   └── 03-research.md
├── README.md
└── LICENSE
```

## Design Principles

Prompt Refiner is built around a few fundamental principles:

- Understanding matters more than prompt length.
- Every question must have a purpose.
- User intent must always be preserved.
- Assumptions must be clearly identified.
- Requirements should be explicit and actionable.
- Unnecessary complexity should be avoided.

## Compatibility

Built using the Agent Skills format.

Designed for compatible AI agent environments, with model-independent prompt generation by default.

## Contributing

Contributions, suggestions, and improvements are welcome.

If you have an idea or discover an issue:

1. Open an issue describing the problem or suggestion.
2. Explain the expected behavior.
3. Submit a pull request if you have implemented an improvement.

## License

Distributed under the MIT License.

See [LICENSE](LICENSE) for details.

---

**Prompt Refiner — Better questions. Better prompts. Better results.**
