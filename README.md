# BSD Claude Skills

Claude Code skills voor BSD Advies & Interim.

## Skills

| Skill | Beschrijving |
|-------|-------------|
| `skills/lucidchart/` | Procesflows aanmaken in Lucidchart via MCP — ITSM, SIAM, compliance workflows |
| `skills/skill-creator/` | Nieuwe Claude skills maken, testen en iteratief verbeteren |

## Gebruik in Claude Code

Skills activeer je door ze toe te voegen aan je `~/.claude/settings.json`:

```json
{
  "skills": [
    "/pad/naar/bsd-claude-skills/skills/lucidchart",
    "/pad/naar/bsd-claude-skills/skills/skill-creator"
  ]
}
```

Of via Claude Code zelf: `/skills add /pad/naar/skill`

## Lucidchart skill

Converteert procesbeschrijvingen direct naar Lucidchart swimlane diagrammen via MCP.
Bewezen correct voor ITIL (7 flows) en SIAM (9 flows).

Triggert op: "maak een flowchart", "visualiseer dit proces", "zet om naar Lucidchart diagram"

## Skill Creator

Volledige skill development loop: draft → test → evaluate → iterate → optimize.
Vereist Claude Code voor volledige functionaliteit (subagents, eval viewer, beschrijvingsoptimalisatie).

## Licentie

BSD Advies & Interim intern gebruik.
