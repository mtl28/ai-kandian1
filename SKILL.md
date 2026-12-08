---
name: ai-kandian1
description: "Make 「AI 看点」科普+资讯 YouTube Shorts from a daily AI briefing .docx. Use when turning today's briefing into one 9:16 Mandarin short that weaves 科普 into the news, using the briefing's images plus related real web video. Runs a blocking academic-definition check and a fact check before any voiceover or render."
type: workflow
lifecycle: active
---

# AI 看点 — YouTube Shorts from a daily AI briefing

Make one professional, engaging 9:16 short from a daily AI briefing (.docx). The briefing is the fact source, not a script. 科普 is woven into the news. Real pictures only, on one plain dark canvas, with precise subtitles.

## Core rules

| Rule | Requirement |
|------|-------------|
| One file | One 9:16 file, 1080×1920, 25 fps, H.264 CRF 18, AAC 192k. Do not also export 16:9 unless the user explicitly asks for landscape |
| Duration | The finished short is 2:30–2:50 at the default speech rate. Hit that window by editing the words, not by changing the rate and not by dropping a required explanation |
| Canvas | One plain dark 9:16 canvas for the whole video (flat black or near-black). Contain every still and clip (letterbox or pillarbox). No monitor bezel, desk, workstation, or screen-in-screen |
| Stills | Briefing images are the primary stills. Keep each still above the subtitle band so the boxed subtitles never cover a title, a terminal row, or a diagram label |
| Footage | Then related real B-roll: yt-dlp, official clips, Wikimedia Commons raw files on `upload.wikimedia.org`, and a real local screen capture only as fallback. No fake UI, fake numbers, or digital humans |
| Trims | Every clip is trimmed to the span that matches the sentence under it. An unrelated intro or a talking head from another topic must not play |
| Narration | Do not read the briefing aloud. Explain a term in the sentences that follow its news item. Never announce the explanation |
| Voice | Default is 云溪 / 云希: edge-tts `zh-CN-YunxiNeural`, then ffmpeg atempo 1.18×. Change voice or rate only when the user asks |
| Subtitles | `force_style` below, unchanged. Punctuation becomes spaces. Do not split a Latin word, name, or acronym across lines. The SRT may show real spellings (P-256, secp256k1) while the voiceover reads them in Chinese |
| Dates | A second briefing on a date that already has an output folder goes in a suffixed folder (`20261208` then `20261208b`). Never overwrite |
| Gates | After the draft and before any TTS, footage assembly, or render: fact-check the briefing, then pass the academic-definition gate |

## Production workflow

### 1. Parse the briefing and extract its images

- The user uploads the daily AI briefing, usually a .docx.
- Extract the topics (often about five) and every embedded image (python-docx, or unzip the docx and read `word/media/`).
- Map each image to its topic. Those images are the primary stills.

### 2. Draft the narration

The briefing is the fact source. The script is speech, not a readout.

- Shape: 「今天是X月X日，欢迎来到 AI 看点。今天N条资讯。」 N is this briefing's topic count. Then 第一条 and the news, then the explanation with no hinge, then the next items.
- Where a term needs 科普, put the definition in the following sentences of that same item, in the same register as the news.
- Banned in both the voiceover and the SRT: 「科普一下」, 「顺便科普」, 「顺便把几个难词讲清楚」, 「下面解释一下」, 「先把概念讲清楚」, and any line whose job is to announce that an explanation is starting.
- Close with one summary sentence, then 「以上就是今天的 AI 看点。谢谢观看。」
- Write for the ear. Spell dates and magnitudes the way they are spoken (二零二七年, 二百五十六, 二的一百二十八次方) so the TTS engine is not left to guess at digits.
- Technical names: the spoken script reads them in Chinese. The SRT may keep the standard spelling. Spoken: 「一条叫 P 二百五十六，另一条常写成 secp 二百五十六 k 一。」 Subtitle text: `P-256` and `secp256k1`. Do not leave the bare Latin token in the TTS script.
- No one-sentence-per-page. No random style jumps. At most one keyword highlight per sentence.
- Aim the draft at 2:30–2:50 once it is spoken at 1.18×. Tighten wording to get there. Do not cut a definition or a corrected fact to make the clock, and do not pad with a meta cue.

Shape only (use this briefing's date and topics, not this sample's news):

> 今天是十二月八日，欢迎来到 AI 看点。今天两条资讯。
>
> 第一条，……系统迁移提前到二零二七年上半年。
>
> 上网、支付、登录大量依赖公钥密码。椭圆曲线很常用，其中一条叫 P 二百五十六，可理解为用一个大约二百五十六位的素数当底的曲线。它是曲线参数，不是一种加密算法。
>
> ……
>
> 以上就是今天的 AI 看点。谢谢观看。

### 3. Fact correction (before any audio or picture work)

Verify every factual claim in the draft against a reliable primary source: the organization's own announcement, the original paper, a standards document, or an equivalent primary record. The briefing is a lead, not the last word.

- Correct errors, including wrong organization names, wrong dates, and wrong product model names.
- A claim that only the vendor states is spoken as 「官方称……」. A claim that only the paper states is spoken as 「论文称……」.
- Drop numbers that cannot be verified. Do not replace them with a guess.
- Apply the corrections to the narration before the academic-definition gate.
- List every correction at delivery (what the briefing said, what aired, which source).

Worked correction:

- Incorrect, do not air: 「奇异四维球面和标准四维球面不同胚。」
- Also incorrect: 「奇异四维球面和标准四维球面光滑结构相同，只是画法不一样。」
- Correct definition: an exotic 4-sphere is homeomorphic to the standard S^4 and not diffeomorphic to it. 同胚 means the same shape under continuous deformation. 微分同胚 also requires the smooth structure to match. Exotic means the first holds and the second does not.
- Do not add "one has been constructed" unless the primary source you checked says so. Existence in dimension 4 is a separate claim from the definition. Milnor's exotic 7-spheres are the classical existence result; cite that only when the item is actually about them.

### 4. Academic-definition gate (mandatory stop)

This gate runs after the narration is drafted and fact-corrected, and before any TTS, footage download, footage assembly, or render. Video generation stays stopped until the script fully matches academic definitions.

1. List every technical term and every proper noun in the script, including names the sentence only relies on.
2. For each row, write the definition or identity the script will actually speak, in one sentence.
3. Check that sentence against a standard academic source: a textbook, the original paper, a standards document, or an authoritative encyclopedia or survey. The briefing, a vendor blog, and the model's memory are not the source of record.
4. If the sentence is imprecise, rewrite it, then check the new sentence. Repeat until it matches the source.
5. Save the checklist beside the narration as `academic-definition-check.md`. Columns, in this order: term, definition used in script, source, pass/fixed.
   - `pass`: the first aired sentence matched the source.
   - `fixed`: an earlier sentence was wrong, and the aired sentence now matches.
   - A row that still does not match is not saved as a pass. Leave the gate blocked.
6. Re-check the whole table after the last rewrite. Only when every row is `pass` or `fixed`, and the aired script matches those rows, may TTS, footage, assembly, or render start.
7. If a later edit changes a definitional sentence (including a length cut), update those rows and re-check before continuing.
8. At delivery, summarize the checked terms: term, pass or fixed, and the source.

Checklist file (saved next to `narration.md`, not in place of it):

```markdown
# Academic definition check

Gate: passed

| Term | Definition used in script | Source | Status |
|------|---------------------------|--------|--------|
| P-256 | NIST 素数域椭圆曲线（secp256r1），约二百五十六位素数域，是曲线参数而不是加密算法 | NIST FIPS 186-4; SEC 2 | pass |
| 上下文 | 当前任务里模型看得到、用得上的信息，受上下文窗口限制；不是训练所得，也不是外接知识库 | survey or textbook definition of the context window | fixed |
```

Worked example, correct against incorrect:

- Term: P-256.
- Incorrect explanation: 「P-256 是一种密钥长度为二百五十六位的加密算法。」 That fails. P-256 names a curve, not an algorithm, and it is not the same curve as secp256k1.
- Correct explanation: 「P-256 是 NIST 标准化的一条素数域椭圆曲线，也叫 secp256r1。域上的素数大约二百五十六位。它是曲线参数。签名或密钥协商用的是跑在这条曲线上的算法，例如 ECDSA 或 ECDH。」
- Source: NIST FIPS 186-4 (and the SEC 2 definition of secp256r1). Status: `fixed`.

Known-mistake example, 上下文. Never call 上下文 the agent's 知识库.

- Incorrect: 「上下文就是这个智能体的知识库，里面存着它学过的全部知识。」
- Correct: 「上下文是模型在当前这次任务里能看到、能用的信息：这段对话、指令、提供的文件、工具返回的结果。它的边界是上下文窗口。它不同于训练进参数里的知识，也不同于外接的检索知识库。」
- A script that equates the two does not pass the gate.

### 5. Generate the voiceover

Only after the academic-definition gate has passed.

- Default voice is 云溪 / 云希: Microsoft edge-tts `zh-CN-YunxiNeural` (the voice is named 云希; people often write 云溪). Another news male, including Yunyang, does not satisfy 云溪 or 云希.
- Speed: ffmpeg atempo 1.18×. Change the rate only when the user asks. Do not use atempo to force the duration window.
- If the user supplies a reference clip for a different timbre, match that clip instead.
- Generate with character-level or sentence-boundary timestamps for the SRT.
- Time the take. If it is outside 2:30–2:50, revise the wording, re-run fact correction and the academic-definition gate on every changed sentence, then synthesize again. Do not assemble yet.

### 6. Build the SRT

- Force a wrap at about 15 characters.
- A Latin word, product token, or acronym is atomic. Do not split P-256, secp256k1, OpenSSH, KV-cache, or a similar token across lines. If it does not fit on the current line, move the whole token.
- The SRT may show the real spelling (P-256, secp256k1) even though the voiceover reads it in Chinese.
- Replace Chinese and English punctuation with spaces. Do that after the wording is fixed. The no-meta-cue rule still applies to the SRT.
- Align cues to the voice timestamps.
- Bottom alignment, white text, dark box, using the force_style in Key technical defaults. Do not change that string.

### 7. Source real visuals

- Priority 1: images extracted from this briefing. They are the primary stills for each topic.
- Priority 2: related real video and stills for that same topic. Use YouTube via yt-dlp, official clips from the organization that published the item, Wikimedia Commons, paper pages, and official posts. Search when a URL is not already known. Past cuts have needed a researcher’s own page, a proof screenshot, a lab chart, a hardware diagram, or a photograph of the real object. Fetch what this briefing is about.
- Official pages often save blank under a headless or JavaScript-limited browser. Skip the blank capture. Use the briefing still and a related real clip.
- Wikimedia Commons transcode CDNs often 404. Download the original file from `upload.wikimedia.org`, not the transcoded derivative.
- When the needed clip cannot be downloaded, a real local capture of the actual action is acceptable (the real command, the real screen). A drawn or generated UI is not a substitute.
- Trim every clip to the span whose pictures match the sentence it covers. An explainer's opening is often a different topic. A talking head or an intro gag must not play under the wrong sentence. One bad cut laid a transformer explainer's word-sense opening under a KV-cache line; the matching span of that same video was a later Query/Key diagram.
- Stills: a subtle Ken Burns move with ffmpeg zoompan, on the plain canvas. Do not place the image inside a monitor.
- Image-to-video is optional, and only to add slight motion to a real still. Never use it to invent UI, text, or numbers.

### 8. Assemble the picture

- Plain dark 1080×1920 canvas for the whole video. No workstation background.
- Contain every still and every clip. Scale it down until it fits, then pad the rest (letterbox or pillarbox) with the same flat dark color. Do not cover-crop. A cropped title, terminal row, or diagram label is a failed frame. One demo title was cropped down to "urve key demo".
- Keep stills above the subtitle area. The boxed subtitle sits at the bottom (MarginV=40, BorderStyle=4). Fit the picture into the region above that band, then pad out to 1080×1920 with the same dark color, so the box never covers a title, a terminal line, or a diagram label.
- Full-frame contain, when the picture does not need the extra bottom inset: `scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2:color=black`
- Intercut the related real-video inserts at topic changes, after the trim check.
- Crossfade 0.3s (`xfade`).
- Hold each topic long enough to match the narration. Move an individual cut only when the user gives that timestamp.

### 9. Mux

- Overlay the SRT with the force_style below. Do not alter it.
- Match the audio duration (`-shortest` only when picture and audio already agree; the audio is the 2:30–2:50 master).
- Output one file: 1080×1920, 25 fps, H.264 CRF 18, AAC 192k.
- This is the only file unless the user explicitly asked for landscape. Landscape is 1920×1080, contain-fit, and only then. Cover-crop only if they ask for a full-bleed frame. "YouTube" without an explicit landscape request is the 9:16 file.

### 10. Timing edits

When the user says "X秒的画面切换延后/提前 N 秒", change only that transition, with a freeze-frame insert or a trim and concat. Do not change other transitions or the speech unless they ask. Prefer a freeze at the exact frame over a global slowdown.

### 11. QA, then deliver

Run the QA checklist below. Deliver the mp4, the checklist path, a summary of every checked term, and the list of fact corrections.

## QA checklist

Check the cut, the narration, and the SRT. Do not deliver until every line is true.

- [ ] Academic-definition gate passed. `academic-definition-check.md` sits next to the narration, every row is `pass` or `fixed`, and the summary is ready for delivery.
- [ ] No meta 科普 cues in the VO or the SRT (no 「科普一下」, 「顺便科普」, 「顺便把几个难词讲清楚」, or a similar announcement). The explanation follows the news item.
- [ ] 上下文 is not mis-defined. Grep the narration and the SRT for 知识库. If 上下文 and 知识库 sit in the same sentence or in adjacent lines, the line must be an explicit contrast (上下文 is not a 知识库). Any sentence that calls 上下文 the agent's 知识库 fails the cut. If the script defines 上下文, it matches the definition in the gate section: information the model can see and use in the current task or session, bounded by the context window, distinct from trained knowledge and from an external retrieval store.
- [ ] No workstation chrome: no monitor bezel, desk, or screen-in-screen.
- [ ] No cropped titles, terminal output, or diagrams. Stills sit above the subtitle band. On-screen text is complete.
- [ ] No off-topic trim. Each B-roll span shows what that sentence is about, not an explainer's unrelated intro and not a talking head from another topic.
- [ ] Duration is 2:30–2:50 at atempo 1.18×.
- [ ] Subtitle style is unchanged: FontName=Noto Sans CJK SC, FontSize=11, BorderStyle=4, MarginL=40, MarginR=40, MarginV=40, Alignment=2, Bold=1. Punctuation is spaces. Latin tokens are whole.

## Key technical defaults

- Resolution: 1080×1920, 25 fps, H.264 CRF 18, AAC 192k. One file at this aspect unless the user asked for landscape
- Duration: 2:30–2:50
- Canvas: flat dark, contain-fit. Stills kept above the subtitle band. Not a workstation composite
- Voice: edge-tts `zh-CN-YunxiNeural` (云溪 / 云希). Rate: ffmpeg atempo 1.18×
- Subtitle style, unchanged: `FontName=Noto Sans CJK SC,FontSize=11,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,BackColour=&H80000000,BorderStyle=4,Outline=1,Shadow=0,MarginL=40,MarginR=40,MarginV=40,Alignment=2,Bold=1`
- Transitions: xfade fade 0.3s
- Stills: briefing image, subtle Ken Burns (ffmpeg zoompan), above the subtitle band. Motion: related real video, trimmed to the matching segment
- Image extraction: the uploaded .docx media folder, or python-docx
- Gates: `academic-definition-check.md` next to `narration.md` before TTS

## Common adjustments

| User request | Action |
|--------------|--------|
| "语速快了/慢了" | Prefer adjusting the wording or the visual holds. Change atempo only if the user insists. Until then the rate stays 1.18×, and the file stays inside 2:30–2:50 |
| "第N秒画面切换延后/提前 M 秒" | Freeze or trim only at that timestamp. Keep every other cut and the speech identical |
| "字幕太大/位置不对" | Adjust FontSize or MarginV only if they insist. Otherwise keep the force_style. Keep BorderStyle=4, the punctuation-to-space rule, and whole Latin tokens |
| "标点换成空格" | Replace punctuation in the SRT before mux |
| "用真实素材插播" | Briefing images first, then related real video and stills. Contain on the plain canvas, above the subtitle band. Re-check trims |
| "云溪" / "云希" | edge-tts `zh-CN-YunxiNeural`, atempo 1.18×. This is already the default |
| "YouTube Shorts", or no aspect named | 1080×1920 only. "YouTube" without an explicit landscape request is this row |
| "横屏" / "16:9" / landscape | 1920×1080, contain-fit, so titles stay whole. Cover-crop only if they ask for a full-bleed frame |

## Output naming

Folder for the date: `YYYYMMDD` (for example `20261208`). If that folder already exists, use the next free suffix: `YYYYMMDDb`, then `YYYYMMDDc`. Do not overwrite narration, the definition checklist, the SRT, or the mp4.

Inside the folder:

- `narration.md` — the aired script (spoken form)
- `academic-definition-check.md` — the gate checklist
- `subtitles.srt`
- `YYYYMMDD_AI看点_描述.mp4` (for example `20261208_AI看点_本周结尾版.mp4`)

Deliver the 9:16 mp4, the checklist summary, and the fact-correction list. Produce a 16:9 version only when the user explicitly asks for landscape.
