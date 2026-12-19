# transcribe.so for Claude

The transcribe.so plugin for Claude turns YouTube videos, podcast episodes,
media links and local files into speaker-labelled, timestamped transcripts
with chapters, cited Q&A, subtitles and captioned clips.

This branch holds only the Claude plugin, exactly as the Claude plugin
directory reads it. Other agent integrations live on `main`.

## What is inside

- `.mcp.json`: the hosted transcribe.so MCP server at
  `https://transcribe.so/mcp` (streamable HTTP). The plugin installs nothing
  that runs locally: no hooks, no scripts, no package downloads, no telemetry.
- `skills/transcribe-audio`: start a transcription from a link or a local file.
- `skills/get-transcript`: read transcripts, subtitles, timestamps, clips and
  cited Q&A.
- `commands/transcribe.md`: `/transcribe <url-or-file> [what you want back]`.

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
- **Sign-in and credentials.** You sign in to transcribe.so with OAuth in
  your browser. The plugin never reads credentials, keys or tokens from your
  environment or your files.
- **Where data goes.** From Claude, only to transcribe.so
  (`https://transcribe.so/mcp`) and, when you upload a local file, to its
  upload storage. transcribe.so sends a job notice to a `callback_url` web
  address only when you give one.
- **The plugin installs nothing that runs locally:** no hooks, no local
  server, no package downloads, no telemetry.

## What the transcribe.so tools can do

The plugin connects one MCP server, transcribe.so's own
(`https://transcribe.so/mcp`). Its tools act only in the transcribe.so account
you sign in with. Most of them only read your transcripts, folders and
account. In plain words, this is what the others can do.

- **Pay (spend from your account).** `transcribe` starts a transcription and
  `retryTranscription` runs a failed one again. They use your plan's included
  hours or your prepaid transcribe.so balance, and after the included hours
  they use the balance only if you turned on extra usage, within the monthly
  spend limit you set. `renderClip` makes a captioned clip and always uses the
  balance. A low balance is refilled from your card only if you turned on
  auto-recharge. `getQuote` and `getClipQuote` show the length and the amount
  first and charge nothing, and a call that carries `max_charge_usd` is
  refused before any charge when the amount is higher. These three paying
  tools are marked destructive (`destructiveHint`), so Claude apps can ask you
  before each call.
- **Delete.** `deleteTranscription` removes a transcription from your library
  at once, and its transcript, results and stored audio are erased after
  about 7 days. A delete made through Claude cannot be undone.
- **Create and change saved data.** `moveTranscriptionToFolder` moves a
  transcription into or out of a folder. `regeneratePostingChapters` replaces
  a transcription's saved posting chapters. `requestTranslation` adds a
  translation and uses your translation allowance, not your balance, and
  `getTranslation` can finish translating that translation's titles and
  summary. `askTranscription` and `askLibrary` save each question and answer
  and use your daily question allowance. `getQuote` saves the recording as an
  unstarted, unbilled draft, and a paid call refused for funds, hours or your
  spend limit can keep its job the same way so you can finish it on
  transcribe.so. `createUpload` makes an upload link that expires after about
  15 minutes.
- **Send.** `transcribe` and `renderClip` accept an optional `callback_url`,
  and `retryTranscription` reuses the one the job already had. transcribe.so
  then sends a signed notice with the job's id, status, title, length and
  amount to that web address when the job finishes or fails, and a clip's
  notice carries a download link to the clip. Retrying a job that was
  started outside Claude can also notify a webhook set up for it there.
  transcribe.so may
  also email you about a finished, failed or saved job, and message the
  WhatsApp number you connected when a transcription finishes, as your
  notification settings say. No tool messages anyone else.
- **Publish and change access.** No tool publishes or posts anything, shares
  a transcript with other people, pays anyone else or changes who can see
  your recordings or your account. A finished clip comes back as a download
  link that works for one hour for anyone who has it.

## Install and connect

1. Install **transcribe.so** from the plugin directory in Claude, Cowork or
   Claude Code.
2. Connect it once:
   - Claude apps and Cowork: open https://claude.ai/customize/connectors,
     choose transcribe.so and click Connect.
   - Claude Code: run `/mcp`, choose `transcribe-so` and sign in.
3. Ask Claude to transcribe a link, for example:
   `/transcribe https://www.youtube.com/watch?v=...`

Sign-in happens in the browser on transcribe.so (OAuth).

## Troubleshooting

If a tool answers that sign-in is required, sign in again. In Claude Code, run
`/mcp`, choose `transcribe-so` and sign in. In Claude apps and Cowork,
reconnect transcribe.so under Customize, then Connectors.

## Links

- Developer docs: https://transcribe.so/developers/docs
- Support: https://transcribe.so/contact
- Privacy policy: https://transcribe.so/privacy-policy
- Terms of service: https://transcribe.so/terms-of-service

## License

MIT
