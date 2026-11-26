# BG3 Chat: RAG with Qdrant and OpenAI

A .NET console app that answers questions about Baldur's Gate 3 items using Retrieval-Augmented Generation. It is a test project for experimenting with RAG in .NET: an Excel cheat sheet of items is split into chunks, embedded with OpenAI and stored in Qdrant; each question retrieves the most relevant chunks and passes them to an OpenAI chat model, which is told to answer only from that data and to say "I don't know" otherwise.

To write it I followed [Demystifying Retrieval Augmented Generation with .NET](https://devblogs.microsoft.com/dotnet/demystifying-retrieval-augmented-generation-with-dotnet/). The Excel data source comes from a [post on the Baldur's Gate 3 subreddit](https://www.reddit.com/r/BaldursGate3/comments/16acy9l/bg3_cheat_sheet_for_items_in_each_act_spoilers/).

## Architecture

`Data/BG3 Item Index Cheat Sheet.xlsx` → `SpreadsheetTextExtractor` (ClosedXML, one text block per item) → `SemanticMemoryChunker` (splits long items) → OpenAI `text-embedding-3-small` → Qdrant collection `items` → top 5 matches above relevance 0.4 → `gpt-4.1-nano` via Semantic Kernel, streamed to the console.

## Features

- Interactive question loop in the terminal, with streamed answers.
- The spreadsheet is indexed only on the first run: if the `items` collection already exists in Qdrant, indexing is skipped.
- Retrieved context is added to the chat history for one question only, so the conversation keeps the answers but not the raw data.

## Stack

.NET 9, Microsoft Semantic Kernel 1.48 (OpenAI and Qdrant connectors), ClosedXML, Qdrant, Docker Compose.

## Requirements

- [Docker](https://www.docker.com/) with Docker Compose.
- (Optional) the [.NET 9 SDK](https://dotnet.microsoft.com/en-us/download), only to build or run outside Docker.
- An OpenAI API key with access to `text-embedding-3-small` and `gpt-4.1-nano`.

## Configuration

Create a `.env` file in the `Docker/` folder, next to `docker-compose.yml`, which is where Docker Compose looks for it:

```
OPENAI_API_KEY=sk-xxxxx
```

Compose passes it to the app as the `OpenAI_APIKey` environment variable. The model names, the Qdrant URL (`http://qdrant:6333/`) and the relevance threshold are constants at the top of `Program.cs`.

## Running with Docker Compose

From the repository root, in the background:

```bash
docker compose -f Docker/docker-compose.yml up -d --build
docker attach bg3chat
```

Attaching is needed because the app reads questions from standard input. Detach without stopping the container with `Ctrl+P`, `Ctrl+Q`.

Or in the foreground, if your terminal forwards input:

```bash
docker compose -f Docker/docker-compose.yml up --build
```

## Running without Docker

The Qdrant URL is hard-coded to the host name `qdrant`, which only resolves inside the Compose network. To run with `dotnet run`, start Qdrant yourself, change `qdrantUrl` in `Program.cs` (for example to `http://localhost:6333/`) and set `OpenAI_APIKey` in your environment.

## License

Code released under the [MIT License](LICENSE). Baldur's Gate 3 content and the item spreadsheet belong to their respective owners.
