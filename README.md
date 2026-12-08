# ai-kandian1

Skill for a daily 「AI 看点」 short: 科普 woven into the news, made from a daily AI briefing `.docx`. Use it for YouTube Shorts (9:16) that take the briefing's images and add related real web video.

The briefing is the fact source, not a script. Narration, the academic-definition gate, footage, and the encode are specified in `SKILL.md`. Failure notes are in `references/notes.md`.

Defaults a later run should not miss:

- **One 9:16 file** (1080×1920, 25 fps, H.264 CRF 18, AAC 192k), **2:30–2:50**. A 16:9 file is produced only when the user asks for landscape.
- **Plain dark canvas**, contain-fit (letterbox or pillarbox). No workstation, monitor bezel, desk, or screen-in-screen. Stills stay above the subtitle band.
- **Briefing images first**, then related real B-roll (yt-dlp, official clips, Wikimedia Commons originals on `upload.wikimedia.org`). Real local screen capture is the fallback. Trims must match the sentence.
- **Narration** explains a hard term in the sentences after the news item. It does not announce 「科普一下」, 「顺便科普」, or 「顺便把几个难词讲清楚」. Open with 「今天是X月X日，欢迎来到 AI 看点。今天N条资讯。」 Close with a summary line, then 「以上就是今天的 AI 看点。谢谢观看。」
- **Academic-definition gate** after the draft and before any TTS, footage assembly, or render. The checklist (term, definition used in script, source, pass/fixed) is saved next to the narration.
- **上下文** is the information the model can see and use in the current task or session, bounded by the context window. It is not the agent's 知识库.
- **Fact check** the briefing against primary sources. Say 官方称 or 论文称 when that is the only source. Drop unverifiable numbers. List corrections at delivery.
- **云溪 / 云希** is edge-tts `zh-CN-YunxiNeural`, atempo **1.18×**. That voice is the default.
- **Subtitles** keep the force_style in `SKILL.md`. Punctuation becomes spaces. Latin tokens such as `P-256` and `secp256k1` stay whole on screen; the voiceover reads them in Chinese.
- **Same-date briefings** go in a suffixed folder (`20261208`, then `20261208b`) instead of overwriting.

## Attribution

This skill derives from the public project [ai-kandian-video-skill](https://github.com/mtl28/ai-kandian-video-skill), branch `cursor/shorts-workflow-f0f7` (pull request #1): its `SKILL.md`, `README.md`, `CHANGELOG.md`, `references/notes.md`, and `evals/`. That repository does not declare a license. The inherited workflow is included here with attribution. Version 1.0.0 adds the academic-definition gate, the 上下文 definition, and the fact-correction rules.
