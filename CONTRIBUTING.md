# Contributing

**English** · [한국어](CONTRIBUTING.ko.md)

Anyone can open a pull request. **Every PR is reviewed by the Antation team before it is merged.**

## Submit a new skill

1. Fork this repository.
2. Copy [`templates/plugin`](templates/plugin) to `plugins/<skill-name>/`. Use lowercase letters and `-` only (for example `anatomy-figures`, `exam-quiz`).
3. Fill it in.
   - `.claude-plugin/plugin.json`: `name` must match the folder name; `description` is one sentence.
   - `skills/<skill-name>/SKILL.md`: the skill itself. If you already have a skill, you can put its whole folder here.
   - `README.md`: what it makes, how to use it, and a made-up example.
4. Open a pull request. **You don't need to touch `marketplace.json` or the skill list in the root README.** The Antation team adds them when merging.

### Review criteria

- Does it produce something medical students actually study with (notes, questions, flashcards, figure summaries, ...)?
- If it overlaps an existing skill, we may suggest improving that skill instead.
- Does SKILL.md tell Claude clearly what to do? Write "do X", not "if possible" or "as appropriate".
- Skills with scripts, hooks or MCP servers get a closer look. Code that sends data elsewhere, deletes files without asking, or downloads things from unknown sources will not be merged.

Merged skills are added to `marketplace.json`, and anyone can install them with `/plugin install <skill-name>@med-notes`.

## Improve an existing skill

New subject templates, rule fixes and layout tweaks are all welcome. Read the skill's README first.

- To add a subject to **table-notes**: copy `plugins/table-notes/skills/table-notes/references/subjects/_template.md` to `<subject>.md`, and add a row to the subject table in the skill's README.
- For large changes that alter everyone's output (such as what a color means), open an issue to discuss before the PR.

## Languages

- Give each skill an English `README.md`, plus a version in your own language if you like (`README.ko.md`, ...). Link them to each other at the top.
- `SKILL.md` can be written in any language, but it must tell Claude to **produce output in the user's language**.
- Write `plugin.json`'s `description` in English first; you may append your own language after it.

## What not to upload

- **Past exams, lecture slides, transcripts or quiz questions.** They belong to the school and the professor. Make up examples instead.
- Anything that identifies a school or a professor by name.
- Images with a source (textbook figures, slide pictures).
- Someone else's prompt or skill copied without permission.

## A good PR

- One or two lines on **why** it's needed and how it went when you used it.
- A made-up example of the output.
- One skill per PR.

## Try it before you submit

You can install your fork directly in Claude Code.

```
/plugin marketplace add ./
/plugin install <skill-name>@med-notes
```

A new skill that is not in `marketplace.json` yet can be tried with `claude --plugin-dir plugins/<skill-name>`.

By submitting, you agree that your skill is published under the MIT License.
