# Politieke club MCP

An MCP server with facts about Dutch politics, each with a link to its source. It is part of [politieke.club](https://politieke.club/).

**Address:** `https://politieke.club/mcp`

It is hosted, free and read-only. You need no account and no API key. Tool names and answers are in Dutch.

## What it knows

- The provincial elections of 17 March 2027: the dates, how to vote, and which election programmes are available per province.
- Literal quotes from election programmes, with the page number.
- The full text of those programmes: search for words, read a page, or check whether a quote is really in there.
- Motions, amendments, bills, questions and letters in the Tweede Kamer (the lower house), with how each parliamentary group voted.
- Seats, members and finances of the parties and groups in the Tweede Kamer.

## Connect

**Claude:** open [Politieke club in the Claude directory](https://claude.ai/directory/connectors/politieke-club) and select "Connect to Claude" or "Add".

**ChatGPT and other assistants on the web:** follow the steps on [politieke.club/mcp](https://politieke.club/mcp) (in Dutch).

**Claude Code**

```bash
claude mcp add --transport http politieke-club https://politieke.club/mcp
```

**Cursor:** add this to `.cursor/mcp.json` in your project, or to `~/.cursor/mcp.json` for all projects.

```json
{
  "mcpServers": {
    "politieke-club": { "url": "https://politieke.club/mcp" }
  }
}
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/simonvreeman/politieke-club-mcp
```

**Another client:** use the address above with the transport Streamable HTTP and no authentication.

## Questions to try

- "Wat willen partijen in Noord-Holland met woningbouw?" (What do parties in Noord-Holland want to do about housing?)
- "Ik ben mijn stempas kwijt. Wat nu?" (I lost my voting pass. What now?)
- "Welke moties over stikstof zijn aangenomen, en wie stemde tegen?" (Which motions on nitrogen were passed, and who voted against?)
- "Staat deze zin echt in het programma van D66?" (Is this sentence really in the D66 programme?)

## Tools

| Tool | What it gives |
| --- | --- |
| `provinciale_staten` | The provincial elections of 2027: dates, and the programmes per province |
| `citaten_provinciale_staten` | Literal quotes from provincial programmes, per subject |
| `stemmen_provinciale_staten` | How to vote in the provincial elections |
| `citaten_tweede_kamer` | Literal quotes from the programmes for the Tweede Kamer of 2025 |
| `zoek_in_programmas` | Word search in the full text of the programmes |
| `lees_pagina` | The text of one page of a programme |
| `controleer_citaat` | Checks whether a quote is literally in a programme, and on which page |
| `beleid_tweede_kamer` | Proposals and votes in the Tweede Kamer, per subject |
| `partijen` | Seats, members and finances per party |

## Check the answer

The server gives facts, but your assistant writes the answer and can make mistakes. Open the link to the source. AI chose the quotes, and a program checked that each one is literally in the PDF. For the provincial programmes, nobody has reviewed that choice.

The server gives no voting advice and no scores.

## Privacy

The server does not keep your questions. It counts which tool was used and by which assistant, and keeps that for 3 months. The technical log keeps the IP address of a request for at most 7 days. The full text is under "Privacy" on [politieke.club/mcp](https://politieke.club/mcp).

## Contact

Found a mistake, or need help? Mail [info@politieke.club](mailto:info@politieke.club).

## About this repository

This repository only has the documentation and the settings to connect. The code of the server is not public. The [MIT licence](LICENSE) covers the files in this repository, not the election programmes: those belong to the parties.
