# Directing a short product video

How to write the script: what is said, what the camera does, what is on screen. Read this before writing `script.json`.

## The shape of a 9:16 ad

- **15 to 30 seconds** for Reels, TikTok and Shorts. 45 to 90 seconds for a website demo.
- **Hook in the first 2 seconds.** On-screen text of at most seven words that names the outcome or the pain ("A recurring invoice in 20 seconds", "Umzug fertig? Rechnung raus."). It appears over the app, never on an empty card.
- **Show the UI immediately.** The app is on screen from the first frame.
- **One outcome per video.** One thing, start to finish, in the fewest steps. A second feature is a second video.
- **End on the result**: the screen that proves it worked (the sent invoice, the confirmation), held for a moment, then the endcard with the call to action. Never end on a spinner or on the button that started it.
- Use the app the way a customer would. No steps that only set something up for you.

## Lines

- Plain, short, spoken language. About **2.6 words per second**: a 20-second video carries roughly 40 to 45 words in total, hook included.
- One line covers one to three actions. Break a line where you would breathe.
- Say what the viewer gets, not what you click: "Pick the client" is fine, "Click the dropdown in the top left" is not.
- In German, write as people speak ("Kunde wählen, Preis rein, senden."). Write numbers the way they should appear in captions ("14 Tage", "CHF 1'250").
- The same text is shown as captions, so spelling matters.

## Landing actions on words (`say` and `on`)

A step with `say` starts a spoken line. `on` is the word of the current line on which the step's action lands: the click, the first key, the drop. Later steps can land on later words of the same line (they have `on` and no `say`). A step without `on` waits for the line to finish.

```json
{ "id": "new",    "click": …, "say": "Let's create a new invoice. First pick the client, then describe the work,", "on": "invoice" },
{ "id": "client", "select": …, "option": "Bergmann Umzüge AG", "on": "client" },
{ "id": "work",   "fill": …, "text": "Brand design retainer", "on": "describe" }
```

- Choose the word that names what happens.
- **Leave a second or so of words before each `on`**, so the pointer can travel there and the action before it can finish. Typing takes about a second per ten characters: give a typed field that much speech before the next `on`.
- `reelcast voice <id>` shows when each word falls; `reelcast rehearse <id>` reports any action that lands late. Fix by adding words before the `on` word, or by typing less.
- `on` may be two words ("send it") when one is ambiguous. It must appear in the line as written.

Without a voice the same lines pace the video at reading speed and show as captions.

## Camera

On a vertical video a desktop app is unreadable when shown whole, so the camera is zoomed in on what matters by default.

- `"camera": "full"` shows the whole screen. Use it on the first step (so the viewer sees where they are) and on the last (the result). Nothing else shows the whole screen.
- `"camera": "focus"` (the default on vertical and square videos) zooms to the step's element with room around it, and moves smoothly between steps. Steps close together share one view; the camera follows the pointer when it travels far and keeps a typed field in view.
- `"camera": { "zoom": 2.2, "anchor": [720, 300] }` sets the view by hand: `zoom` 1 is the whole screen, `anchor` is the centre in the app's own pixels. Use it when the focus is on the wrong thing, for example to keep a total visible while a field is typed.
- If the result sits elsewhere than the last element pressed, end with a `wait` step on the result's text and `"camera": "full"`, or the video ends looking at where the button was.
- Phone recordings show the whole phone by default and accept the same overrides.

## Highlight

`"highlight": { "style": "outline" }` on a step draws attention to its element while it is used. Use it once or twice per video, for the control or value the video is about. A highlight on every step points at nothing.

## Captions

On by default, in pops of two to three words with the current word highlighted. `"captions": false` on a step hides them during that step (for example while the result needs the whole screen). Captions never overlap the hook or the endcard; if the spoken hook repeats the hook text word for word, it is not captioned twice.

## Hook and endcard

- `hook`: `text` (on screen), optional `say` (spoken over it), `seconds` (1 to 3). With a spoken hook the text stays for the length of the line.
- `endcard`: `text` (the offer, at most five words), optional `sub`, `button` (what to do) and `logo` (a path relative to the script).
- Write three or four alternative hooks in your message to the user when you hand over the script; hooks are the cheapest thing to vary later.

## Messaging

- Place each point of the brief where the screen supports it: a comparison where the saved steps are visible, the price on the endcard.
- A claim about a competitor ("fewer steps than X") must be true and checkable. If you cannot check it, keep the user's wording, mark its note `"unverified": true`, and say so. Do not strengthen it ("half the steps") or invent a number.
- No invented testimonials, customers, figures or awards.
- If the user or the platform asks for it, add `"disclosure": { "aiGenerated": true }` (a small label on the video).
