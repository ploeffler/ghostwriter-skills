# GhostWriter Skills

Optional workflows for [GhostWriter](https://github.com/ploeffler/GhostWriter).

| Skill | Task |
| --- | --- |
| [GhostWriter](skills/ghostwriter/SKILL.md) | Re-entry: points to `START.md` in the repository (no flow of its own) |
| [Story memory](skills/ghostwriter-buchgedaechtnis/SKILL.md) | Compare facts and continuity in a book |
| [Editorial review](skills/ghostwriter-lektorat/SKILL.md) | Review and edit book text |
| [Proofreading hand-off](skills/ghostwriter-gegenlesen/SKILL.md) | Check out sections for proofreading and check the returns back in |
| [Material](skills/ghostwriter-material/SKILL.md) | Add photos, documents and returns to the book, prepare and mark them |
| [Reader feedback](skills/ghostwriter-leserfeedback/SKILL.md) | Capture feedback from the printed book, check the code and create an issue in the book repository after confirmation |
| [Anecdotes](skills/ghostwriter-anekdoten/SKILL.md) | Capture personal experiences and build them into sections anonymised |
| [Character image](skills/ghostwriter-figurenbild/SKILL.md) | Design character images: image style, prompt from the profile, variants stored with their prompt |
| [Voice note](skills/ghostwriter-sprachnotiz/SKILL.md) | Store a spoken note as a transcript and evaluate it for the book |
| [Short and clear](skills/ghostwriter-kurz-und-klar/SKILL.md) | Chat answer style: result first, few points, one question as a choice (setting, planned for GhostWriter 1.6) |
| [YouTube upload](skills/youtube-upload/SKILL.md) | Upload videos such as book teasers for free via the YouTube Data API |

The former `buchteaser` skill (pilot for [GhostWriter #532](https://github.com/ploeffler/GhostWriter/issues/532)) has been merged into the **Film** plugin: [ghostwriter-plugins, `plugins/film`](https://github.com/ploeffler/ghostwriter-plugins/tree/main/plugins/film) (command "Book teaser", short BT; [issue #3](https://github.com/ploeffler/ghostwriter-plugins/issues/3)). The plugin brings instructions, scripts (budget, resumption, cut plan, jitter check) and templates, and is enabled in a book under `plugins.film`.

The general skills are maintained here. GhostWriter distributes copies of the six general skills pinned to a reviewed source commit. The main repository records the commit and SHA-256 digests in `ghostwriter-skills.yml`; `scripts/sync_skills.py` imports a deliberately selected version from a local clone. Normal GhostWriter updates distribute these copies without runtime access to this repository. Changes here alone do not update existing books.

Read project rules, personal skills and executable tools from the selected book or program repository. Program documentation links point to the GhostWriter main repository. Personal skills remain in their book repositories.

## Version

This repository carries the same version number as GhostWriter. It is kept in the file [`VERSION`](VERSION) (first state: `1.8.0-dev.1`, [GhostWriter #837](https://github.com/ploeffler/GhostWriter/issues/837)).

- **Form:** `X.Y.Z` for a released version, in between `X.Y.Z-dev.N` for the state on the way to the next version (e.g. `1.8.0-dev.3`).
- **Counter:** Whoever changes something under `skills/` raises `N` in the same pull request, so two different states never carry the same number. When GhostWriter is released, this file reads `X.Y.Z` without `-dev`.
- **Tags:** The names follow the main repository: `v1.8` for `1.8.0`, `v1.8.1` for patch versions. The owner sets the tag by hand at release time, not automatically. Release candidates (`v1.8-rc.N`) are tagged in the main repository only; this repository may still carry `-dev.N` at that point.
- **Binding:** What stays bound is the commit in `ghostwriter-skills.yml` of the main repository; the version is used for display and checks (core integration follows, [GhostWriter #837](https://github.com/ploeffler/GhostWriter/issues/837)).
- **Plugins** ([ghostwriter-plugins](https://github.com/ploeffler/ghostwriter-plugins)) keep their own versions.

[Deutsch](README.md)

---

Developed with support from Claude (Anthropic)
Developed with support from Codex (OpenAI)
