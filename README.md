# Natya | Film shoot call sheet

[Live app on GitHub Pages](https://abhinavsureshav.github.io/Natya---for-pauly-jr-pictures/) · [Explore the Avengers demo](https://abhinavsureshav.github.io/Natya---for-pauly-jr-pictures/#avengers-cast) · [Download source](https://github.com/Abhinavsureshav/Natya---for-pauly-jr-pictures/raw/refs/heads/main/Natya-source.zip) · [Run locally](#run-and-test)

Natya puts crew calls, cast arrivals and scenes on one phone-friendly timeline. A performer called at 5:45 AM can see their arrival before the 6:00 AM crew call, even if the scene was entered first. No account is required.

## Five views of a shoot day

| Start a production or reopen a draft | Set the shoot date, location and general call |
| --- | --- |
| ![Natya home with three ways to start](01-home.jpg) | ![Before the Rain shoot details in Palakkad](02-editor.jpg) |
| **Paste scenes and review the detected rows** | **Check the time order, share or download a PDF** |
| ![Preview of three parsed scenes](03-import.jpg) | ![Crew, performers and scenes in chronological order](04-schedule.jpg) |

**Find a performer.** Search the Avengers sample by name or narrow the roster to one scene. The sample schedule is fictional.

![Avengers demo cast with portraits and scene filters](05-cast.jpg)

## Make your own version

Choose **Edit a copy of the demo** on the homepage or in the Avengers roster. Each copy opens in a new local draft with 12 scenes and 41 scheduled performers. **Add from unlisted cast** moves another performer into the schedule. The original demo stays unchanged.

For a blank sheet, choose **Create Call Sheet**, then **Add Scene**. Expand **Assign cast** and choose **Add cast to this scene**. Enter a name, character and call time, upload a portrait, then use **Edit Dialogues** to assign lines. **Preview cast grid** shows the searchable roster. Use **← Editor** to go back.

## Try it without signing in

1. Choose **Create Call Sheet** on the homepage. **Open Saved Sheet** reopens a single draft or lists multiple drafts from this browser. **Explore Demo** opens the Avengers sample. Enter the date, location and general call. A production title is optional.
2. Add scenes by number, time and description. Add each actor's name, character and call time. The editor automatically saves changes in this browser. Use the draft menu to switch productions.
3. Select **Call Sheet** to see crew, cast and scenes together in chronological order. A cast call at 05:45 appears before a general call at 06:00. Use Next day for scenes after midnight.
4. Copy the share link or use **Download PDF**. Open the link in a fresh browser to see the recipient view. Anyone with the link can read the schedule and script. Uploaded photos are omitted. Send a new link after edits. For long scripts use PDF to avoid messaging app URL limits.

**Open call sheet** resumes the current draft or opens a demo on first visit. **Choose character** is an optional filter for artist calls and rehearsal. It does not verify identity. The demo contains illustrative rehearsal content. Browser voice playback is available without API keys. Keep acting notes separate from dialogue.

## Paste a scene list

Under Scenes, choose **Paste List** and try these lines.

```text
Scene 10: Meera opens the letter (11:15 AM)
14 - The final train @ 14:30
```

A local parser previews the rows immediately. For less structured notes, expand **AI scene import** and enter a Gemini API key. Preview with Gemini sends only the pasted material and extraction instructions to Google using that key. The app clears the input after the request. Review the result before importing and complete any missing fields. No key is bundled. AI suggestions can contain mistakes.

## Run and test

Download [Natya-source.zip](Natya-source.zip) and extract it. Open a terminal in the extracted folder containing `package.json`. Use Node.js 24 and npm.

The [Pages workflow](.github/workflows/static.yml) extracts the archive, runs the 64 tests and publishes the contents of `client/`. To work directly from the repository, extract the archive at the root. The workflow uses the unpacked files when it finds `package.json`.

```sh
npm ci
npm run dev
```

Use `npm test` for Vitest and `npm run build` for the production build. Serve `client/` for a static preview. The hosted voice endpoint uses the separate Worker bundle in `dist/server/`. No backend is required for scheduling.

## Code walkthrough

- `src/App.tsx` handles navigation, draft storage, undo and shared links.
- `src/components/EditorView.tsx` edits the shoot, scenes and cast. `ScenePastePanel.tsx` previews imports.
- `src/lib/sceneParser.ts` and `src/lib/sceneAI.ts` handle local parsing and optional AI extraction.
- `src/lib/callSheet.ts` combines and sorts events. `src/components/CallSheetView.tsx` renders them and exports scene and schedule PDFs.
- `src/lib/shareCodec.ts` encodes snapshots. `src/lib/readLite.ts` preserves older Lite links and drafts.
- `src/lib/__tests__/` covers scheduling, sharing, practice scenes, migration and model response validation.

## Development notes

ChatGPT and Codex helped adapt an existing Natya project, write React and TypeScript changes, add import validation, and test the browser workflow. One AI-assisted fix prevents new scenes from reusing an existing number after a deletion. The Gemini preview was tested with a simulated response.

The core flow leaves out authentication, server storage and live collaboration. Rehearsal and character tools remain optional. The next improvement would be a schedule-only sharing mode that omits scripts and keeps links short.

## Endgame and rehearsal

[Open the 12-scene sample](https://abhinavsureshav.github.io/Natya---for-pauly-jr-pictures/#avengers). These scenes are for rehearsal. Select a scene to filter cast, schedule and PDF. Use **All scenes** to restore the full list. Share links contain the entire sheet.

## Voice

Choose a scene, open the rehearsal studio, then play a line or check several to hear them in script order. The single Play button uses Sarvam Bulbul v3 on the [Worker-hosted version](https://natya-lite-call-sheet.builtcoyote8.chatgpt.site/). Select lines with the checkboxes or leave them unchecked to play all visible lines. Only uncached lines are sent after confirmation. Matching WAVs are reused from browser storage until cleared or evicted. Browser voice remains available in Playback settings. Speaker names and acting notes are excluded from the spoken text. Ask Natya can answer questions locally about a character’s schedule.

GitHub Pages serves the static app. Use Browser voice in Playback settings there. Server speech requires a separate deployment. The hosted Worker needs a server secret named `SARVAM_API_KEY` and a D1 binding named `DB` with the included migration. No key is needed for tests. Do not add credentials to Vite variables. Each attempted synthesis reserves one request and its UTF-16 character count before the provider call. The shared limits are 500 characters per request, 30 requests or 3,000 characters per UTC day, and 30,000 characters total. Failed attempts still count. The database stores aggregate counts only.

Cast portrait credits are included in `PORTRAITS.md` inside the source archive.
