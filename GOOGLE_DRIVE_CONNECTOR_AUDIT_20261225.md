# Google Drive Connector — Capability Audit (2026-12-25)

Controlled test only. No unrelated personal files were searched (exact test-name
search + contents of the test folder only), no Gmail/Calendar actions were used,
no sharing was changed, no pre-existing file was modified, and no test artifact
in Drive was deleted.

## Honesty note on provenance

When this session searched, the folder and test files **already existed**
(created 2026-12-25T16:31:32Z onward). To obey "do not create duplicates", this
session did **not** re-create them. It re-verified every artifact by read-back
and performed two live, non-duplicative edits on test files only:

- Google Docs `append_text` on `TEST_Drive_Document`, then read back.
- Google Sheets `update_values` `Sheet1!B3` on `TEST_Drive_Spreadsheet`, then read back.

Creation/rename/move/copy for the other artifacts is evidenced by their
persisted Drive state (names, parents, sizes, timestamps, contents), not
claimed as created in this session.

## Test location (exact)

- Path: `My Drive / MOTION_DESIGN_CONNECTOR_TEST_20261225`
- Folder ID: `1RohYWlBreAdnB4UwFdhJYmcf9pzUSNE4`
- MIME: `application/vnd.google-apps.folder`
- Link: https://drive.google.com/drive/folders/1RohYWlBreAdnB4UwFdhJYmcf9pzUSNE4
- Created: `2026-12-25T16:31:32.722Z`, parent: `0AMqFTV_W4w75Uk9PVA`

| File | ID | MIME | Link / evidence |
|---|---|---|---|
| `TEST_Drive_Document` | `12HaozNCZ4cLbCjtSnTmrGVkpglqBg7n591KwTwo4mWM` | `application/vnd.google-apps.document` | https://docs.google.com/document/d/12HaozNCZ4cLbCjtSnTmrGVkpglqBg7n591KwTwo4mWM/edit?usp=drivesdk — read: "This document is a controlled Google Drive connector test for a motion-design workflow. Re-verified by connector audit on 2026-12-25." |
| `TEST_Drive_Document_Copy` | `1iWtAl7nhy3qpjSql14K4SCQwJDblJHeLR4UzDnGG_Mg` | `application/vnd.google-apps.document` | https://docs.google.com/document/d/1iWtAl7nhy3qpjSql14K4SCQwJDblJHeLR4UzDnGG_Mg/edit?usp=drivesdk — read: original sentence only (copy made before this session's append) |
| `TEST_Drive_Spreadsheet` | `19UNZOHxWUcdPcBty4Vl08YgDnd2p28Rx4qz9bTPVZ5U` | `application/vnd.google-apps.spreadsheet` | https://docs.google.com/spreadsheets/d/19UNZOHxWUcdPcBty4Vl08YgDnd2p28Rx4qz9bTPVZ5U/edit?usp=drivesdk — `Sheet1!A1:B3` = `[["Operation","Status"],["Document","Tested"],["Spreadsheet","Tested"]]` after this session changed B3 from "Testing" |
| `TEST_Drive_Presentation` | `1YZDTo1z0pGIEdd6_Cm5z2ykaAeXXw1MEo_i9KV1duis` | `application/vnd.google-apps.presentation` | https://docs.google.com/presentation/d/1YZDTo1z0pGIEdd6_Cm5z2ykaAeXXw1MEo_i9KV1duis/edit?usp=drivesdk — slide `test_slide_01` / `test_title_01` text: "Google Workspace Connector Test" (plus Google's default first slide) |
| `TEST_Move_Target` (subfolder) | `1kQrwiGRYIFzsAEvAv4565TGIA5GsK9CA` | `application/vnd.google-apps.folder` | https://drive.google.com/drive/folders/1kQrwiGRYIFzsAEvAv4565TGIA5GsK9CA |
| `TEST_motion_source_renamed.html` (orig. `TEST_motion_source.html`) | `128isuh14-uyQTWVc0TencGgu_cj0FaM7` | `text/html` (166 bytes, in `TEST_Move_Target`) | https://drive.google.com/file/d/128isuh14-uyQTWVc0TencGgu_cj0FaM7/view?usp=drivesdk — read: `<!doctype html>…<h1>Drive connector test</h1><p>Updated content persists.</p>…` |
| `TEST_connector_pixel.png` | `1IWITGqwa-bFjcCqiV-rWpGLOvyb1ifmB` | `image/png` (69 bytes) | https://drive.google.com/file/d/1IWITGqwa-bFjcCqiV-rWpGLOvyb1ifmB/view?usp=drivesdk — created `2026-12-25T16:32:05.928Z`; `download_file` this session returned the 69-byte file (local staging copy removed from the repo afterwards) |

All artifacts were left in place for inspection.

## Capability matrix

Connectors inspected via `list_connector_tools` (all `enabled`):
`google_drive`, `google_docs`, `google_sheets`, `google_slides`, `gmail`,
`google_calendar`. Gmail/Calendar were **not used**, per instructions.

| Operation | Available connector action | Attempted? | Succeeded? | Evidence / limitations |
|---|---|---|---|---|
| Drive search / list / metadata (ID, MIME, link, parents, size) | `google_drive.search_files`, `list_files`, `get_file` | Yes, this session | Yes | Exact-name search found folder; folder listing found 6 items; `get_file` returned id/name/mimeType/webViewLink/parents/size/times |
| Create folder | `google_drive.create_file` (`application/vnd.google-apps.folder`) | Pre-existing (not re-created, to avoid duplicate) | Yes (exists) | Folder above with link/timestamp |
| Create + read native Google Doc in folder | `google_drive.create_file` (doc MIME + `parents`) for placement; `google_docs.create_document` has **title only, no parent**; `google_docs.append_text`/`insert_text`; `get_document_text` | Read + append this session; creation pre-existing | Yes | Text read back; this session's append sentence persisted on re-read |
| Create + write + read native Sheet in folder | `google_drive.create_file` (sheet MIME + `parents`) for placement; `google_sheets.create_spreadsheet` has **no parent**; `update_values`/`append_values`; `get_values`/`get_spreadsheet` | Read + update this session; creation pre-existing | Yes | `Sheet1!A1:B3` read back; B3 change Testing→Tested persisted |
| Create presentation + slide with title, verify | `google_drive.create_file` (presentation MIME + `parents`) for placement; `google_slides.create_presentation` has **title only, no parent**; `create_slide`/`insert_text`; `get_presentation(detail=text)` | Read this session; creation pre-existing | Yes | `test_title_01` = "Google Workspace Connector Test" |
| Create arbitrary text file (HTML) + read back | `google_drive.create_file` `text_content` (≤5 MB) / `upload_file` (`file_path`, workspace file first); set `disable_conversion_to_google_type=true` to avoid HTML→Doc conversion | Pre-existing creation; read this session | Yes | 166-byte `text/html` read intact via `read_file_text` |
| Upload binary (small PNG) | `google_drive.upload_file` **requires a workspace `file_path`**; `create_file`/`update_file` also accept `file_path`; `update_file_content` accepts inline base64 + `is_base64`. Arena limit stated in schemas: **100 MB** | Pre-existing 69-byte PNG; `download_file` this session | Yes for the artifact; upload *method* unverified from Drive metadata | MIME `image/png`, size 69; download returned 69-byte file. Method (file_path vs base64) is not recorded by Drive, so not claimed. Dependency: a local workspace file must be written first for `file_path` paths — reported here; no large asset was created |
| Download binary / read stored file | `google_drive.download_file` (≤100 MB), `read_file_text` | Yes, this session | Yes | PNG downloaded (69 B); HTML parsed as text |
| Update existing content | `google_docs.append_text`; `google_sheets.update_values`; `google_drive.update_file`/`update_file_content` (text ≤5 MB inline) | Yes, this session (Doc + Sheet); HTML pre-existing ("Updated content persists.") | Yes | Both re-reads show the new values |
| Rename | `google_drive.update_file` (`name`) | Pre-existing | Yes (state) | `TEST_motion_source.html` → `TEST_motion_source_renamed.html` |
| Move | `google_drive.update_file` (`add_parents`+`remove_parents`; single-parent rule, `get_file` first) | Pre-existing | Yes (state) | HTML now in `TEST_Move_Target`, verified by listing that folder |
| Copy | `google_drive.copy_file` (folders cannot be copied; omit `id` for Google types) | Pre-existing | Yes (state + read) | `TEST_Drive_Document_Copy` exists in folder and reads back the original text |
| Delete / trash | `google_drive.trash_file`, `delete_file`, `untrash_file`, `empty_trash` | **No — deliberately not attempted** (leave artifacts) | Unverified this session | Actions exist in schema; marking attempted would require destroying the evidence the user asked to keep |
| Sharing / permissions | `google_drive.create_permission` etc. | **No — prohibited** | Unverified | Not attempted, per instructions |
| Export native file (PDF/DOCX/CSV…) | `google_drive.export_file` | No | Unverified | Schema exists (inline cap 10 MB stated); not tested |
| Resumable large upload | `google_drive.initiate_resumable_upload` (caller streams 256 KiB chunks via HTTP PUT) | No | Unverified | Schema exists; no tested streaming path in this session |

## Media-format findings (section 6)

No MIME whitelist was found in the Drive schemas — `mime_type`/`content_mime_type`
are free strings. That alone proves nothing; only the formats below were tested.

- **HTML**: tested — `text/html` create/read/update/rename/move verified.
- **CSS / JS / JSON / SVG**: same *text* path in schema (`text_content` ≤5 MB, or
  workspace `file_path` ≤100 MB), but **not individually tested → unverified**.
- **PNG**: tested — 69-byte `image/png` present and downloadable.
- **WebP / MP3 / WAV / MP4 / ZIP**: **not tested → unverified**. In schema they
  would be binary: workspace `file_path` upload (≤100 MB Arena limit) or base64
  `update_file_content`. Text-file success does **not** prove binary success.
- **Large MP4**: the 100 MB Arena send limit in `upload_file`/`update_file`
  descriptions conflicts with typical final exports; the resumable-upload
  action needs caller-side HTTP streaming that was not tested here.

## Verdict

**Can Drive reliably serve as the permanent source of truth for this workflow?**

- **Project documents (Docs/Sheets/Slides — briefs, shot lists, budgets, decks): YES.**
  Create/edit-in-folder/read-back all verified.
- **Code files (HTML/CSS/JS/JSON/SVG): PARTIAL.** Small text files verified for
  HTML only; no Git/diff/branch semantics. Use the Git repo as code source of
  truth; Drive is a fine snapshot/delivery mirror (mind the conversion trap:
  disable conversion to Google types for source files).
- **Image assets: CONDITIONAL.** Tiny PNG verified; production-size binaries
  were not. Spot-test one representative production file (via workspace
  `file_path` upload, ≤100 MB) before trusting Drive for masters.
- **Audio assets: NOT YET PROVEN.** No MP3/WAV tested. Keep audio in
  Arena/local storage until a representative codec file passes upload+download.
- **Final video exports: NO (not via this connector path).** MP4 untested and
  the stated 100 MB upload limit is a blocker for typical exports. Deliver
  finals via Drive web/manual upload or another repository/object store;
  keep the connector-verified Drive folder for documents and links.

Recommended split: Drive = project documents, trackers, decks, review copies
and links. Arena temporary workspace (staging only, write-file-then-upload) +
Git repo = active code; local/Arena storage = render intermediates, audio and
video masters, and anything >100 MB. Always read back after any upload.
