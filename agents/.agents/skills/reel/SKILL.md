---
name: reel
description: Make a short product video (Reel, TikTok, Short, or a website demo) of a real web app with reelcast. Use when the user asks for a product demo video, an ad video of their app, a 9:16 or vertical video, a Reel, a walkthrough or a launch clip. Prefer this over recording the screen yourself.
allowed-tools: Bash(reelcast:*)
---

# reel

You take a brief, explore the app, write a script the user approves, then voice, rehearse, shoot and render it. Every stage has one job and can be repeated:

- **Explore** is for learning how the app works. Mistakes are fine; everything is logged.
- **The script** is where every decision about what is said and done is made. The user reviews it. Nothing is spoken or recorded before they approve.
- **Voice, rehearse, shoot** run the script as written.
- **Compose and render** draw the camera, pointer, captions, hook and endcard. Changing how those look never needs a new shoot.

Read [directing.md](directing.md) before you write a script.

## 0. Get ready

```bash
reelcast init
```

It says whether the browser is ready and which voice is set up. If the browser is missing, run `reelcast setup`. The voice is one of:

- `recorded`: the user reads the lines themselves. You give them the line sheet; they drop audio files in a folder.
- `elevenlabs`: needs a key. If there is none, ask the user once and keep working. Pipe it in so it stays off the command line: `printf %s '<key>' | reelcast key elevenlabs`.
- `none`: no voice; captions and pacing come from the written lines.

The app should run against a local seed with realistic fake data, not production. If it needs a sign-in, ask the user to run `reelcast login <id> <address>` once (it opens a window; the session is kept), and write passwords in steps only as `${ENV_NAME}`.

## 1. The brief

Get from the user, or from what they already said: what to show, what the video should achieve, the audience, the platform, the length, the language (de or en), the tone, the points it must make, and the call to action. Ask only for what is missing and matters.

```bash
reelcast new "Create a recurring invoice" --goal "Show it takes 20 seconds" --audience "small agencies" \
  --platform reels --seconds 20 --language en --tone casual \
  --message "Fewer steps than Bexio" --message "Recurring invoices send themselves" \
  --cta "14 days free, no credit card"        # add --mobile for a phone recording
```

It prints the video's **id** (six characters). Every command from here on takes that id. Everything for the video lives in `~/.reel/videos/<id>/`. `reelcast videos` lists them.

## 2. Explore

```bash
reelcast explore <id> http://localhost:3000    # opens the app in a background browser and shows the screen
reelcast look <id>                             # accessibility tree with refs, and a screenshot with the refs drawn on
reelcast click <id> @e12                       # --double, --right, --with Shift, --at 0.9,0.5
reelcast fill <id> @e7 "Acme Corp"             # replaces what is in the field
reelcast select <id> @e9 "Pro"                 # an option of a native <select>
reelcast type <id> "@Sam"                      # types where the caret is
reelcast press <id> Enter                      # a key or combination, like Meta+K
reelcast hover <id> @e4 --for 2
reelcast drag <id> @e20 @e31
reelcast scroll <id> down --in @e27 --by 800
reelcast upload <id> invoice.pdf @e15
reelcast visit <id> /settings
reelcast wait <id> "Invoice sent"              # or: wait <id> "Loading" --gone, or: wait <id> 1.5
reelcast back <id>                             # marks the last step undone and returns to the screen before it
reelcast end <id>                              # closes the browser; the log is kept
```

- Name elements by the ref `look` shows (`@e12`), or by a point on its screenshot (`640,320`). Refs of things that did not change stay valid after an action; when the page changes, `look` again.
- Actions print their step number, not the screen. `look` to see what happened. Open the screenshot when the tree does not explain the screen.
- Every action is appended to `~/.reel/videos/<id>/explore/log.json` with its element pinned several ways, so a later run presses the same one. You may add `"note"` to an entry and edit the top-level `"notes"`: write down what you learn (which control is the real one, what is slow, what changes between runs).
- On a phone recording, clicks are taps.

## 3. Write the script

```bash
reelcast script <id> --scaffold     # writes script.json from the brief and the log
```

Then edit `~/.reel/videos/<id>/script.json`:

- Keep the steps that make the film, in order. Drop wrong turns. Leave each step's pinned element as it is. Give steps short, meaningful ids.
- Write the `hook`, the spoken lines (`say`) and the word each action lands on (`on`), the `endcard`, and where needed `camera` and `highlight`. See [directing.md](directing.md).
- Fill `notes`: one entry for **every** messaging point of the brief, with `placed` (a step id, `"hook"`, `"endcard"`, or `null` if you left it out) and `why`. Use the brief's wording for `point`.
- End on the result: the screen that proves it worked.

```json
{
  "meta": { "goal": "…", "audience": "…", "platform": "reels", "language": "en", "targetSeconds": 20, "tone": "casual" },
  "app": "http://localhost:3000",
  "mode": "desktop",
  "hook": { "text": "A recurring invoice in 20 seconds", "seconds": 2.5 },
  "steps": [
    { "id": "new", "click": { … }, "say": "Let's create a new invoice. First pick the client,", "on": "invoice", "camera": "full" },
    { "id": "client", "select": { … }, "option": "Bergmann Umzüge AG", "on": "client" },
    { "id": "send", "click": { … }, "say": "And now just send it.", "on": "send" },
    { "id": "done", "wait": { "text": "Invoice sent" }, "camera": "full" }
  ],
  "ending": { "hold": 1.5 },
  "endcard": { "text": "14 days free", "sub": "No credit card", "button": "Try it" },
  "notes": [ { "point": "Fewer steps than Bexio", "placed": "send", "why": "…", "unverified": true } ]
}
```

A step you write by hand names its element as `{ "role": "button", "name": "Save" }`, `{ "label": "Email" }`, `{ "text": "Save" }`, `{ "testId": "save" }` or `{ "css": "#save" }`. Prefer exploring it and copying it from the log.

### Messaging rules

- A claim about a competitor must be factual and checkable. If the brief asserts something you cannot verify, keep it as the user wrote it, set `"unverified": true` on its note, and tell the user.
- Never invent testimonials, customer names, numbers or awards.
- If the platform or the user requires it, set `"disclosure": { "aiGenerated": true }`.

## 4. Review: the user approves

```bash
reelcast script <id>
```

It prints the hook, every line with its action, where each messaging point lands (and any that were dropped or are unverified), and the estimated length. **Show this to the user and wait.** When they agree, or after they edit `script.json` themselves:

```bash
reelcast approve <id>
```

`voice`, `rehearse` and `shoot` refuse to run on a script that is not approved or changed since. Changing only camera, highlight, captions, cuts or step notes does not need a new approval. Do not use `--yes` unless the user told you to skip the review.

## 5. Voice

```bash
reelcast voice <id>
```

Prints each line's length and when each word falls. With `recorded`, it first writes the line sheet (`recordings/LINES.md` in the video's folder): give the user that path, and tell them to save one file per line there (`line-<id>.wav`, or any common audio format), or one file `all.wav` with every line in order. If lines are missing it lists exactly which files to create. Recorded lines need the aligner: `reelcast setup --aligner` (once).

## 6. Rehearse until it is right

```bash
reelcast rehearse <id>
```

A full run in a fresh browser at the pace of the voice, without the camera. **Look at every still it lists.** Clear every `Check:` line:

- `landed 0.7s after "send" was said`: give the line more words before that word, or the step before it less to do. Then approve and rehearse again.
- A step that fails names itself and saves `failed.png`. Fix the script, or explore that part again and copy the step from the log.

## 7. Shoot and render

```bash
reelcast shoot <id>               # a new take; the video keeps its last three
reelcast compose <id> --still 3   # optional: a still of the video at 3 seconds, to check the look
reelcast render <id>              # ~/.reel/videos/<id>/renders/<id>__9x16.mp4   (--draft is half size and faster)
```

Look at a few stills (`compose --still`) before the full render: the hook must be readable in the first second, the app visible, captions clear of the hook and endcard, the last frames on the result. Rendering takes a few minutes. Give the user the file, and tell them every `Check:` line you could not clear and every choice you made for them.

After the app's UI changes: `reelcast shoot <id>` and `render` again. Exploration is only needed again if a step fails to find its element.

## The look

The video's `look.json` (a copy of the defaults when the video was made) sets the backdrop, brand colour, pointer, captions, sounds, safe zone and camera limits. Change it there when the user asks; it only needs a new `render`. Defaults for all new videos are in `~/.reel/config.json`, per project in `.reel/config.json`.
