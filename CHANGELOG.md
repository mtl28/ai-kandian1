# Changelog

## 1.0.0 — 2026-12-08

Initial release of `ai-kandian1`.

Derived from the public project [ai-kandian-video-skill](https://github.com/mtl28/ai-kandian-video-skill), branch `cursor/shorts-workflow-f0f7` (pull request #1). That repository does not declare a license. The shorts-workflow rules below are carried forward with attribution. This version states them in full for a standalone skill and adds the gates at the end of this entry.

Inherited production rules:

- One 9:16 file, 1080×1920, 25 fps, H.264 CRF 18, AAC 192k. A 16:9 file only when the user explicitly asks for landscape
- Target duration 2:30–2:50
- Plain dark canvas, contain-fit (letterbox or pillarbox). No workstation bezel, desk, or screen-in-screen. Stills kept above the subtitle band so titles and terminals are not covered
- Briefing is the fact source, not a script. 科普 follows the news item in the same register. Banned meta cues include 「科普一下」, 「顺便科普」, and 「顺便把几个难词讲清楚」
- Open 「今天是X月X日，欢迎来到 AI 看点。今天N条资讯。」 Close with a summary line, 「以上就是今天的 AI 看点。谢谢观看。」
- Briefing images first, then related real B-roll: yt-dlp, official clips, Wikimedia Commons raw files on `upload.wikimedia.org`, and a real local screen capture as fallback. Trims are checked so an unrelated intro or talking head does not play under the wrong sentence
- Crossfade 0.3s
- Subtitle `force_style`: FontName=Noto Sans CJK SC, FontSize=11, BorderStyle=4, MarginL/R/V=40, Alignment=2, Bold=1. Punctuation is replaced by spaces. Latin words and acronyms are not split across lines. The SRT may show real names (P-256, secp256k1) while the voiceover reads them in Chinese
- Default voice is 云溪 / 云希: edge-tts `zh-CN-YunxiNeural` at ffmpeg atempo 1.18×
- A second briefing on the same date goes in a suffixed folder (for example `20261208b`) instead of overwriting

Added in this skill:

- Academic-definition gate. After the narration is drafted and before any TTS, footage assembly, or render, every technical term and proper noun is checked against a textbook, the original paper, a standard, or an authoritative survey. Imprecise lines are fixed and re-checked. Video generation starts only when the script matches. The checklist (term, definition used in script, source, pass/fixed) is saved next to the narration, and the checked terms are summarized at delivery. Includes a worked correct-versus-incorrect example (P-256 is a named elliptic curve, not an encryption algorithm)
- 上下文 is defined as the information the model can see and use in the current task or session (conversation, instructions, provided files, tool results), bounded by the context window, and distinct from trained knowledge and from an external retrieval knowledge base. It is never called the agent's 知识库. Known-mistake example included. QA greps 知识库 near 上下文
- Fact correction against primary sources before the definition gate. Wrong organization names, dates, and product model names are fixed. Vendor-only claims are spoken as 官方称, paper-only claims as 论文称. Unverifiable numbers are dropped. Corrections are listed at delivery. Example: an exotic 4-sphere is homeomorphic to the standard S^4 and not diffeomorphic to it
- Pre-delivery QA: academic-definition gate passed, no meta 科普 cues, no 知识库 mis-definition, no workstation chrome, no cropped titles or terminals, no off-topic trims, duration 2:30–2:50, subtitle style unchanged
