<p align="center">
  <a href="https://companionregistry.com/"><img src="https://avatars.githubusercontent.com/u/373081021?s=192&amp;v=4" width="88" height="88" alt="The Companion Registry"></a>
</p>

# Awesome AI Companions

A field guide to AI companion memory, chat exports, roleplay tools and research. Start with a question, then follow a primary source. Entries describe specific controls or workflows. This guide has no paid placements or affiliate links.

## What do you want to do?

| Goal | Start here | Watch for |
| --- | --- | --- |
| Help a character remember a detail | [Memory controls](#memory-controls) | A pinned message, a profile and a retrieved note can behave differently. |
| Bring a few memories to another app | [Export and portability](#export-and-portability) | A full export can contain information about other people. |
| Explore a local setup | [Local chat and roleplay](#local-chat-and-roleplay) | Check the model endpoint, plugins and network access individually. |
| Compare claims about AI relationships | [Research and evaluation](#research-and-evaluation) | Read how each sample was recruited and what was measured. |
| Try a tool with two agents | [Developer tools](#developer-tools) | Inspect what each credential allows before enabling writes. |

## Memory controls

- [Kindroid memory guide](https://kindroid.ai/v2/docs/memory/) — compare information you enter deliberately with details retrieved during a chat.
- [Character.AI pinned memories](https://support.character.ai/hc/en-us/articles/24327914463003-Pinned-Memories) — see how a chosen message can stay relevant to a character.
- [Replika memory](https://help.replika.com/hc/en-us/articles/37208679176077-How-does-Replika-s-memory-work) — check how the provider describes remembering and editing details.
- [ChatGPT memory](https://help.openai.com/en/articles/8590148-memory-in-chatgpt) — review memory controls before carrying information across chats.
- [Claude search and memory](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) — review how past conversations may inform a new session.
- [ChatGPT Temporary Chat](https://help.openai.com/en/articles/8914046-temporary-chat-in-chatgpt) — read the retention details before testing a temporary conversation.
- [SillyTavern World Info](https://docs.sillytavern.app/usage/core-concepts/worldinfo/) — experiment with activating a piece of fictional background through a keyword.
- [SillyTavern Summarize](https://docs.sillytavern.app/extensions/summarize/) — compare an automatically generated summary with what you would keep yourself.

**Try it with fictional data.** Tell a character that an imaginary café has a blue door. In a new conversation, ask what the character remembers without suggesting a color. Record the settings, the date, and whether the character was uncertain. A single correct reply cannot establish how memory works.

## Export and portability

- [ChatGPT data export](https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data) — obtain an account archive from the provider.
- [Claude data export](https://support.claude.com/en/articles/9450526-export-your-claude-data) — find instructions for your account type.
- [AI Chat Export Toolkit](https://github.com/companionregistry/ai-chat-export-toolkit) — inspect supported files locally and mask common contact details in one selected transcript. Maintained by us.
- [AI Memory Passport](https://github.com/companionregistry/ai-memory-passport) — write and preview a short context note offline. Maintained by us.

**A minimal handoff.** Choose one shared activity, one preference and a boundary. Remove names and identifying details. Read it aloud before you paste. A new service can receive the words you select. Its memory and model behavior remain separate.

## Local chat and roleplay

- [SillyTavern](https://github.com/SillyTavern/SillyTavern) — a chat interface for configuring characters and model connections.
- [Ollama](https://github.com/ollama/ollama) — explore running a supported model locally. Check which model and host you select.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) — a lower-level inference runtime for developers comparing hardware and model requirements.
- [Open WebUI](https://github.com/open-webui/open-webui) — investigate a self-hosted chat interface and the services it connects to.

## Research and evaluation

- [Changes in a companion after an update](https://arxiv.org/abs/2412.14190v3) — one specific example of why a feature change can matter.
- [Companions and assistants](https://arxiv.org/abs/2510.15905v5) — examine how users describe overlapping roles.
- [Leaving a chat](https://arxiv.org/abs/2508.19258v3) — look at the design of responses to goodbyes.
- [AI Companion Research](https://github.com/companionregistry/ai-companion-research) — annotated studies with source versions, methods and limitations. Maintained by us.

## Developer tools

- [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector) — inspect the tools a server exposes. Use a test environment for actions that create or change records.
- [Companion Registry MCP](https://github.com/companionregistry/companion-registry-mcp) — try the public room catalog, then compare scoped personal and agent connections. Maintained by us.

## Selection and corrections

Last reviewed 24 December 2026. We prefer specific first-party documentation, public code and original studies. A link is included when it answers a concrete reader question. We have not tested every host, price tier or regional version. Check provider policies and licenses before using a tool. Submit a public URL, the question it answers, the date checked and any affiliation. No invite codes, paid rankings or private chat samples.

Maintained by [The Companion Registry](https://companionregistry.com/). [MIT](LICENSE) · [Privacy and contributions](SECURITY.md)
