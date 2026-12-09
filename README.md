# ast-ai-documentary (by Grow With AST)

The **AI Documentary** skill: plan a faceless AI documentary for YouTube (history, sea, space, disasters,
mysteries, 3-20 min) in any AI chat app, on a phone or a laptop (Claude app incl. free plan, Gemini, Claude Code,
Gemini CLI, Antigravity). Plain text + one small Python checker, nothing to install, free.

- `ast-ai-documentary/` — the skill folder (start with its `README.md`).
- `ast-ai-documentary.zip` — upload this in the Claude app: Customize → Skills → + → Upload a skill.

What it does, in order:
1. Gives you 6 topic ideas (ask for more, or type your own).
2. Asks 6 short questions one by one (length, language, voice, video tool, clip length, look).
3. Researches the topic itself with web search and shows you the facts with links to verify. You say OK.
4. Writes the script. Record your voice-over on it, or send your own script.
5. Makes the shot list (one row per AI clip, what moves on screen) and two prompts per clip: a start-frame picture
   prompt and a motion prompt.
6. Adds the one-line AI start card and checks everything with `doc_check.py`.

You make the clips in your own AI video tool, inside its free quota, and cut them in any editor.

## Hinglish mein
Skill pehle 6 topic deti hai (aur chahiye to "aur topics", ya apna topic likho). Phir research khud Google se karke
facts aur links deti hai, aap verify karke OK bolo. Phir script banati hai: pasand aaye to uspe voice-over do, warna
apni script bhejo. Uske baad har clip ki shot list aur har clip ke 2 prompts (picture + motion). Clips aap apne AI
video tool mein banao aur kisi bhi editor mein jodo.
