# GhostWriter Skills

Optionale Arbeitsabläufe für [GhostWriter](https://github.com/ploeffler/GhostWriter).

| Skill | Aufgabe |
| --- | --- |
| [GhostWriter](skills/ghostwriter/SKILL.md) | Wiedereinstieg: verweist auf `START.md` im Repository (kein eigener Ablauf) |
| [Buchgedächtnis](skills/ghostwriter-buchgedaechtnis/SKILL.md) | Fakten und Kontinuität im Buch abgleichen |
| [Lektorat](skills/ghostwriter-lektorat/SKILL.md) | Buchtexte prüfen und redaktionell überarbeiten |
| [Gegenlesen](skills/ghostwriter-gegenlesen/SKILL.md) | Bereiche zum Gegenlesen auschecken und die Rückgabe einchecken |
| [Material](skills/ghostwriter-material/SKILL.md) | Fotos, Dokumente und Rückgaben zum Buch einbringen, aufbereiten und markieren |
| [Leserfeedback](skills/ghostwriter-leserfeedback/SKILL.md) | Feedback aus dem gedruckten Buch aufnehmen, die Kennung prüfen und nach Bestätigung ein Issue im Buch-Repo anlegen |
| [Anekdoten](skills/ghostwriter-anekdoten/SKILL.md) | Eigene Erlebnisse festhalten und anonymisiert in Abschnitte einbauen |
| [Figurenbild](skills/ghostwriter-figurenbild/SKILL.md) | Figurenbilder gestalten: Bildstil, Prompt aus dem Profil, Varianten mit Prompt ablegen |
| [Sprachnotiz](skills/ghostwriter-sprachnotiz/SKILL.md) | Gesprochene Notiz als Abschrift ablegen und für das Buch auswerten |
| [Kurz und klar](skills/ghostwriter-kurz-und-klar/SKILL.md) | Antwortstil im Chat: Ergebnis zuerst, wenige Punkte, eine Frage als Auswahl (Einstellung, geplant für GhostWriter 1.6) |
| [YouTube-Upload](skills/youtube-upload/SKILL.md) | Videos wie Buchteaser kostenlos über die YouTube Data API hochladen |

Der frühere Skill `buchteaser` (Pilot zu [GhostWriter #532](https://github.com/ploeffler/GhostWriter/issues/532)) ist im Plugin **Film** aufgegangen: [ghostwriter-plugins, `plugins/film`](https://github.com/ploeffler/ghostwriter-plugins/tree/main/plugins/film) (Befehl „Buchteaser“, Kürzel BT; [Issue #3](https://github.com/ploeffler/ghostwriter-plugins/issues/3)). Das Plugin bringt Anleitung, Skripte (Budget, Wiederaufnahme, Schnittplan, Ruckel-Prüfung) und Vorlagen mit und wird im Buch unter `plugins.film` eingeschaltet.

Die allgemeinen Skills werden hier gepflegt. GhostWriter liefert die sechs allgemeinen Skills (Buchgedächtnis, Lektorat, Gegenlesen, Material, Anekdoten, Figurenbild) als Kopien eines geprüften Quellcommits aus. `ghostwriter-skills.yml` im Hauptrepository hält Commit und SHA-256-Prüfsummen fest; `scripts/sync_skills.py` übernimmt eine bewusst gewählte Version aus einem lokalen Klon. Reguläre GhostWriter-Updates verteilen diese Kopien, ohne zur Laufzeit dieses Repository abrufen zu müssen. Änderungen hier allein aktualisieren vorhandene Bücher nicht.

Projektregeln, persönliche Skills und ausführbare Werkzeuge werden im jeweiligen Buch- oder Programmrepo gelesen. Die Links zur Programmdokumentation führen ins GhostWriter-Hauptrepo.

## Version

Dieses Repository trägt dieselbe Versionsnummer wie GhostWriter. Sie steht in der Datei [`VERSION`](VERSION) (erster Stand: `1.8.0-dev.1`, [GhostWriter #837](https://github.com/ploeffler/GhostWriter/issues/837)).

- **Form:** `X.Y.Z` für eine veröffentlichte Fassung, dazwischen `X.Y.Z-dev.N` für den Stand auf dem Weg zur nächsten Fassung (z. B. `1.8.0-dev.3`).
- **Zähler:** Wer etwas unter `skills/` ändert, erhöht `N` im selben Pull Request, damit zwei verschiedene Stände nie dieselbe Nummer tragen. Beim Veröffentlichen von GhostWriter steht hier `X.Y.Z` ohne `-dev`.
- **Tags:** Die Namen folgen dem Hauptrepository: `v1.8` für `1.8.0`, `v1.8.1` für Patch-Fassungen. Den Tag setzt beim Release der Eigentümer von Hand, nicht automatisch. Release-Kandidaten (`v1.8-rc.N`) werden nur im Hauptrepository getaggt; dieses Repository darf dabei noch `-dev.N` tragen.
- **Bindung:** Gebunden bleibt der Commit in `ghostwriter-skills.yml` des Hauptrepositories; die Version dient der Anzeige und der Prüfung (Kernintegration folgt, [GhostWriter #837](https://github.com/ploeffler/GhostWriter/issues/837)).
- **Plugins** ([ghostwriter-plugins](https://github.com/ploeffler/ghostwriter-plugins)) behalten ihre eigenen Versionen.

[English](README.en.md)

---

Entwickelt mit Unterstützung von Claude (Anthropic)
Entwickelt mit Unterstützung von Codex (OpenAI)
