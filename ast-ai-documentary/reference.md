# AI Documentary — reference

## 1. The script formula

1. **Cold open with an exact moment + a countdown or shocking number** (first 20 s, first 50 words):
   "26 April 1986, raat ke 1 baj kar 23 minute. Reactor number 4 ke paas ab sirf 40 second bache hain."
2. **Flip the question:** "Asli sawaal ye nahi ki ... Asli sawaal ye hai ki ...?" The whole video answers this one
   question ("Asli sawaal ye nahi ki reactor phata kaise. Asli sawaal ye hai ki shahar ko 36 ghante tak bataya kyun
   nahi gaya?").
3. **Promise:** the answer is hidden inside the story ("jawab un 36 ghanton ki ek-ek ghadi mein hai").
4. **A counter or clock as the backbone:** warning 1 ... 6, depth 1 km ... 11 km, year by year. It tells viewers how
   far they are and keeps them watching.
5. **Plant a callback early:** "ye naam yaad rakhiyega ..." and pay it off later.
6. **Talk to the viewer:** "aap sochenge ... ji nahi", "aap khud sochiye ...".
7. **Everyday comparisons for big numbers:** "ek cricket stadium jitna", "Delhi se Agra jitni doori",
   "ek paani ki tanki jitna bhaari".
8. **Myth vs truth:** "barson tak log maante rahe ... lekin jaanch mein sach kuch aur nikla."
9. **Asks inside the story, never at the start:** `[COMMENT ASK]` with 3 choices at ~30 % ("aapke hisaab se
   zimmedar kaun: operator, design ya system?"), `[LIKE ASK]` tied to a surprise at ~45 % ("ye baat nayi lagi ho to
   like daba dijiye"), `[SHARE ASK]` near the end (send it to one friend who loves true stories), `[SUBSCRIBE]` last
   (the next story is on the screen now).
10. **Close the loop:** go back to the first question, answer it, end on one short quotable line.

Every 60-90 seconds there is something new: a reveal, a question to the viewer, or a myth-vs-truth turn.

## 2. The file format (`documentary.md`, read by `doc_check.py`)

```
# <Title of the project>
LENGTH: 8          (minutes, from question 2)
CLIP: 8            (seconds, from question 6)
LOOK: dark cinematic
LANGUAGE: Hindi       (English = 140 words/min in the checker, others 150)
START CARD: Is video ke drishya AI se bane hain. Ghatnayein sachchi hain, drishya kalpanik.

## RESEARCH
1. <fact with exact number/date>. Source: <site — page title> (opened) <link>   <- from memory only: "— check karein"
2. ...
CENTRAL QUESTION: ...
MYTH VS TRUTH: ...
CALLBACK: ...
COMPARISONS: ...

## SCRIPT
### Chapter 1: <name>
<narration lines>
[COMMENT ASK] <the ask line>
...
[SUBSCRIBE] <last line>

## SHOTS
| # | time | narration | type | what moves | on-screen text | sound | music |
|---|---|---|---|---|---|---|---|
| 1 | 0:00 | first words of the line ... | AI clip | slow push in, sub lights sweep | 1912 | sonar ping | low suspense |
| 2 | 0:08 | ... | map | zoom to North Atlantic | | wind | |

## PROMPTS
### Clip 1
START: <scene>, <style line of the look>
MOTION: <one camera move> + <one thing that moves>, <clip length> seconds, ...

```

- `type` is one of: `AI clip`, `map`, `globe`, `diagram`, `number card`, `text card`, `archive` (a real
  public-domain photo or document; note its credit).
- Clip numbers in PROMPTS match the `#` of the AI clip rows. With "pictures only" (question 5 = 5) write
  `MOTION: editor: slow push in` (the move the user makes in the editor) instead of a video prompt.

## 3. Clip prompts

**START (image prompt):** who / what, where, the moment, the light; then the style line of the look:
- dark cinematic: `cinematic documentary still, photorealistic, dramatic chiaroscuro lighting, teal and orange grade, deep blues and warm gold, heavy vignette, volumetric light, 16:9, no text, no logos, no real person's face`
- old archive: `archival documentary photograph, photorealistic, sepia and faded colours, film grain, soft natural light, slight vignette, 16:9, no text, no logos, no real person's face`
- bright natural: `natural history documentary still, photorealistic, soft daylight, rich true colours, shallow depth of field, 16:9, no text, no logos, no real person's face`

**MOTION (video prompt):** exactly **one slow camera move** + **one thing that moves**, calm and realistic, the
clip length in seconds, and `no text, no talking, no morphing`.
- Camera moves: slow push in, slow pull back, glide forward, orbit left / right, rise up, descend, pan left / right,
  tilt up, handheld drift.
- Things that move: searchlight sweeps, silt / dust drifts, waves roll, smoke rises, fire flickers, fish swim past,
  bubbles rise, snow falls, clouds race, lightning flashes, water drips, flags flap, a door creaks open.
- Bad: two camera moves at once, people talking, close faces of real people, text or numbers inside the clip
  (AI tools misspell them: add numbers in the editor).

## 4. Start card

The first 2 s of the video, one line: AI-made scenes, true events (the `START CARD:` line at the top of the file).

## 5. Topic rules

A famous name + one question. Good kinds: sea and ocean mysteries, disasters (ships, planes, mines), lost cities,
space firsts, great engineering (dams, bridges, canals), wars told minute by minute, strange "why is it still
there?" places. Check that the facts exist in reliable sources before writing.
