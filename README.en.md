# GhostWriter Skills

Optional workflows for [GhostWriter](https://github.com/ploeffler/GhostWriter).

| Skill | Task |
| --- | --- |
| [GhostWriter](skills/ghostwriter/SKILL.md) | Re-entry: points to `START.md` in the repository (no flow of its own) |
| [Story memory](skills/ghostwriter-buchgedaechtnis/SKILL.md) | Compare facts and continuity in a book |
| [Editorial review](skills/ghostwriter-lektorat/SKILL.md) | Review and edit book text |
| [Proofreading hand-off](skills/ghostwriter-gegenlesen/SKILL.md) | Check out sections for proofreading and check the returns back in |
| [Material](skills/ghostwriter-material/SKILL.md) | Add photos, documents and returns to the book, prepare and mark them |
| [Anecdotes](skills/ghostwriter-anekdoten/SKILL.md) | Capture personal experiences and build them into sections anonymised |
| [Character image](skills/ghostwriter-figurenbild/SKILL.md) | Design character images: image style, prompt from the profile, variants stored with their prompt |
| [Short and clear](skills/ghostwriter-kurz-und-klar/SKILL.md) | Chat answer style: result first, few points, one question as a choice (setting, planned for GhostWriter 1.6) |

The former `buchteaser` skill (pilot for [GhostWriter #532](https://github.com/ploeffler/GhostWriter/issues/532)) has been merged into the **Film** plugin: [ghostwriter-plugins, `plugins/film`](https://github.com/ploeffler/ghostwriter-plugins/tree/main/plugins/film) (command "Book teaser", short BT; [issue #3](https://github.com/ploeffler/ghostwriter-plugins/issues/3)). The plugin brings instructions, scripts (budget, resumption, cut plan, jitter check) and templates, and is enabled in a book under `plugins.film`.

The general skills are maintained here. GhostWriter distributes copies of the six general skills pinned to a reviewed source commit. The main repository records the commit and SHA-256 digests in `ghostwriter-skills.yml`; `scripts/sync_skills.py` imports a deliberately selected version from a local clone. Normal GhostWriter updates distribute these copies without runtime access to this repository. Changes here alone do not update existing books.

Read project rules, personal skills and executable tools from the selected book or program repository. Program documentation links point to the GhostWriter main repository. Personal skills remain in their book repositories.

[Deutsch](README.md)

---

Developed with support from Claude (Anthropic)
Developed with support from Codex (OpenAI)
