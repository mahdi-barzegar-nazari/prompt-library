# Platform Guide

Where to put a prompt, and what to watch for. Checked against vendor help pages and public reports on 2026-12-30. Products change often, so confirm in the app.

## Recommended places

| Platform | Where | Notes |
| :--- | :--- | :--- |
| Claude | A Project's instructions | One project per prompt keeps behavior clean. |
| ChatGPT | A Project's instructions | OpenAI publishes no character limit for this field. Project instructions override your global custom instructions inside that project. |
| Gemini | A Skill (Customize, Skills, Create, Create manually) | See the note below. |
| API | System message (or developer message on models that use that name) | Keep the prompt at the start of the request so it stays stable and cache-friendly. |

## What changed in December 2026

- **ChatGPT custom GPTs are retired** (standard date 11 December 2026; some business workspaces have until 28 February 2027). Use a Project. See the [retirement FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq).
- **Gemini Gems are replaced by Skills** (removed from personal accounts on 17 December 2026; work and school accounts move in 2027). See [About the transition](https://support.google.com/gemini/answer/18560919).

## Gemini Skills

- A skill needs a name and a description. Describe narrowly when to use it, for example "Only when I ask for a coding coach".
- Gemini can apply a skill on its own and combine several in one chat. These prompts are full personas, so call one with `/` plus its name, use one per chat, and disable it when you do not want it.
- Skills are currently for signed-in adults with personal accounts. Otherwise use the fallback below.

## Fallback for any chat

Paste the prompt as your first message, preceded by one line: "Follow these instructions for this whole conversation." This is less durable than saved instructions, because it can fall out of a long context.

## Why not ChatGPT Custom Instructions

Custom Instructions apply to all conversations, so a coach persona leaks into unrelated chats. They are also small: [1,500 characters on Free and Go, 5,000 on paid plans](https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions). Some prompts here do not fit.

## Tips

- **One prompt per assistant.** Two prompts in the same place will conflict.
- **Memory.** If the app has memory or past-chat search turned on, a coach may use details from other chats. Turn it off for a clean session.
- **Language.** Write in Persian or English. The prompts follow your language, and code and standard technical terms stay in English.
- **Length and layout.** Models differ. If replies are too long, too short, or too heavily formatted, add one line at the end, such as "Keep replies under 120 words" or "Use short paragraphs, not tables".
- **Reasoning settings.** Start with the default.
- **Editing.** Keep local edits small and re-run the [smoke tests](../tests/smoke-tests.md) after changing a prompt.
