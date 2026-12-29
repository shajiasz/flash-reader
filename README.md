# Flash Reader

Read faster, one word at a time. A single-file RSVP speed reader:
paste any text, press play, and words flash at a fixed point at
80–800 words per minute. No build, no dependencies, works offline,
and your text never leaves the browser.

逐词闪读阅读器：粘贴任意英文文章，单词在固定位置逐个闪现，
速度 80–800 词/分钟可调。单个 HTML 文件，零依赖，可离线使用，
文本不离开浏览器。特别适合英语学习者练阅读速度和词块直读。

## Try it / 在线试用

**Live demo:** https://shajiasz.github.io/flash-reader/

Or just open `index.html` in any browser.

## Features / 功能

- **ORP highlighting** — the optimal recognition point of each word
  is shown in red, so your eyes stay still instead of jumping
  （红字标记最佳识别点，眼睛不用左右跳）
- **Natural pacing** — longer pauses after sentences and clauses,
  a little extra time for long words（句号、逗号后自动停顿更久）
- **1–3 words per flash** — train chunk reading, not just single
  words（可调每闪 1–3 个词，练词块阅读）
- **Read-aloud sound** — each sentence is spoken with text-to-speech
  while words flash, so you can listen and read together; toggle with
  the 🔊 button (best at 400 wpm or below)
  （逐句朗读，边听边闪读，可开关；400 wpm 以下效果最好）
- **Keyboard control** — `Space` play/pause, `←`/`→` step,
  `↑`/`↓` speed（空格播放/暂停，方向键步进和调速）
- Progress bar, word count, and time-remaining estimate
- Light/dark follows your system; mobile friendly

## Why RSVP works / 为什么有效

Normal reading wastes time on eye movements and regressions
(jumping back to re-read). Rapid serial visual presentation removes
both: every word comes to the same spot. Start at a comfortable
speed — the default is 200 wpm, about right for B1 learners — and raise it a little each
day. Comprehension drops if you push too far, so speed is a dial,
not a score.

普通阅读大量时间浪费在眼球跳动和回读上。逐词闪读把每个词送到
同一位置，这两个浪费都没了。从舒服的速度开始（多数学习者
默认 200 wpm，对 B1 学习者比较合适），每天加一点；太快会牺牲理解，速度是旋钮不是分数。

## Related / 相关项目

- [CEFR Tool](https://cefrtool.com) — free CEFR level checking,
  shadowing practice, and IELTS tools
- [subtitle-vocab-miner](https://github.com/shajiasz/subtitle-vocab-miner)
  — mine the words a show actually uses, export to Anki
- [b1-reading-checker](https://github.com/shajiasz/b1-reading-checker)
  — estimate the difficulty of an English text

## Changelog / 更新记录

- v0.1.2 — Lower the default speed from 300 to 200 wpm (300 was too
  fast for B1 learners, especially with read-aloud), finer 10-wpm
  slider steps, and a gentler speech rate.（默认速度从 300 降到
  200 wpm，滑杆改为 10 一档，朗读语速更缓。）
- v0.1.1 — Add read-aloud sound (sentence-level text-to-speech with
  a 🔊 toggle). Reported by the first user who pressed Play and
  expected to hear the text.（新增逐句朗读；来自第一位用户按下
  Play 后发现没声音的反馈。）
- v0.1.0 — First release.（首个版本。）

## License

MIT — see [LICENSE](LICENSE).
