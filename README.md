# Julklappsrim – en Agent Skill för svenska julklappsrim

En [Agent Skill](https://agentskills.io) som får Claude, ChatGPT, Codex, Gemini, Grok, Copilot, Cursor och andra AI-assistenter att skriva julklappsrim på svenska som faktiskt håller: rena rim, jämn takt och ledtrådar som inte avslöjar vad som ligger i paketet.

```
Du:     Julklappsrim till en kaffekvarn åt pappa som är morgontrött

AI:     Klassiskt & klurigt
        Ta denna i din högra hand,
        så blir det hårda fint som sand.
        Ett par varv runt, sen fyll din kopp –
        så är humöret snart på topp.

        Kort & slagkraftigt
        Du vevar runt med denna här –
        sen vet du vad en morgon är.
        …
```

## Vad den gör

Du säger vad klappen är och gärna vem som ska få den. Assistenten svarar direkt med fyra varianter:

| Variant | Längd | Kännetecken |
|---|---|---|
| **Klassiskt & klurigt** | 4 rader | Ledtrådar som kräver lite tankearbete |
| **Kort & slagkraftigt** | 2 rader | Ryms på en etikett |
| **Med glimten i ögat** | 4 rader | Kärleksfull pik om mottagaren eller en ordvits |
| **Dubbelbottnat & extra klurigt** | 4 rader | Passar både klappen och ett villospår, t.ex. kaffekvarn/pepparkvarn |

Innan något visas prövar assistenten varje vers mot en checklista:

- **Avslöjar inte** – föremålet, delar av dess namn och direkta synonymer nämns aldrig.
- **Rena rim** – bedöms efter uttal, inte stavning. *tät/rätt*, *sol/kol* och *ben/igen* godkänns inte.
- **Naturliga ord** – inga nödrim, påhittade ord eller omvänd ordföljd för rimmets skull.
- **Jämn takt** – fyra betoningar per rad, och betoningen ska falla som i vanligt tal.

Rader som inte håller skrivs om i tysthet. Du ser bara det färdiga resultatet, klart att kopiera till etiketten.

## Installation

Skillen följer det öppna formatet [Agent Skills](https://agentskills.io) – en mapp med en `SKILL.md` – och fungerar därför i alla verktyg som stöder formatet. För allt utom skills-CLI och Claude Code-pluginet behöver du först hämta repot:

```bash
git clone https://github.com/mullweisser/julklappsrim-skill.git
```

Mappen som ska installeras är `julklappsrim-skill/skills/julklappsrim`.

### Snabbast: skills-CLI (flera verktyg på en gång)

```bash
npx skills add mullweisser/julklappsrim-skill
```

Kommandot frågar vilka av dina agenter som ska få skillen och lägger den på rätt ställe. Som standard installeras den i det aktuella projektet – lägg till `-g` för att få den i alla projekt, och `-a <agent>` för att välja agent direkt (t.ex. `-a claude-code`).

### Claude Code

Som plugin:

```
/plugin marketplace add mullweisser/julklappsrim-skill
/plugin install julklappsrim@julklappsrim-skill
```

Eller manuellt:

```bash
cp -r julklappsrim-skill/skills/julklappsrim ~/.claude/skills/
```

### Claude-appen (claude.ai, dator och mobil)

1. Packa skill-mappen som en zip-fil:
   ```bash
   cd julklappsrim-skill/skills
   zip -r julklappsrim.zip julklappsrim
   ```
2. Gå till **Customize → Skills**, klicka på **+**, välj **Create skill** och sedan **Upload a skill**, och välj `julklappsrim.zip`.

Zip-filen ska innehålla mappen `julklappsrim/` med `SKILL.md` i – en zip med `SKILL.md` direkt i roten känns inte igen. Skills kräver att kodkörning och filskapande är påslaget under **Settings → Capabilities**.

### ChatGPT

1. Packa skill-mappen som en zip-fil på samma sätt som för Claude-appen ovan.
2. Gå till **Skills → Create → Upload from your computer** och välj `julklappsrim.zip`.

ChatGPT skannar skillen innan den blir tillgänglig. Skills finns inte i alla abonnemang, och personliga skills synkas inte automatiskt mellan skrivbordsappen och webb/mobil – lägg till den på båda ställena om du vill ha den överallt.

### Andra verktyg med stöd för Agent Skills

Kopiera mappen `skills/julklappsrim` till verktygets skill-katalog:

| Verktyg | För alla projekt | För ett projekt |
|---|---|---|
| OpenAI Codex | `~/.agents/skills/` | `.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` | `.gemini/skills/` |
| Grok Build | `~/.grok/skills/` | `.grok/skills/` |
| GitHub Copilot | `~/.copilot/skills/` (bara CLI och coding agent) | `.github/skills/` |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` |
| OpenCode | `~/.config/opencode/skills/` | `.opencode/skills/` |
| Övriga | – | `.agents/skills/` |

Exempel:

```bash
mkdir -p ~/.gemini/skills
cp -r julklappsrim-skill/skills/julklappsrim ~/.gemini/skills/
```

Sökvägarna är hämtade ur respektive verktygs dokumentation i december 2026, men de ändras ibland mellan versioner – dyker skillen inte upp, titta i verktygets dokumentation om skills. Flera av verktygen (bl.a. Copilot, OpenCode och Grok Build) läser också `.claude/skills/` eller `.agents/skills/`, så en installation för Claude Code kan räcka.

### Chattappar och modeller utan stöd för skills

Gäller till exempel Gemini-appen, Grok-appen, lokala modeller och ChatGPT-abonnemang utan skills. Skillen är vanlig text och går att använda som instruktion i vilken språkmodell som helst:

- **Custom GPT, Gem eller projekt (ChatGPT, Gemini, Grok, Claude):** klistra in innehållet i `SKILL.md` (allt under raden `---`) som instruktioner, och ladda upp `references/rimguide.md` och `references/exempel.md` som kunskapsfiler.
- **Enstaka chatt:** klistra in `SKILL.md` i början av samtalet och skriv sedan vad klappen är.
- **API eller lokal modell:** använd `SKILL.md` som systemprompt. Lägg gärna till `rimguide.md` sist i prompten, eftersom modellen inte kan öppna filen själv.

Resultatet beror på modellen. Svenskt uttal och takt är svårt, så en starkare modell ger märkbart renare rim.

## Användning

Skillen aktiveras av sig själv när du ber om julklappsrim, paketrim, klapprim eller en vers till en julklapp. I Claude Code kan du också anropa den direkt med `/julklappsrim`; flera andra verktyg har motsvarande kommandon.

Exempel på vad du kan skriva:

- `Julklappsrim till en kaffekvarn åt pappa som är morgontrött`
- `Rim till raggsockor`
- `Ett kort rim till en pannlampa åt Erik som springer på kvällarna`
- `Tre klappar: en termos till mormor, hörlurar till Saga och en kokbok till Ali`
- `Gör den andra varianten lite roligare`
- `Kan du fixa mitt eget rim? …`

### Så får du bäst rim

| Berätta | Varför |
|---|---|
| **Vad klappen är** – gärna färg, material, märkesdetaljer | Ger fler ledtrådar att bygga på |
| **Vem som ska få den** och en vana eller egenhet | Gör "Med glimten i ögat" personlig |
| **Ton** – snällt, busigt, till barn | Styr hur svårt och hur retsamt det blir |
| **Form** – antal, längd, bara en variant | Annars får du fyra varianter |

Saknas något viktigt får du rimmen ändå, följt av *en* kort fråga som kan göra dem vassare.

Den dubbelbottnade versen följs av en rad i stil med *Villospår: pepparkvarn* så att du vet vad gästerna förväntas gissa. Den raden hör inte till rimmet.

## Innehåll

```
.
├── .claude-plugin/
│   ├── plugin.json          # Plugin-manifest för Claude Code
│   └── marketplace.json     # Gör repot installerbart via /plugin marketplace add
├── skills/
│   └── julklappsrim/
│       ├── SKILL.md         # Arbetsflöde, varianter, checklista, utdataformat, exempel
│       └── references/
│           ├── rimguide.md  # Uttalsfällor, takt, ledtrådstekniker och rimbank
│           └── exempel.md   # Fler genomarbetade exempel
└── README.md
```

`SKILL.md` läses in varje gång skillen används. Filerna i `references/` läses bara vid behov, till exempel när ett rimpar är osäkert.

## Anpassa

Skillen är vanlig Markdown och lätt att ändra efter egen smak:

- **Andra varianter eller annat antal** – ändra tabellen under "Varianter" i `SKILL.md`.
- **Annan ton** – justera avsnittet "Ton och tradition", t.ex. om släkten tål hårdare pikar.
- **Fler rimord** – fyll på rimbanken i `references/rimguide.md`.
- **Egna exempel** – lägg till i `references/exempel.md`. Exemplen styr stilen mer än något annat, så lägg bara in verser som själva klarar checklistan.

## Bidra

Förslag och rättelser tas tacksamt emot via issues eller pull requests. Det mest värdefulla är konkreta fall där skillen släppt igenom ett dåligt rim: skicka med indata, den felaktiga versen och vad som är fel med den.
