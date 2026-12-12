# Claude Code skills cheatsheet

A plain-language guide to five community skill sets for [Claude Code](https://claude.com/claude-code), with a branching flowchart for each kind of work and a 0 to 3 rating for every skill.

Open the site: https://mildwall.github.io/claude-code-skills-cheatsheet/

Use **Quick view** in the top bar for the short version. It keeps the flowchart, the command lists and the score tables, and it prints as a cheatsheet on A4 landscape paper. To share the short version, link to `?view=quick`.

## What the site covers

The site reviews these skill sets, at these versions:

| Skill set | Author | Version reviewed |
| --- | --- | --- |
| `mattpocock-skills` | Matt Pocock | 1.3.1 |
| `pstack` | poteto (Cursor plugins) | 0.15.51 |
| `graphify` | graphify contributors | 0.9.129 |
| `emil` | Emil Kowalski | 1.0.0 |
| `show-me` | HumanLayer (Dex Horthy) | 1.0.1 |

The site has these parts:

- A flowchart for six kinds of work: research project, research code, demo app, hackathon, production app, and writing and docs. You choose which skill sets to use, and each step shows the best skill from your choice.
- An "I want to…" picker with the exact command to type and an example prompt.
- A table that rates all 131 skills and principles for each kind of work, grouped by purpose.
- A glossary for readers who do not write code for a living.

## How the ratings were made

Gemini 4 Neon reviewed each skill set's own files in separate runs. Claude then checked the strongest claims against the skill files and corrected two of them. The flowcharts were drafted by Gemini and Claude from those ratings and checked by a script for valid skill names and complete routes.

The scores are judgements based on the skill instructions, not measured test results. They reflect the versions in the table above, reviewed on 12 December 2026. Skills change often, so check the current versions before you rely on a rating.

## Files

- `index.html` contains the page, its styles and its scripts.
- `data.json` holds the review of every skill.
- `flows.json` holds the six flowcharts.

The page has no build step and no dependencies. To view it locally, serve the folder with any static file server, because the page loads the two JSON files with `fetch`. For example, run `python -m http.server` in the folder and open http://localhost:8000.
