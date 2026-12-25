# Tool Registry — verified vs unverified

Tool-agnostic rule: production documents record the tool actually used per
stage; switching tools must not require rebuilding the project. **A capability
not tested here is labelled UNVERIFIED — never assumed.** Budget is $0: if a
tool needs payment/credits beyond an existing free allowance, record the cost
and stop for explicit approval before using it.

For every future tool test, fill one row per tool+model with: actual account
access level · free-tier limits · generation duration · resolution · aspect
ratio · credit consumption · reference-image support · character/product
consistency · audio capabilities · editing capabilities · export limitations ·
watermarks · commercial-use restrictions · known failure modes.

| Tool / model | Access level | Verified capabilities | Unverified / limits | Cost |
|---|---|---|---|---|
| Arena AI Agent Mode (this environment) | Connected session | GitHub repo editing; Google Drive/Docs/Sheets/Slides connectors (see audit); local file staging for uploads | Drive MP4/audio/large-binary upload; 100 MB Arena upload limit stated in schema | $0 in this project |
| Google Drive connector | Connected Google account | Folder/file create in folder, Doc create+append+read, Sheet create+update+read, Slides read, small HTML create/read/update/rename/move/copy, 69-byte PNG download | MP3/WAV/MP4/WebP/ZIP, production-size images, export, resumable streaming | $0 |
| Google Flow | **UNVERIFIED** — account access, tier, models not inspected/tested | — | Everything: duration, resolution, ratios, credits, consistency, audio, watermarks, commercial terms | Unknown — do not pay |
| OpenArt | **UNVERIFIED** — account access, tier, models not inspected/tested | — | Everything: duration, resolution, ratios, credits, consistency, audio, watermarks, commercial terms | Unknown — do not pay |
| HTML/CSS/JS + SVG (browser) | Available (no build tooling installed yet) | Repo can author source files; no rendering pipeline chosen/tested | Capture/rendering route, frame-accurate export — to be tested in Phase 2 experiments | $0 |
| Traditional editor/compositor | **UNVERIFIED** — none selected/installed yet | — | Choice deferred to Phase 2 based on experiment needs | $0 constraint |

## AI-generation guardrails (all tools)

- Never trust AI output for critical text, prices, logos, labels or product
  geometry — design/composite those separately and QA them.
- Record per generation: tool, model, prompt/reference inputs, settings,
  date, keeper/rejected takes and failure modes, in the project log.
- Watermarks and commercial-use terms must be confirmed from the tool's own
  terms at test time and recorded here before any portfolio/commercial use.
- A tool failing a test is valuable data — record it, switch tools, rebuild nothing.
