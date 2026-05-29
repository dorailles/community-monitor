# Community monitor assistant

A system prompt for an AI assistant that monitors product community forums and converts discussions into structured product insights. Built originally for the New Quizzes product area in the Instructure Community, but adaptable to any product community.

## What it does

Reads community discussions and returns:

- A clear summary of the issue
- Category (bug, usability, feature request, migration pain, docs confusion, support)
- Affected audience (teachers, students, admins, multiple)
- Signal strength (isolated, repeated, high signal)
- A direct link back to the source thread
- A suggested action (monitor, share with design, share with product, share with engineering)

When given multiple posts, it also produces a digest with themes and pattern detection across threads.

## How to use it

1. Open your AI assistant of choice (Claude, ChatGPT, or any tool that supports custom system prompts).
2. Copy the contents of `community_monitor.md` into the system prompt or custom instructions field.
3. Paste community thread URLs or excerpts into the chat. The assistant returns structured summaries in the format defined in the prompt.

## Adapting it to your product

The prompt is written for New Quizzes, but you can swap the product name and community URL near the top of the file. The categories, signal levels, and output format work for most product communities.

## Files

- `community_monitor.md` — the system prompt
- `example_output.md` — a sample digest showing what the assistant returns
- `LICENSE` — MIT

## License

MIT. Use it, fork it, adapt it.
