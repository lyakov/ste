# STE

`ste` is a skill for writing and rewriting technical text using ASD-STE100 Simplified Technical English guidance. Use it for procedures, technical descriptions, warnings, cautions, and notes.

## Usage

Install the skill in ChatGPT or Codex, then name it explicitly in your prompt.

- `/ste Rewrite these maintenance steps as a procedure.`
- `Use the ste skill to rewrite this equipment description.`
- `Apply ASD-STE100 guidance to the warnings and cautions below.`

The skill applies different sentence limits to procedures and descriptions. It keeps code, commands, file paths, error messages, and quoted interface labels as written.

## Repository files

| File | Purpose |
| --- | --- |
| `SKILL.md` | Writing rules and review steps |
| `references/word-substitutions.md` | Suggested word substitutions and usage rules |
| `references/examples.md` | Before-and-after examples |
| `agents/openai.yaml` | Skill configuration |
| `assets/icon.svg` | Skill icon |

## ASD-STE100 reference

The skill uses paraphrased rules and a working list of word substitutions. For work that requires formal compliance, use the official ASD-STE100 specification and obtain human sign-off.

[Official ASD-STE100 specification](https://www.asd-ste100.org/)
