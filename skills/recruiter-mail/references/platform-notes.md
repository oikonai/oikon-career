# Gmail and Calendar actions, and where things live

Career works the same way on every platform. Only the names of the actions and the places to click differ.

## Actions

Use the action that does each job below, as named on this platform.

| Job | Claude (Google's Gmail and Calendar connectors) | Codex or ChatGPT (OpenAI's Gmail and Google Calendar apps) |
|---|---|---|
| Search mail | `search_threads` | the Gmail app's search action |
| Read a thread | `get_thread` | the Gmail app's read-thread action |
| List labels | `list_labels` | the Gmail app's label-list action |
| Search calendar events | `search_events` | the Google Calendar app's event-search action |

If the name differs on this platform, use the action that does the same job. Use only actions that search and read. If an action sends, drafts, labels, archives, deletes, invites or accepts, don't use it.

## Settings for Claude's connectors

- `search_threads`: set `view` to `THREAD_VIEW_MINIMAL` when only the subject and snippet are needed. Use `THREAD_VIEW_METADATA_ONLY` with `pageSize` 3 for a last-contact check. Get 50 a page where the skill says to.
- `get_thread`: read the full thread only when the skill says so.

On other platforms, use the app's equivalent setting for the same thing: subject and snippet only, or the smallest page the app allows.

## Where things live

- **Connect Gmail and Calendar.** Claude: the plugin's Connectors tab, or Claude's connector settings. Codex or ChatGPT: the sign-in prompt when the plugin is first used, or the app's settings.
- **Keep the Career notes block.** Claude: paste it into the instructions of Claude, or of one Claude project, in Claude's settings. Codex or ChatGPT: paste it into the custom or project instructions the app offers.
