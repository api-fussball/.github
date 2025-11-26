# api-fussball.de

<div align="center">

**JSON REST-API für fussball.de Daten**

[![Website](https://img.shields.io/badge/Website-www.api--fussball.de-059669?style=for-the-badge)](https://www.api-fussball.de)
[![Dokumentation](https://img.shields.io/badge/Docs-Vollständige_API_Dokumentation-059669?style=for-the-badge)](https://www.api-fussball.de/api-uebersicht)
[![GitHub](https://img.shields.io/badge/GitHub-Issues_&_Support-black?style=for-the-badge&logo=github)](https://github.com/api-fussball/api-dart/issues)

</div>

---

## 🚀 Über das Projekt

**api-fussball.de** ist eine kostenlose REST-API, die Fußballdaten von fussball.de als strukturierte JSON-Antworten bereitstellt. Perfekt für Entwickler, die Spielergebnisse, Tabellen und Vereinsinformationen von deutschen Fußballmannschaften in ihre Anwendungen integrieren möchten.

### ✨ Features

- ⚡ **Echtzeit-Daten** - Aktuelle Spielergebnisse und Tabellenstände
- 🏆 **Vereins-Daten** - Alle Mannschaften eines Vereins auf einen Blick
- 📊 **Ligatabellen** - Aktuelle Platzierungen und Statistiken
- 📅 **Spielpläne** - Kommende und vergangene Spiele
- 🔑 **Kostenlos** - Kostenlose Nutzung mit API-Token
- 📖 **Gut dokumentiert** - Vollständige API-Dokumentation mit Beispielen

## 📚 Schnellstart

### 1. API-Token erstellen

Erstelle deinen kostenlosen API-Token auf [www.api-fussball.de/token](https://www.api-fussball.de/token):

```bash
curl -X POST https://www.api-fussball.de/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"deine@email.de"}'
```

### 2. Erste API-Anfrage

```bash
# Nächste Spiele eines Vereins
curl -G https://www.api-fussball.de/api/club/next_games/{club_id} \
  -H "x-auth-token: dein_token"

# Ligatabelle eines Teams
curl -G https://www.api-fussball.de/api/team/table/{team_id} \
  -H "x-auth-token: dein_token"
```

### 3. Response Beispiel

```json
{
  "success": true,
  "data": [
    {
      "homeTeam": "Borussia Dortmund",
      "awayTeam": "FC Bayern München",
      "homeScore": "",
      "awayScore": "",
      "time": "18:30",
      "date": "Sa, 22.04.23",
      "ageGroup": "Herren",
      "competition": "Bundesliga",
      "status": "angesetzt"
    }
  ]
}
```

## 🎯 Verfügbare Endpoints

### Club (Verein)

| Endpoint | Beschreibung |
|----------|-------------|
| `GET /api/club/{id}` | Liste aller Mannschaften eines Vereins |
| `GET /api/club/info/{id}` | Alle Infos (Mannschaften + Spiele) |
| `GET /api/club/next_games/{id}` | Kommende Spiele aller Mannschaften |
| `GET /api/club/prev_games/{id}` | Vergangene Spiele aller Mannschaften |

### Team (Mannschaft)

| Endpoint | Beschreibung |
|----------|-------------|
| `GET /api/team/{id}` | Alle Infos (Tabelle + Spiele) |
| `GET /api/team/table/{id}` | Aktuelle Ligatabelle |
| `GET /api/team/next_games/{id}` | Kommende Spiele |
| `GET /api/team/prev_games/{id}` | Vergangene Spiele |

**→ [Vollständige API-Dokumentation ansehen](https://www.api-fussball.de/api-uebersicht)**

## 💡 IDs finden

Die benötigten IDs findest du in der URL auf fussball.de:

```
Verein:      https://www.fussball.de/verein/[...]/id/[CLUB_ID]
Mannschaft:  https://www.fussball.de/mannschaft/[...]/team-id/[TEAM_ID]
```

**→ [Detaillierte Anleitung mit Screenshots](https://www.api-fussball.de/fussballdeid)**

## 📦 Unsere Repositories

### [api-dart](https://github.com/api-fussball/api-dart)
**Backend-Implementation in Dart**

Die Hauptanwendung, die fussball.de crawlt und die REST-API bereitstellt.

- Dart/Shelf Framework
- SQLite Datenbank für Token-Verwaltung
- Rate Limiting (30 Requests/Minute)
- Vollständige Test-Abdeckung

### [api-docs](https://github.com/api-fussball/api-docs)
**Dokumentations-Website**

Die vollständige API-Dokumentation als moderne Website.

- Nuxt 3 + Nuxt Content
- Tailwind CSS
- Interaktive Code-Beispiele
- SEO-optimiert

## 🌐 Links

- **🏠 Website:** [www.api-fussball.de](https://www.api-fussball.de)
- **📖 Dokumentation:** [www.api-fussball.de/api-uebersicht](https://www.api-fussball.de/api-uebersicht)
- **🔑 Token erstellen:** [www.api-fussball.de/token](https://www.api-fussball.de/token)
- **🚀 Schnellstart:** [www.api-fussball.de/quickstart](https://www.api-fussball.de/quickstart)
- **❓ Support:** [GitHub Issues](https://github.com/api-fussball/api-dart/issues)

## ⚠️ Wichtige Hinweise

- **Rate Limit:** Maximal 30 Anfragen pro Minute pro Token
- **Caching empfohlen:** Jede Anfrage dauert ca. 0,5 Sekunden
- **Kostenlos:** Die API ist derzeit kostenlos nutzbar
- **Nur Lesezugriff:** api-fussball.de ist ein Crawler - alle Daten stammen von fussball.de

## 🤝 Beitragen

Wir freuen uns über Beiträge!

- **Bug Reports:** [Issues erstellen](https://github.com/api-fussball/api-dart/issues)
- **Feature Requests:** [Issues erstellen](https://github.com/api-fussball/api-dart/issues)
- **Pull Requests:** Bitte Tests hinzufügen und den Linting-Checks folgen

## 📄 Lizenz

Private Project

---

<div align="center">

**Entwickelt mit ⚽ für die Fußball-Community**

[Website](https://www.api-fussball.de) • [Dokumentation](https://www.api-fussball.de/api-uebersicht) • [GitHub](https://github.com/api-fussball)

</div>
