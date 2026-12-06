# SMS Sender Demo

A static interface for exploring SMS form state, contacts, message history, and user feedback. This educational demo does **not** send messages: send and schedule controls are disabled, and the repository contains no messaging-provider credentials or delivery requests.

The interface explains that SMS delivery is unavailable in this static version. Actual delivery would require a separately configured, authenticated backend and a compliant SMS provider. Never put provider credentials in browser code or ask users to paste them into the page.

## Run locally

From the repository root, start Python's built-in static server:

```powershell
python -m http.server 8000
```

Open <http://localhost:8000> in a modern browser. Stop the server with `Ctrl+C`.

## Data and dependencies

The page loads Tailwind CSS, Lucide icons, and Tone.js from public CDNs. Contacts, history, and interface preferences are stored in this browser's local storage. Do not enter real recipient information into a public demo.

If delivery is ever added, the backend must enforce authentication, authorization, consent, abuse limits, opt-out handling, and provider requirements. The interface should report delivery only from a verified backend response.

## Prompts

See the project-specific [maintenance prompt](./PROMPT.md) and the separate [Ruger's Prompt Library](https://github.com/RugerDiv/ruger-prompt-library).

## License

Original code and prompt text are MIT-licensed. Third-party dependencies retain their own licenses and terms.
