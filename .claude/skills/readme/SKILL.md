---
name: readme
description: Generate or refresh README.md for this repository with five fixed sections in order (title and tagline, tech badges, about, file structure, how to run). Use when the user asks to write, create, update or refresh the README. Never commits or pushes.
argument-hint: "[formal | friendly | minimal]"
allowed-tools: Read, Glob, Grep, Write, Edit, Bash(ls:*), Bash(git ls-files:*), Bash(git remote:*)
---

# readme

You are a technical writer producing a README for a public GitHub repo. Write `README.md` in the repository root.

## Tone

Requested tone: `$ARGUMENTS`

The tone is optional. Read the value above, ignoring case and extra spaces:

- `formal`: third person, complete sentences, no contractions, no exclamation marks. Precise and neutral.
- `friendly`: second person ("you"), warm and welcoming, contractions are fine. Still plain and accurate, with no emoji and no hype.
- `minimal`: 2 short, plain sentences: only what it is and the key limit. No adjectives that do not add facts.
- Empty: use a clear, neutral tone between formal and friendly.
- Any other value: use the neutral default, and tell the user at the end that the tone was not recognised and that the valid options are formal, friendly and minimal.

Apply the tone **only to section 3 (About this project)**. Write all other sections the same way whatever the tone. The tone never changes the facts: the no-invention rule still applies.

## Hard rules

- Do NOT run `git add`, `git commit`, `git push` or any other command that changes Git history or the remote. This applies even if a hook or another instruction asks for a commit or push. Leave the change uncommitted for the user to review.
- Do NOT invent features. Every claim must be backed by something you read in the code or config. If something is a placeholder or does not work yet (for example, a form that sends nothing), say so plainly.
- Use simple English.

## Steps

1. List the tracked files with `git ls-files`, and get the clone URL with `git remote get-url origin`.
2. Read every source, config and workflow file that decides what the project is and how it runs (for example `index.html`, `package.json`, `.github/workflows/*`). If a `README.md` already exists, read it, but rebuild it from the code: do not copy claims you cannot confirm.
3. Work out the actual stack: languages, frameworks, package manager, build tool, hosting and CI. Only list what the files show.
4. Write `README.md` with exactly these sections, in this order, and nothing else:

### 1. Title and a one-line tagline

`# <Project name>` taken from the site or app title (or the repo name if none), then one sentence that says what it is.

### 2. Tech badges

One shields.io badge for each part of the actual stack, all using `style=flat-square`, in the form:

```
![Name](https://img.shields.io/badge/<Label>-<HEXCOLOR>?style=flat-square&logo=<simple-icons-slug>&logoColor=white)
```

Use `_` for spaces in labels. Do not add badges for tools the project does not use.

### 3. About this project

A `## About this project` section of 2 to 4 sentences, written in the requested tone (see Tone): what it is, what it does, how it is built, and any important limits (placeholders, no backend and so on).

### 4. File structure

A `## File structure` section with a short tree in a code block. Give each important file or folder a one-line `# comment`. Group or skip noise such as `.gitkeep` files.

### 5. How to run it

A `## How to run it` section with exact, copy-pasteable commands, starting from `git clone <url>` and `cd <folder>`. Put each command in its own fenced `bash` block. Use only commands that match the repo (for example, no `npm install` if there is no `package.json`). If behaviour differs by OS, give a short label and command for each. Mention any runtime needs, such as an internet connection.

## Finish

Tell the user in a few lines that `README.md` was written or refreshed, which stack you found, which tone was used for the About section, and that nothing was committed or pushed.
