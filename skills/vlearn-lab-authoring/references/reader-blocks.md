# Codelabs components: purpose, placement, and content budget

Use a component only when it makes the learner's next decision, action, or verification clearer. Ordinary Markdown is the default. The recommendations below are editorial ranges, not parser limits, unless marked as a hard limit.

All Codelab widgets share one Markdown source and one renderer: `ProseMarkdown` in the learner reader, authoring preview, and component gallery. Author learner content only; source/preview tabs, copy buttons, card labels, and gallery chrome are UI controls, never Lab Markdown.

## Normal Markdown structure

Use one `#` title for the Lab, `##` for each learner phase, and `###` only for a real question or subtask inside that phase. Keep headings as ordinary Markdown; the renderer owns numbering and disclosure behaviour. Put 1–3 connected sentences before an action cluster, then 2–5 ordered actions and an observable completion signal.

Use ordinary fenced code for a command, configuration, expected output, or a small inspectable example. Prefer 3–20 lines per fence and explain the success signal in surrounding prose. Use `hint-python`, `hint-bash`, or `hint-powershell` only after a meaningful attempt and only for a short, source-grounded reference; do not use a hint as a primary instruction or a full answer. Use a table only for a genuine comparison or triage lookup: normally 2–5 columns with short cells.

## `:::callout`

Use one callout for a concrete caution, choice, verification reminder, or interpretation that should remain close to the action it qualifies. Place it immediately before or after that action cluster. Write an optional short title and 25–70 words about one idea; do not use a callout as a section wrapper.

~~~markdown
:::callout{tone="warning" title="Trước khi chạy"}
Không dán API key vào notebook hoặc ảnh chụp màn hình.
:::
~~~

Supported tones: `info` (default), `success`, `warning`, `danger`.

## `:::checklist`

Use a checklist for local readiness or self-check, never as persisted course progress or grading. Place it after preparation instructions or at the end of a phase. Use 3–7 independently checkable items, normally 5–16 words each.

~~~markdown
:::checklist{title="Trước khi bắt đầu" tone="info"}
- [ ] Đã mở đúng repository và nhìn thấy `template.py`.
- [ ] Terminal dùng đúng phiên bản Python.
:::
~~~

Supported tones: `info` (default), `success`.

## `:::code-tabs`

Use tabs only for genuine, equivalent variants of the same task, such as a Windows command and a macOS/Linux command, or `uv` and `venv + pip`. Place them immediately after the sentence that tells the learner which route to choose. Use 2–4 tabs; each tab is a complete 3–15 line fenced block. Keep explanation outside the tabs so it is visible for every variant.

````markdown
:::code-tabs{title="Chọn cách cài đặt"}
```bash {title="uv"}
uv venv
uv pip install -r requirements.txt
uv run pytest tests -v
```
```powershell {title="venv + pip"}
python -m venv .venv
.venv\\Scripts\\Activate.ps1
python -m pip install -r requirements.txt
```
:::
````

## `:::repository`

Use one repository card when a learner needs the starter, solution, cohort, or branch before cloning. Put it in opening/preparation flow before install, clone, or run steps. A card can offer 1–4 real GitHub repository or `/tree/<ref>` variants. Keep the reason to choose a variant in prose around the card, not in a long label. Never invent a link or ref.

~~~markdown
:::repository{url="https://github.com/vinuni-vlearn/example" label="Starter Lab"}
- [Starter](https://github.com/vinuni-vlearn/example/tree/starter)
- [Solution](https://github.com/vinuni-vlearn/example/tree/main)
:::
~~~

## `:::chart{type="bar"}`

Use a bar chart only when two or more numeric values support a comparison the learner must interpret. Introduce the metric in prose, then place the chart beside that explanation. Prefer 2–8 rows (hard limit: 2–12); labels have a hard limit of 48 characters. Give the chart a specific title, an optional unit, and an optional note of at most one short sentence. Never add a chart as decoration.

~~~markdown
:::chart{v="1" type="bar" title="Mức hoàn thành" unit="%" note="Tổng hợp tuần này"}
- Nền tảng | 72
- Thực hành | 48.5
:::
~~~

## `:::diagram{type="mermaid"}`

Use a Mermaid diagram for a flow, dependency, or decision that is harder to scan in a paragraph. Introduce the relationship first, then put a 3–9 node diagram before the learner operates it. Add 1–2 sentences after it to name what the learner should notice. Keep labels short and use only supported Mermaid syntax; source remains visible if rendering fails.

~~~markdown
:::diagram{type="mermaid" title="Luồng xử lý"}
flowchart LR
  Input --> Model --> Output
:::
~~~

## `:::image` and `:::video`

Use an image when visual evidence resolves an ambiguity in the nearby prose. Place it immediately after the explanation or instruction that names it. Write alt text of roughly 8–20 words and, when useful, a caption of 8–25 words.

~~~markdown
:::image{src="/api/v1/content/media?src=flow.png" alt="Sơ đồ luồng dữ liệu từ input đến output" caption="Luồng xử lý của Lab"}
:::
~~~

Use a video only when the learner benefits from watching an action or sequence. Place 1–2 context sentences before it and a concrete “watch for” or follow-up task after it. Keep the title to 3–10 words. Accept HTTPS/HTTP, same-origin media, and recognised YouTube URLs; do not use arbitrary iframes.

~~~markdown
:::video{src="https://www.youtube.com/watch?v=dQw4w9WgXcQ" title="Chạy checkpoint đầu tiên"}
:::
~~~

## Exact grammar and safe fallback

The authoritative grammar is the selected frontend's `docs/codelabs-markdown.md`. Use only `callout`, `checklist`, `chart`, `code-tabs`, `repository`, `image`, `video`, and `diagram`; do not use legacy directives such as `goal`, `decision`, `caution`, `checkpoint`, or `reflect`. Do not nest directives, use raw HTML/JSX/CSS, or put directive-looking text inside a code sample. Invalid or unsupported widgets remain readable Markdown.
