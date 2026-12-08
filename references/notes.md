# Production notes for AI 看点 shorts

The workflow, encode, subtitle force_style, academic-definition gate, and QA checklist live in `SKILL.md`. This page is the failure list. The topics change every day; these traps do not.

## Narration

The briefing is the fact source. The voiceover is not a readout of it.

Open with 「今天是X月X日，欢迎来到 AI 看点。今天N条资讯。」, then 第一条 and the news. If a term needs 科普, the next sentences define it. There is no hinge. There is no 「科普一下」, no 「顺便科普」, no 「顺便把几个难词讲清楚」, and no other line that announces an explanation, in the voiceover or in the SRT.

Write dates and magnitudes the way they should be spoken. The spoken script reads technical names in Chinese. The SRT may keep the real spelling: the voice says 「P 二百五十六」 and 「secp 二百五十六 k 一」 while the subtitle shows `P-256` and `secp256k1`.

Close with one summary sentence, then 「以上就是今天的 AI 看点。谢谢观看。」 The finished file is 2:30–2:50 at atempo 1.18×. Shorten the words to hit that window. Do not drop a definition, and do not change the rate, to do it.

## Academic-definition gate

Draft first. Then stop. No TTS, no footage download, no assembly, no render, until `academic-definition-check.md` sits next to `narration.md` and every row is `pass` or `fixed`.

The usual miss is a confident near-miss. 「P-256 是一种二百五十六位的加密算法」 is that miss. P-256 (secp256r1) is a NIST prime-field elliptic curve. ECDSA and ECDH are algorithms that can run on it. secp256k1 is a different curve. Check the aired sentence against the standard, rewrite, and re-check.

Columns are fixed: term, definition used in script, source, pass/fixed. The source is a textbook, the original paper, a standards document, or an authoritative encyclopedia or survey. The briefing is not the source of record for a definition.

## 上下文

Known mistake: calling 上下文 the agent's 知识库.

上下文 is the information the model can see and use in the current task or session: the conversation, the instructions, the provided files, and the tool results. It is bounded by the context window. It is not what training stored in the parameters, and it is not an external retrieval knowledge base.

Incorrect line: 「上下文就是这个智能体的知识库。」

Before delivery, grep the narration and the SRT for 知识库. A hit next to 上下文 is allowed only when the sentence contrasts them. Equating them fails the cut.

## Facts

Check claims against a primary source before the definition gate.

- Wrong organization, wrong date, wrong product model: correct them in the script.
- Vendor-only: say 官方称. Paper-only: say 论文称.
- A number you cannot verify does not air. Do not invent a replacement.
- Exotic 4-sphere: homeomorphic to the standard S^4, and not diffeomorphic to it. 「不同胚」 is the wrong explanation. 「光滑结构也一样」 is the other wrong explanation. Do not state that an exotic 4-sphere has been constructed unless the primary source you checked says so. Existence in dimension 4 is not the same statement as the definition.

List every correction at delivery.

## Frame

A dark-tech workstation — monitor bezel, desk, content played inside a screen — cropped the picture. An on-screen demo title lost its left edge and read as "urve key demo". Terminal rows and diagram labels failed the same way.

Composite the still or the clip itself onto a plain dark 1080×1920 canvas with contain (scale to fit, then letterbox or pillarbox). The pad is flat and dark. Keep the still above the subtitle band (MarginV=40, BorderStyle=4) so the box does not cover the title, the terminal, or the diagram. The whole title, the whole terminal, and the whole diagram stay in frame.

## Footage

Briefing images are the primary stills. Related real video supplies the motion.

- A headless browser often saves a blank official page because the page never finishes JavaScript. Use the briefing still and a related clip. Do not ship the blank page.
- Prefer the official clip (the organization's own video or post) and YouTube via yt-dlp.
- Wikimedia Commons transcode CDN URLs often 404. Download the original from `upload.wikimedia.org`.
- When no usable clip can be downloaded, record the real action locally (the actual command, the actual screen). A generated picture of that screen is not a capture.
- Watch the trim against the sentence. An explainer's opening, or a talking head from another topic, does not belong under this sentence. One cut laid a transformer explainer's opening — a word-sense gag about a mole — under a KV-cache line. The usable part of that same video was a later Query/Key diagram.

Stills move with a light Ken Burns (ffmpeg zoompan) on the plain canvas, above the subtitle band, not inside a bezel.

## Voice, subtitles, folders

云溪 and 云希 both mean edge-tts `zh-CN-YunxiNeural`. That is the default, not a special request. A different news male does not substitute. Default rate is ffmpeg atempo 1.18×.

Subtitles use the `SKILL.md` force_style. Punctuation becomes spaces. Do not break a Latin token across lines (`P-256`, `secp256k1`, `OpenSSH`).

YouTube Shorts uses the same 9:16 master. Render a 16:9 file only when the user asks for landscape.

If today's folder already exists, write the new briefing to the next suffix (`YYYYMMDDb`, then `YYYYMMDDc`). Do not overwrite the earlier narration, checklist, SRT, or mp4.

## QA

Before delivery: academic-definition gate passed; no meta 科普 cue; grep shows no 知识库 mis-definition of 上下文; no workstation chrome; no cropped title, terminal, or diagram; no off-topic trim; duration 2:30–2:50; subtitles still on the `SKILL.md` force_style, with punctuation replaced by spaces and Latin tokens whole.
