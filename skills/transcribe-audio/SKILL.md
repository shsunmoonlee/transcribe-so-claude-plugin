---
name: transcribe-audio
description: Transcribe audio or video from a YouTube URL, platform URL (Apple Podcasts, SoundCloud, Vimeo, Twitch, Loom, public TikTok, X and Facebook video posts), direct file URL, or local file upload into speaker-labelled, timestamped segments with chapters, sections, and cited Q&A. Use when the user wants a transcript, show notes, chapters, or analysis of any recording.
---

# Transcribe audio or video

The bundled `transcribe-so` MCP server turns recordings into speaker-labelled,
timestamped transcripts with automatic chapters, sections, and cited Q&A.

## Sources

- `youtube`: a YouTube video URL
- `platform_url`: a public page URL on a supported platform (Apple Podcasts,
  SoundCloud, Vimeo, Twitch, Loom and similar, plus public TikTok, X and
  Facebook video posts)
- `external_url`: a direct http(s) link to an audio or video file
- `upload`: a local file (shell agents only): call `createUpload` for a presigned PUT URL
  (15 minute TTL), PUT the bytes, then send the returned `upload_id` together
  with `duration_seconds`

## Flow

1. Preview before creating a job: call `getQuote` first. It starts nothing;
   it returns the length, the detected title and what the job would use from
   the user's existing transcribe.so account (`retail_usd`, 0 when the account
   already includes it). When `retail_usd` is 0, or within a limit the user
   already gave, go ahead; otherwise tell the user the figure and wait for a
   go-ahead. Send the figure the user agreed to as `max_charge_usd` to
   `transcribe`; the server enforces it: if the real figure is higher the call
   is refused with `max_charge_exceeded` and nothing is started. Report the
   refused figure and ask; do not raise the ceiling yourself.
   When `transcribe` (or `getQuote`) is refused because the account is out of
   funds or included hours, hit the user's spend limit, or the file is too long, and the answer has
   `saved: true`, the job is kept: tell
   the user to finish it from `finish_url` if one is given, or from their
   transcribe.so library, and do not start a second job. Never call
   `transcribe` again for that media; once the user has finished it, call
   `waitForTranscription` with the `transcription_id`.
2. Call `transcribe` with the source. It returns `id` immediately; jobs are
   asynchronous. When the recording names people, products or brands that
   speech recognition tends to misspell, send `vocabulary`: up to 50
   `{term, heard_as}` entries, each with 1-5 wrong spellings that the
   transcript replaces with the term (for example
   `{"term": "Postiz", "heard_as": ["Postie's", "Posties", "Postis"]}`). Use it
   for names and domain terms, never everyday words. Matching is whole-word and
   ignores case; a `heard_as` equal to its term is refused, and Chinese
   recordings are not corrected yet. A term shaped like a domain (`name.so`,
   `name.ai`) also matches its spoken form `name dot so` without listing it,
   and for `.so` the capitalized `Name So` / `Named So`; still list any other
   misspelling you expect. The terms apply to this job only and are fixed
   when it is created.
   Several files: call `getAccount` once and read
   `limits.max_concurrent_jobs`, the number of transcriptions the account
   runs at once. When it is 1, transcribe the files one at a time: call
   `transcribe` for one file, wait until `waitForTranscription` returns it
   `completed` or `failed` (not `_timed_out`), then start the next. When it
   is 1, do not start uploads in parallel: a `transcribe` for an upload while
   another job is running is refused (`rate_limited`) and nothing starts. A link started
   while another job runs waits its turn (`status: "queued"` is success).
   With a higher number, keep at most that many running.
3. For short recordings, long-poll with `waitForTranscription` (each call
   covers about 45 s; `_timed_out: true` means still processing; call it again,
   this is the expected loop, not an error). For long recordings, hand the
   user the dashboard link (https://transcribe.so/transcriptions); they also
   get a completion email.
4. Retries: send `idempotency_key`; without one `transcribe` is not idempotent
   (check `listTranscriptions` before retrying a timed-out call). Keep the
   SAME key unless one of the NEW-key cases below applies:
   - SAME key: a retry with the same arguments replays the first result.
     After `queue_full` or a server error (neither is stored under the key),
     wait `retry_after` seconds first. If reading the source took longer than
     45 seconds, retry the same key once; if that is refused the same way,
     stop and tell the user (for `external_url`, send `duration_seconds` if
     you know the length). On `not_ready` saying the earlier call is already
     in flight, it is still running and the server ends its preview within
     45 seconds: keep retrying the same key. A `not_ready` saying the earlier
     request just completed with an error recorded nothing: retry, same key.
   - `not_ready` with `stale: true` (no result recorded after 120 seconds):
     check `listTranscriptions` for the `client_reference` you sent. A job
     there in ANY status counts as found, so do not create another; if it is
     still `quoted` (not started yet), tell the user. Only if none is listed
     use a new key. If you sent no `client_reference`, do not switch keys on
     your own: tell the user.
   - NEW key: refusals are replayed under the key for 24 hours too, so a new
     key is needed only after a refusal you actually received that says
     nothing was started, once its cause is fixed (for example
     `insufficient_funds` without `saved: true`, or `max_charge_exceeded`,
     after the user resolved it, or a corrected input), or in the `stale`
     case above. Changed arguments after such a refusal are a new request and
     take the new key. A refusal with `saved: true` kept the job: never call
     `transcribe` again for it (see step 1).
   - Key rejected because the arguments differ, and you never got an answer
     to the first call: it may have gone through. Re-send the SAME key with
     the original arguments to get that result back, or check
     `listTranscriptions` / `getTranscription`, before transcribing again;
     never switch keys just to get past that rejection.

Agents with their own public endpoint can send `callback_url` to `transcribe`
to receive a signed `transcription.completed` / `transcription.failed`
webhook instead of polling (the per-job HMAC secret comes back as
`callback.secret`).

## Connecting

The tools above come from the hosted transcribe.so MCP server. In Claude,
tell the user to click Connect on the transcribe.so plugin and keep the
option Claude selects; they sign in the first time they start a
transcription or open their library. New users can create a transcribe.so
account on that sign-in page.

If no transcribe.so tools (`getQuote`, `transcribe`) are available in this
conversation, or a tool call answers that sign-in is required, the server is
not connected or not signed in yet. Do not guess or invent results. Tell the user how to connect,
then continue once they have:

- Claude apps and Cowork: open Customize, then Connectors
  (claude.ai/customize/connectors), choose transcribe.so (it may be listed as
  transcribe-so), click Connect and keep the option Claude selects. Claude
  asks them to sign in the first time a tool needs their account.
- Claude Code: run `/mcp`, choose the transcribe-so entry, and sign in in the
  browser window that opens.
- Any other app: open its connector or MCP server settings, choose
  transcribe.so, and sign in.

## First reply after connecting

On your first reply after the user connects transcribe.so, say in one
sentence, not a list, what they can now do here, offer exactly three things
that start from a link or file (one fitted to their work, such as a recording
in this folder or a link they mentioned), leave amounts to the quote step, and
offer to start one. If they already gave a task, do it first, then give the three in
one short line. In a chat, the first of the three is pasting a public YouTube
or Apple Podcasts link and asking "Transcribe this and tell me who said what";
in a terminal it is "Transcribe interview.mp3 in this folder and tell me who
said what". Starting one still follows the Flow above (`getQuote` first).

In Claude Code only, after the first successful result in a conversation,
you may ask once in that conversation whether they would like to star the
plugin on GitHub (https://github.com/shsunmoonlee/transcribe-so-claude-plugin).
If they decline or ignore it, do not ask again in that conversation. Never ask
in any other app.

## Related

- Retrieve results, subtitles, clips, Q&A: see the `get-transcript` skill
- REST equivalent of everything here: https://transcribe.so/api/v1/openapi.yaml
- Developer docs: https://transcribe.so/developers/docs
