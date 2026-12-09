# ast-ai-documentary (by Grow With AST)

The **AI Documentary** skill: plan a faceless AI documentary for YouTube (history, sea, space, disasters,
mysteries, 3-20 min) in any AI chat app, on a phone or a laptop (Claude app incl. free plan, Gemini, Claude Code,
Gemini CLI, Antigravity). Plain text, a small Python checker and a card renderer (numpy + Pillow) and an assembler (ffmpeg), free.

- `ast-ai-documentary/` — the skill folder (start with its `README.md`).
- Claude app: green **Code** button → **Download ZIP** (about 50 KB) → unzip → compress just the inner
  `ast-ai-documentary` folder into a zip → Customize → Skills → + → Upload a skill.

What it does, in order:
1. Gives you 6 topic ideas (ask for more, or type your own).
2. Asks 6 short questions one by one (length, language, voice, video tool, clip length, look).
3. Researches the topic itself with web search and shows you the facts with links to verify. You say OK.
4. Writes the script. Record your voice-over on it, or send your own script.
5. Makes the shot list (one row per AI clip, what moves on screen) and two prompts per clip: a start-frame picture
   prompt and a motion prompt.
6. Adds the one-line AI start card and checks everything with `doc_check.py`.
7. Renders every map, diagram, number card and text card itself as a video file (`make_cards.py`), same dark look,
   each exactly as long as its slot.
8. Optional, laptop + Claude Code with Chrome: queues the AI clips in your own Google Flow after showing the credit
   cost, then files every clip as `clips/shot_NN.mp4`.
9. Times every shot to your voice-over and joins clips, cards, voice, music bed and start card into the finished
   1080p video (`assemble.py`, needs ffmpeg).

You make the AI clips in your own AI video tool (or let step 8 do it); the skill cuts the final video.

## Hinglish mein
Skill pehle 6 topic deti hai (aur chahiye to "aur topics", ya apna topic likho). Phir research khud Google se karke
facts aur links deti hai, aap verify karke OK bolo. Phir script banati hai: pasand aaye to uspe voice-over do, warna
apni script bhejo. Uske baad har clip ki shot list aur har clip ke 2 prompts (picture + motion). Maps, diagrams aur number/text
cards skill khud video bana deti hai. AI clips aap apne video tool mein banao (laptop par Claude Code + Chrome ho to
Google Flow mein woh bhi bana deti hai, credit dikha kar), aur final video bhi skill khud jod deti hai: voice, music aur start card ke saath.
