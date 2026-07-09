# AgentCoop

En macOS-app för att köra flera AI-kodagenter parallellt — Claude Code, Codex,
Antigravity med flera — i terminaler, organiserade per projekt. Ett nav för hela
ditt agent-drivna arbetssätt.

## Vad appen är

AgentCoop samlar dina AI-kodagenter på ett ställe. Varje projekt får sina egna
terminalsessioner, och du startar en agent i en session med ett klick. Inbyggda
förval:

- **Claude Code** — Anthropics agent mot molnet
- **Claude (lokal)** — Claude körd mot en lokal modell via LM Studio
  (OpenAI-kompatibel endpoint), så att inget lämnar din dator
- **Codex** — OpenAIs kodagent
- **Antigravity**
- **Terminal** — en vanlig shell-session när du bara vill in i mappen

Sessioner och layout sparas mellan körningar, och Claudes sessions-id fångas
automatiskt så att du kan återuppta (`--resume`) där du släppte.

## Så här är appen tänkt att användas

AgentCoop följer samma arbetssätt som våra övriga appar: **en parent-mapp som
innehåller många projektmappar**, där varje projekt lever i sin egen mapp. Du
pekar ut din parent-mapp en gång, och alla undermappar dyker upp som projekt i
**nav-panelen** till vänster.

Därifrån kör du agenter direkt mot projektmapparna — flera projekt och flera
sessioner samtidigt. Det är just den poängen appen är byggd kring: att kunna
jobba agent-drivet i många projekt parallellt, utan att jonglera terminalflikar
för hand. Eftersom projekten bara är vanliga mappar arbetar agenterna mot exakt
samma filer som du själv.

## Ladda ner

Hämta senaste versionen under [**Releases**](../../releases/latest) →
`AgentCoop_<version>_universal.dmg` (funkar på både Apple Silicon och Intel).

## Installera

1. Öppna `.dmg`:en och dra **AgentCoop** till Program-mappen.
2. Första gången: **högerklicka** på appen → **Öppna** (appen är signerad med
   ett eget certifikat, inte via Apple, så ett vanligt dubbelklick blockeras av
   macOS Gatekeeper).

## Krav

- macOS 12 eller senare
- De agent-CLI:er du vill använda måste vara installerade och nåbara på PATH —
  t.ex. `claude` (Claude Code), `codex`, `agy` (Antigravity). Appen säger till
  om en vald CLI saknas.
- [LM Studio](https://lmstudio.ai) om du vill köra Claude mot en lokal modell
  (konfigureras i appens Inställningar; standard `http://localhost:1234/v1`).

## Uppdateringar

Appen uppdaterar sig själv automatiskt — den hämtar nya versioner härifrån och
visar en banner när något nytt finns. Du behöver normalt bara ladda ner `.dmg`
en gång.

## Om filerna i varje release

- `*.dmg` — det här är installeraren du vill ha.
- `*.app.tar.gz`, `*.sig`, `latest.json` — maskineri för auto-uppdateraren.
  Du behöver inte röra dem.

> Appens källkod är privat. Det här repot är bara distributionskanal för
> färdiga byggen.
