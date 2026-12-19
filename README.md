# transcribe.so for Claude

The transcribe.so plugin for Claude turns YouTube videos, podcast episodes,
media links and local files into speaker-labelled, timestamped transcripts
with chapters, cited Q&A, subtitles and captioned clips.

This branch holds only the Claude plugin, exactly as the Claude plugin
directory reads it. Other agent integrations live on `main`.

## What is inside

- `.mcp.json`: the hosted transcribe.so MCP server at
  `https://transcribe.so/mcp` (streamable HTTP). Nothing runs locally: no
  hooks, no scripts, no package downloads.
- `skills/transcribe-audio`: start a transcription from a link or a local file.
- `skills/get-transcript`: read transcripts, subtitles, timestamps, clips and
  cited Q&A.
- `commands/transcribe.md`: `/transcribe <url-or-file> [what you want back]`.
- `.claude-plugin/icon.png`: the listing icon.

## What it runs and sends

- **One remote MCP server**, `https://transcribe.so/mcp` over HTTPS. Claude
  sends it the links, questions and transcript ids you give it, and it returns
  transcripts, chapters, answers, subtitle files and clip links.
- **Another AI model writes the answers.** Summaries, chapters and the cited
  Q&A answers are written by AI language models that transcribe.so runs, on
  servers it operates or through providers it contracts, not by Claude.
  Transcripts and speaker labels come from transcribe.so's speech models.
  Claude shows you those results.
- **Local files, Claude Code only, when you ask for one:** Claude uploads the
  file over HTTPS to a short-lived upload link from transcribe.so's file
  storage. The chat apps never upload files.
- **Nothing runs locally:** no hooks, no local server, no package downloads.

## What the transcribe.so tools can do

The plugin connects one MCP server, transcribe.so's own
(`https://transcribe.so/mcp`). Its tools act only in the transcribe.so account
you sign in with. Most of them only read your transcripts, folders and
account. In plain words, this is what the others can do.

- **Pay (spend from your account).** `transcribe` starts a transcription,
  `retryTranscription` runs a failed one again and `renderClip` makes a
  captioned clip. They use your plan's included hours or your prepaid
  transcribe.so balance, as your billing settings allow. Extra usage after
  the included hours is used only if you turned it on, within the monthly
  spend limit you set, and a low balance is refilled from your card only if
  you turned on auto-recharge. `getQuote` and `getClipQuote` show the length
  and the amount first and charge nothing, and a call that carries
  `max_charge_usd` is refused before any charge when the amount is higher.
  These three tools are marked destructive (`destructiveHint`), so Claude
  apps can ask you before each call.
- **Delete.** `deleteTranscription` removes a transcription from your library
  at once, and its transcript, results and stored audio are erased after
  about 7 days. A delete made through Claude cannot be undone.
- **Create and change saved data.** `moveTranscriptionToFolder` moves a
  transcription into or out of a folder. `regeneratePostingChapters` replaces
  a transcription's saved posting chapters. `requestTranslation` adds a
  translation and uses your translation allowance, not your balance.
  `askTranscription` and `askLibrary` save each question and answer and use
  your daily question allowance. `getQuote` saves an unstarted draft and
  `createUpload` makes an upload link, and both expire on their own.
- **Send.** `transcribe` and `renderClip` accept an optional `callback_url`.
  When one is given, transcribe.so sends a signed notice to that web address
  when the job finishes or fails, and a clip's notice carries a download link
  to the clip. When a transcription finishes or fails, transcribe.so may also
  email you, or message the WhatsApp number you connected, as your
  notification settings say. No tool messages anyone else.
- **Publish and change access.** No tool publishes or posts anything, shares
  a transcript with other people, pays anyone else or changes who can see
  your recordings or your account. A finished clip comes back as a download
  link that works for one hour for anyone who has it.

## Install and connect

1. Install **transcribe.so** from the plugin directory in Claude, Cowork or
   Claude Code. In Claude Code you can also install it from this repository's
   marketplace, which installs the version on `main`:

   ```
   /plugin marketplace add shsunmoonlee/transcribe-so-claude-plugin
   /plugin install transcribe-so@transcribe-agent
   ```
2. Connect it once:
   - Claude apps and Cowork: open https://claude.ai/customize/connectors,
     choose transcribe.so and click Connect.
   - Claude Code: run `/mcp`, choose `transcribe-so` and sign in.
3. Ask Claude to transcribe a link, for example:
   `/transcribe https://www.youtube.com/watch?v=...`

Sign-in happens in the browser on transcribe.so (OAuth).

## Links

- Developer docs: https://transcribe.so/developers/docs
- Support: https://transcribe.so/contact
- Privacy policy: https://transcribe.so/privacy-policy
- Terms of service: https://transcribe.so/terms-of-service

## License

MIT
