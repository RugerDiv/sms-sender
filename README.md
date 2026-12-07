# SMS Sender Demo

A static interface for exploring SMS form state, contacts, message history, and user feedback. This educational demo does **not** send messages: send and schedule controls are disabled, and the repository contains no messaging-provider credentials or delivery requests.

The interface explains that SMS delivery is unavailable in this static version. Actual delivery would require a separately configured, authenticated backend and a compliant SMS provider. Never put provider credentials in browser code or ask users to paste them into the page.

![Quick start: clone or download the project, run a local server, open it in a browser, and pull updates](docs/images/quick-start.svg)

## Clone, run, and update

This is a static browser demo: no package installation or build step is required. Install Git and Python 3 to clone and serve it locally.

On Windows, open PowerShell or the VS Code integrated terminal:

```powershell
git clone https://github.com/RugerDiv/sms-sender.git
cd sms-sender
py -m http.server 8000
```

Open <http://localhost:8000> in a modern browser. In VS Code, use **File > Open Folder** to open `sms-sender`, then **Terminal > New Terminal** to run the command. If `py` is not recognized, use `python -m http.server 8000`. Stop the server with `Ctrl+C`.

On Android with Termux, run:

```sh
pkg update
pkg install git python
git clone https://github.com/RugerDiv/sms-sender.git
cd sms-sender
python -m http.server 8000
```

Open <http://127.0.0.1:8000> in the phone's browser. Stop the server with `Ctrl+C`.

To update a clone, run `git pull origin main` from inside `sms-sender`. A ZIP download is not a Git clone; download and extract the latest ZIP to update it.

## Data and dependencies

The page loads Tailwind CSS, Lucide icons, and Tone.js from public CDNs. Contacts, history, and interface preferences are stored in this browser's local storage. Do not enter real recipient information into a public demo.

If delivery is ever added, the backend must enforce authentication, authorization, consent, abuse limits, opt-out handling, and provider requirements. The interface should report delivery only from a verified backend response.

## Prompts

See the project-specific [maintenance prompt](./PROMPT.md) and the [Prompt Collections index](https://github.com/RugerDiv/prompt-collections).

## License

Original code and prompt text are MIT-licensed. Third-party dependencies retain their own licenses and terms.
