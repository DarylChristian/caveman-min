# Caveman for GitHub Copilot

Makes GitHub Copilot respond in compressed caveman-style prose — cuts ~65-75% output tokens while keeping full technical accuracy.

## Before / After

**Before (default Copilot):**
> Sure! I'd be happy to help you with that. The issue you're experiencing is likely caused by a null reference exception when the user object isn't found in the database. You might want to add a null check before accessing the email property.

**After (caveman):**
> Bug: `user` can be null after `.find()`. Add guard before `.email`. Fix:

## Setup

### Option 1: Drop into any repo (quickest)

Copy `.github/copilot-instructions.md` into your repository root. Copilot picks it up automatically — no config needed.

```
your-repo/
└── .github/
    └── copilot-instructions.md   ← copy this file
```

### Option 2: Upload to centralized prompts repository

Use the files in this repo to upload to your enterprise prompts platform:

| File | Upload as | Purpose |
|------|-----------|---------|
| `copilot-instruction-caveman.md` | **Copilot Instruction** | All-in-one: core mode + commit + review + compress |
| `agent-skills/agent-skill-caveman.md` | **Agent Skill** | Core caveman with intensity levels |
| `agent-skills/agent-skill-caveman-commit.md` | **Agent Skill** | Terse commit messages (Conventional Commits) |
| `agent-skills/agent-skill-caveman-review.md` | **Agent Skill** | One-line code review comments |
| `agent-skills/agent-skill-caveman-compress.md` | **Agent Skill** | Compress prose files to caveman style |

## What You Get

| Feature | How to use |
|---------|-----------|
| Caveman mode | Automatic — just chat with Copilot |
| Switch intensity | Type `/caveman lite`, `/caveman full`, or `/caveman ultra` |
| Classical Chinese mode | Type `/caveman wenyan` |
| Turn off | Type `stop caveman` or `normal mode` |
| Commit messages | Type `/caveman-commit` |
| Code reviews | Type `/caveman-review` |
| File compression | Type `/caveman-compress <filepath>` |

## Intensity Levels

| Level | Style |
|-------|-------|
| **lite** | No filler. Full sentences. Professional but tight. |
| **full** (default) | Drop articles, fragments OK. Classic caveman. |
| **ultra** | Max abbreviation. Arrows for causality. One word when one word enough. |

## Credits

This project is entirely based on [caveman](https://github.com/JuliusBrussee/caveman) by [Julius Brussee](https://github.com/JuliusBrussee). All credit for the original caveman concept, rules, and skill definitions belongs to him.

This repo is simply a repackaged version of his work, restructured specifically for GitHub Copilot and enterprise use.
