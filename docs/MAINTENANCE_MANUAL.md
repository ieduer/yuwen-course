> 現況 2026-12-21 08:09:49 UTC · 語文課 Web 正式來源 f003a37a6d3fef467edcaacca0a84dd98b1fd8d0，Pages 4cffe517-212f-49fc-9ec7-53b14addce52。保留對話首頁、原課文、三語選單及原生內容，修復目錄滑動停滯。使用 BASE_URL=https://yw.bdfz.net npm run test:mobile-atlas，測試明確走 ?view=legacy。正式 16/16，手機 390×844 和 iPad 1024×768 模擬均滑到末篇並另驗點選篇目，七入口三語通過。未用實體裝置。回退 9403712e-a456-45ea-aa48-a248151bab41，保留所有資料。下方舊版本為歷史。[驗收](/Users/ylsuen/CF/reports/operations/language-followup-1221/REPORT.md) · [公告](https://status.bdfz.net/?update=20261221-yw-atlas-scroll&revision=1#updates)

> 2026-12-20 05:32 UTC · 語文課 Pages r50 d24f3ae / 6dedad12，按完整輪次保留最多六組歷史，示範登入四輪通過。回退 Pages d492dd1a。資料庫、排程、App 和模型配置未變。 [驗收紀錄](/Users/ylsuen/CF/_meta/reports/operations/dialog-check-20261220/REPORT.md)。下方同項舊狀態留作歷史。

## Current 2026-11-20 — D1 0014: partial index for the receipt reconciliation (accepted; database only)

**Accepted:** source `4a6b613` on `main` (migration `migrations/0014_evidence_outbox_reconcile_due_index.sql`, sha256 `f6296eb2…8eb4`, plus `scripts/test_outbox_reconcile_index.mjs`), applied to `yuwen-reading-db` at 2026-11-20T01:54:25Z by one request; registry data target `yw-reading-db-data` verified 01:54:46Z (0001–0014). No Pages or scheduler release: Pages stays r49 `d492dd1a` (section below), the scheduler stays version `222dca64` (source `f06c022a`, still not in `main`). Status `20261120-yw-database-index-maintenance`. Owner 2026-11-20: 「Apply now」. Report and evidence: `/Users/ylsuen/CF/_meta/reports/operations/yw-outbox-reconcile-index-20261120/`.

**What changed.** The minute reconciliation statement (`OUTBOX_RECONCILE_SELECTION_SQL`, identical in Pages and the scheduler) was served by `idx_evidence_outbox_pending_id (delivery_status)`; `delivery_status` stays `enqueued` after central acceptance, so every idle pass read the whole table. `idx_evidence_outbox_reconcile_due` is a partial index over rows without a final central decision, keyed by envelope schema, contract version, delivery status and the statement's order key. No code changed; the statement, ordering, LIMIT, 15-minute receipt lease, CAS claims, retry windows, minute alarm, cron watchdog and heartbeat are as before.

**Measured on production.** Plan: `SEARCH evidence_outbox USING INDEX idx_evidence_outbox_reconcile_due (<expr>=? AND <expr>=? AND delivery_status=?)`. One idle pass: 6,159 → 2 rows read. Database totals per minute: 6,174 → 17 rows read; 3 rows written, 11 read queries and 3 writes a minute as before. Rows in `evidence_outbox` unchanged (6,158; 0 with invalid JSON). `/api/reading/health` 200 before and after.

**Operations notes.**
- Restore anchor: the Time Travel bookmark read immediately before the write (recorded in the registry and in the report). No export was taken, by owner decision: a running D1 export blocks other requests to the database (84.8 MB at the time, school hours). This is a recorded exception for this one additive index, not a change of the backup rule.
- The index has expression keys (`json_extract(envelope_json, …)`). A write of an `envelope_json` that is not valid JSON is now rejected at write time for rows still open; before, such a row would have been stored and then failed the reconciliation query every minute. The code always writes this column with `JSON.stringify`.
- Each evidence row costs about three more index-entry writes over its life (13 → 16).
- Rollback: `DROP INDEX IF EXISTS idx_evidence_outbox_reconcile_due` and delete the `0014…` row from `d1_migrations`; no data change, no deployment.
- Not yet observed at closeout: the first new evidence row after the change (expected to be receipted within a minute as before).
- The two quarantined receipts and the 279 legacy v1 rows were not replayed, rewritten or claimed.

## Current 2026-11-18 — r49: dialogue fallback gemini-4-hydrogen (paid key first); Claude then the fallback in one call (accepted)

**Accepted:** source `488d057` (code `1af5b39` + artifact manifest `4273256` + one test assertion), Pages deployment `d492dd1a`, effective 2026-11-18T09:16:29Z; rollback to r48 `9a318d31` (Pages rollback; file hashes in `_meta/reports/operations/yw-dialogue-r48-20261118/yw-r48/receipt-r48.json`). Server side only (`_worker.js/dialogue-recovery.js`, `dialogue-source.js`) plus the production var; no page, D1 migration, binding, secret, App pointer (`yw-46504685`) or User Center change. Owner 2026-11-18: 「後備模型不要使用gemini-3.6-flash檢索最新Gemini內適合的模型，我加入一個付費api到cloudflare作為兜底」「GEMINI_PAID_API_KEY已寫入，同意付費 Gemini 兜底用 gemini-4-hydrogen、每月上限 US$10」 (APPROVAL-r49.json). Status `20261118-yw-dialogue-fallback`. Report: `/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-r49-20261118/REPORT.md`.

**What changed.**
- `YW_DIALOGUE_BUDGET_JSON` v8 (`yw-claude-primary-paid-gemini-20261118-v8`): `model` (the fallback) `gemini-3.6-flash` -> `gemini-4-hydrogen`; `inputMicrosPerMillion` 0 -> 1500000 and `outputMicrosPerMillion` 0 -> 7500000 (a fallback attempt is priced at the paid Gemini rate in YW's own books, whichever key answered). Everything else as v7: Claude first with its prices, 32,000 / 6,144 token bounds, the primary reserve 141,440, `validUntil: null`, the open pool `claude-promo-yw-20261021`.
- Dispatch (`site/dialogue-recovery.js`, `CLAUDE_FIRST_DISPATCH_ATTEMPTS = 2`): under the Claude-first policy a dispatch asks the gateway for up to two attempts, Claude and then the fallback model, so a failed Claude attempt is answered in the same call (owner 2026-11-18: a failure moves to the next tier by itself; this replaces the 2026-10-24 rule of one Claude attempt per dispatch, r36). The logical turn keeps three attempts; a learner retry (`site/dialogue-source.js`) re-dispatches with up to two of what is left.
- Who answers the fallback is the gateway's matter (apis-gemini4-20261118): when the site names `gemini-4-hydrogen` and an attempt is left after Claude, the gateway's paid Gemini tier takes it (key `GEMINI_PAID_API_KEY`, at most US$10 a month across all sites in the gateway ledger, period `gemini-paid-YYYY-MM`); when that month's budget is used up, or after a retryable paid failure with an attempt left, the free pool answers on the same model. The answer arrives as one delta and the attempt is in `providerAccounting.attempts` with the model `gemini-4-hydrogen`, exactly as a free-pool fallback attempt was.
- Reserve of a call: 141,440 (Claude) + 94,080 × 2 (fallback attempts at 32,000 × 1.5 + 6,144 × 7.5) = 329,600 micro-USD, settled from usage. A failed Claude attempt without usage keeps its reserve, as before.
- `requestDialogueBudget` accepts `gemini-4-hydrogen` as a retryable fallback model.

**Rules from now on.**
- The fallback model named in the policy must be one the gateway's stream retry list accepts and, to use the paid key, the gateway's paid tier model (`APIS_GEMINI_PAID_MODEL`). Change both together.
- `scripts/test_dialogue_claude_primary.mjs` pins the production policy read from `wrangler.toml` (v8: dispatch of two, fallback pricing and accounting); `test_dialogue_self_study_r36.mjs`, `test_dialogue_stream_retry.mjs` and `test_dialogue_resilience_r31.mjs` also read it. Update them with every policy change.
- A continuation of a call stored under an older policy version is refused (`policy_changed`, as at every policy change).
- There is no OpenAI tier in the dialogue stream: the gateway's stream has none and YW accounting knows two models. Claude -> OpenAI -> Gemini for the dialogue needs both.
- Not verified: a real signed-in turn under v8 (read `dialogue_calls.budget_policy_json` of the next turn; a paid fallback answer also shows in the gateway ledger under site `yw.bdfz.net`, class `gemini_paid`).

## 2026-11-18 — r48: dialogue policy without an end date; open shared pool; fallback model gemini-3.6-flash (accepted)

**Accepted:** source `d95642e` (code `ba245c4` + artifact manifest), Pages deployment `9a318d31`, effective 2026-11-18T05:28:49Z; rollback to r47 `12d13252` (Pages rollback; file hashes in `_meta/reports/operations/yw-junior-text-20261113/yw-r47/receipt-r47.json`). Server side only (`_worker.js/dialogue-budget.js`, `dialogue-pacing.js`, `dialogue-recovery.js`) plus the production var; no page, D1 migration, binding, secret, App pointer (`yw-46504685`) or User Center change. Owner 2026-11-18: 「不要設置額度結束期和對話到期，我會續，兩個額度都是$200每月」 (APPROVAL-r48.json). Status `20261118-yw-dialogue-no-expiry`. Report: `/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-r48-20261118/REPORT.md`.

**What changed.**
- `YW_DIALOGUE_BUDGET_JSON` v7 (`yw-claude-primary-open-pool-20261118-v7`). v6 would have stopped every dialogue at 2026-11-22T23:00Z (`validUntil` and the pool's `endsAt`).
- `validUntil: null` = prices without an end date. A date still expires (`budget_price_expired`); a missing field is refused, so an end date cannot be dropped by accident.
- Open shared pool (`site/dialogue-pacing.js`): `endsAt: null` with `monthlyMicros` and `monthlyFrom`. No end and no pace line; the ceiling of the moment is the declared `ceilingMicros` plus `monthlyMicros` for every UTC month start after `monthlyFrom`; unused allowance stays. Production: pool `claude-promo-yw-20261021` (same id and start, so spending since 2026-10-21 counts; US$29.04 used at release), declared US$105, US$150 more at every month start from 2026-12-01. The validated pool carries `open: true`, `baseCeilingMicros`, the ceiling of the moment and `endsAt` = `OPEN_POOL_END` (2100-01-01, a marker). A dated pool behaves as before.
- An exhausted open pool is refused as `shared_budget_exhausted` with `resetsAt` = the UTC month start that reopens it (「本月共用 AI 額度已用完…下月初恢復」).
- Fallback model `gemini-3.8-flash` -> `gemini-3.6-flash` (the provider no longer serves 3.8; the gateway's retry list and `requestDialogueBudget` accept only these two).
- Unchanged: Claude first with one attempt per dispatch and the learner-visible retry (r36), prices, token bounds, reserve 141,440, concurrency 12, 20 turns per 10 minutes, `YW_DIALOGUE_PROVIDER_ATTEMPTS=3`.

**Rules from now on.**
- Do not put an end date back into the production policy. To change the monthly amount, edit `monthlyMicros` (config-only release; `wrangler.toml` is a guard file and needs its reviewed reason). The gateway's `claude_credit` ceiling and the provider's prepaid balance are the hard stops outside YW.
- `scripts/test_dialogue_claude_primary.mjs` pins the production policy read from `wrangler.toml`; update it with every policy change. Open-pool arithmetic: `scripts/test_dialogue_shared_pool.mjs`.
- The release readback now compares the deployed `YW_DIALOGUE_BUDGET_JSON` (Pages deployment `env_vars`) with the reviewed `wrangler.toml` value (driver `yw-release-r48.mjs`).
- Since 2026-11-18T04:49Z the gateway sends Claude and OpenAI requests from its own servers (apis-egress-20261118); a provider refusal no longer depends on where the learner is. YW passes no learner origin to the gateway and must not start to.
- Next (owner 2026-11-18): Claude -> OpenAI -> Gemini inside one dialogue call. It needs the OpenAI tier in the gateway's dialogue stream and YW accounting for an OpenAI attempt; until then a failed Claude attempt ends the dispatch and the retry goes to Claude again.
- Not verified: a real signed-in turn under v7 (read `dialogue_calls.budget_policy_json` of the next turn).

## Current 2026-11-14 — r47: /junior text from the sun PDFs above the page images; junior AI dialogue without My (accepted)

**Accepted:** source `890a64e` (code `69a521f` + artifact manifest), Pages deployment `12d13252`, effective 2026-11-14T04:42:45Z; rollback to r46 `0073c9c2` (Pages rollback; file hashes in `_meta/reports/operations/yw-policy-r46-20261114/yw-r46/receipt-r46.json`). No D1 migration, binding, var, App pointer (`yw-46504685`) or User Center change. Owner request 2026-11-13 (APPROVAL-r47.json). Status `20261114-yw-junior-text`. Report: `/Users/ylsuen/CF/_meta/reports/operations/yw-junior-text-20261113/REPORT.md`.

**What changed.**
- `site/data/junior-reading/<entry>.json` (295 + `index.json`, schema `yw-junior-reading-v1`): each entry's text, notes, side notes (旁批), figures and after-text sections (思考·探究·积累, 读读写写, 阅读提示 …), written by `scripts/build_junior_reading.py` from the text layer of the same sun.bdfz.net PDF that `data/junior-textbook-pages.v1.json` binds the entry to. Verbatim simplified text and the book's punctuation; watermark, running heads and page numbers removed; emphasis dots kept as marks; the note-number font decoded (a–z = ①–㉖, body `!0`… = ⑩…, repeated numbers on one page told apart by position). Pictures, tables, charts and the few boxes set in fonts without a Unicode map are `figure` crops of sun's own page image (`box` = page fractions), never a copy or a guess. xue.bdfz.net's booktext v8 was compared and is not a source (NFKC punctuation; 七上/八上/九上 are other printings).
- `/junior` (`junior.html`, `assets/junior.js`, `assets/junior.css`): text first (senior-style note toggles and 展開全部註釋, the book's indents, verse lines and side notes, 预习/阅读提示 box), then 教材圖版 (sun page images, full-screen viewer, page PDF, whole-book PDF), then the 原文/對話 workspace like `/dialogue`. The notices 「教材原書閱讀，取自 sun.bdfz.net；不計入 My。」 (senior catalog) and the `/junior` source block are removed.
- `/api/junior/dialogue` (`site/junior-dialogue.js`, one `_worker.js` route): the senior dialogue's sign-in (`authenticatedReadingStudent` dialogue mode), admission, mutation-origin check and shared AI budget (`dialogue_calls`, same pool, rate and concurrency); sessions `dialogue_sessions.lesson_id = 'junior:<entry>'`, policy `yw-junior-dialogue-v1`; author persona for a named writer, a guide for books and multi-author entries. It writes no assessment, question, evaluation, outbox, interaction or other learning evidence, so My never receives it. 我的全部對話 lists junior sessions and opens them on `/junior`; the account export includes them.
- Senior reading was already open signed out (only AI dialogue and grading require My); unchanged.

**Rules from now on.**
- Rebuild the text after a sun edition change: `python scripts/build_junior_reading.py --pdfs <dir with <sha256>.pdf>` (PyMuPDF venv `/Users/ylsuen/.venvs/pdf2web`), then `--check`; fetch PDFs with `scripts/resolve_junior_textbook_pages.py --fetch --work <scratch>` and delete them afterwards.
- `npm run test:junior` = `test_junior_textbook_pages.mjs` + `test_junior_dialogue.mjs` (asserts no learning-evidence row). Browser: `node scripts/qa_junior_pages.mjs` (waits for the dialogue sign-in state; signed-out production 401, a preview without `YW_DIALOGUE_ENABLED` 404).
- Not verified: a real signed-in junior AI turn on production (needs a student session).

## Current 2026-11-14 — r46: dialogue policy v24 no longer says the page labels the persona (accepted)

**Accepted:** source `1bca7da`, Pages deployment `0073c9c2`, effective 2026-11-14T02:54:19Z; rollback to r45 `a1a3a5a5` (Pages rollback; file hashes in `_meta/reports/operations/yw-junior-sun-20261113/yw-r45/receipt-r45.json`). Server-side prompt only. Owner answer 2026-11-14 「Yes, update it」. Status `20261114-yw-dialogue-policy`. Report: `/Users/ylsuen/CF/_meta/reports/operations/yw-policy-r46-20261114/REPORT.md`.

**What changed.** `site/dialogue-policy.js` `POLICY` drops 「；介面已標示這是依作者作品的教學重構」 (r45 removed that label). The persona still does not keep saying it is not the author or a simulation, and still answers honestly when asked directly (「這是依作者作品與可靠來源重構的教學對話，不是作者本人」). `POLICY_VERSION` `yw-dialogue-policy-v23` → `v24`: provenance only (stored per turn and in `scoringProvenance`; no gate or User Center reads it). Test pins updated in `test_dialogue_paragraph_guide` (also asserts the new wording), `scoring_r38`, `self_study_r36`, `study_guide_r40`, `learning_turn`. The reviewed policy bridge in `scripts/dialogue_calibration_scope.mjs` (`policyBridge.after`) moves to the v24 POLICY digest `66638c6d…` exactly as r40 did; its verifier (18/18) proves the provider prompt differs from the reviewed historical prompt only by that text. Frozen calibration packets (v6/v10) unchanged. **Any future POLICY wording change must bump POLICY_VERSION, update these pins and move `policyBridge.after`.**

**Acceptance.** Artifact differs from r45 only in the Functions bundle file for the policy module and the release marker; preview and production readback byte-equal, health 200/200, senior plates 20/20, junior 16/16. No AI call was made; the new wording reaches the model on the next dialogue turn.

## Current 2026-11-13 — r45: persona notice removed; 初中（七至九年級）textbook reader from sun.bdfz.net (accepted)

**Accepted:** source `44d431b`, Pages deployment `a1a3a5a5`, effective 2026-11-14T02:16:14Z; rollback to r44 `9a9cdb73` (Pages rollback; file hashes in `_meta/reports/operations/yw-native-app-release-20261104/yw-r44/receipt-r44.json`). Web-only; App pointer `yw-46504685`, Functions, bindings, vars, D1 and User Center unchanged. Owner request 2026-11-13 (APPROVAL-r45.json). Report: `/Users/ylsuen/CF/_meta/reports/operations/yw-junior-sun-20261113/REPORT.md`.

**What changed.**
- 「作者回應依其作品與教材注釋重構，是教學對話，不是作者本人。」 is gone from every lesson heading (`dialogue.html` `#persona-label` and its CSS) and the same clause from the opening note (`dialogue.js` `authorIntroduction` now says only 「引文以原注為準，未核實處會說明待核實。」 plus the 教材出處 line). The model prompt (`dialogue-policy.js`, policy version unchanged) still answers honestly when a student asks whether it is the author or an AI; its sentence 「介面已標示這是依作者作品的教學重構」 became inaccurate and was removed in r46 (owner 「Yes, update it」).
- New page `/junior` (`junior.html`, `assets/junior.js`, `assets/junior.css`): the six 統編 初中語文 volumes held by sun.bdfz.net, 295 contents entries (150 numbered lessons, units, 寫作, 閱讀綜合實踐, 活動, 整本書閱讀, 課外古詩詞誦讀, 任務). Each entry shows sun's own page images (`/files/page/<edition>/<sha12>/<n>.webp`, 960/1440), links each page to sun's viewer and the book to sun's held PDF. One theme button cycles the shared palettes (`yw-reading-theme`).
- `data/junior-textbook-pages.v1.json` (schema `yw-textbook-pages-v1`, `track: junior`, `scoring: none`) holds titles, authors and page numbers only. It is written by `scripts/resolve_junior_textbook_pages.py` from sun's catalog API and the held PDFs' own contents pages: start page = the verified printed label of the contents page number with the title on that page's text layer; unnumbered unit pages by their heading line; end = next entry. The six books partition pages 8..last numbered page exactly (960 pages, no gap or overlap). 九年級下冊 on sun is the pre-2022 printing (the only one sun holds).
- The senior catalog (`dialogue.html`) links the six books under 「初中 · 七至九年級」.
- Not connected to My: `/junior` makes no yw API call, has no sign-in, keeps no record; no junior id is in the learning manifest, competency manifest, dialogue catalogue, App graph or `_worker.js` (asserted by `scripts/test_junior_textbook_pages.mjs`, `npm run test:junior`, now in `precontent:check`).

**Rules from now on.**
- yw holds no junior textbook copy. To follow a new sun edition: `python scripts/resolve_junior_textbook_pages.py --fetch --work <scratch>` then `--work <scratch>` (and `--check`); it fails closed if an edition is no longer sun's active current one or any entry cannot be proven. Delete the scratch PDFs afterwards.
- Browser check: `node scripts/qa_junior_pages.mjs` (local `.release/site`, or `BASE_URL=`), next to `qa_textbook_pages.mjs`.
- Known (not changed here): the Android App's content graph still addresses senior textbook pages on the legacy `img.rdfzer.com/pages/` set while the Web uses sun; aligning it needs a signed App content transaction.

**Acceptance.** Preview `05d6983f` and production readback 13/14 files byte-equal, health 200/200; senior plate check 20/20 and junior check 16/16 on preview and production (the first production junior run failed 2 checks on QA-script defects — the zone's Cloudflare Web Analytics/Zaraz injection on every yw page and a hashchange read race — corrected in `scripts/qa_junior_pages.mjs` after acceptance) (sun pages really load; no request from `/junior` to the yw API or any origin but sun.bdfz.net; contrast measured in every palette); gate: same failing steps as the r43 baseline (mobile-atlas touch scroll, study-guide-frontend, evidence-contract stale `/dialogue.html`, shared-state ENOENT; dialogue claude_primary now 4 because its fixture budget dates passed) and no new failure.

## Current 2026-11-04 — r44: App content pushed (accepted)

**Accepted:** source `2017437`, Pages deployment `9a9cdb73`, effective 2026-11-04T07:56:33Z; rollback to r43 `568999e1` (artifact copy digest `be41d33f`; its pointer is `yw-3e77f0f7`, which App code 6 also accepts). Only `site/app-content/` changed; Web pages, Functions and the User Center are unchanged.

**What changed.**
- `latest-stable` = `yw-465046852ef13beebd2e18ae` (receipt `sha256-7d799da0…`, pointer sha256 `6729e48d…`), bound to the r43 production deployment `568999e1`.
- `build_native_content.mjs` gives the App the public answer-free study guide (`stripAnswerFields`, `answerProjection: "withheld-v1"`); vocabulary keys stay for on-device grading. Owner 「折衷 A」, native audit re-signed 「准，重簽 r44」.
- `scripts/legacy-answer-exceptions.json` grant `yw-native-app-r44-20261104`: the 78 App files with vocabulary keys by exact SHA-256; the 10 keys corrected since July are listed item by item. Any new App graph needs a new grant.
- `test_native_content.mjs`: the App pointer guard now pins the reviewed r44 pointer; the study-guide projection test checks the answer-free contract.

**Rules from now on.**
- `npm run check:native-content:deploy-sync` runs in its default (compatible-and-synced) mode while `latest-stable` equals the current graph. A Web release that changes the native graph must either move the App pointer in a reviewed App content release or use the Web-only mode with its hub receipt.
- The formal artifact keeps only the stable release's `app-content`; the July objects are no longer served. Rolling back the Pages deployment restores them with the old pointer.
- Do not run tests in the release worktree after `build:release-site` (tests rebuild `.release/site` as a preview); rebuild the formal artifact and `--check` the manifest before register.

**Acceptance.** Production readback 12/12 including pointer, manifest and core bundle; health 200/200; 20 browser checks. Emulator API 34 (owner waiver): staged sync from preview `6409cebe` and unmodified production sync both activated `yw-46504685`.

## Current 2026-11-04 — r43: leaked forum bold ** removed from the reading text (accepted)

**Accepted:** source `a307f20`, Pages deployment `568999e1`, effective 2026-11-04T06:18:56Z; rollback to r42 `73ebf3f0` (artifact `/private/tmp/cf-task-yw-bankfix-20261104/r42-artifact/site`, digest `590dcab9` = registered). Web-only; the User Center is unchanged.

**What changed.** `build_reader_documents.mjs` `cleanSourceMarkup` strips the literal `**` (Discourse leaves a bold span crossing a line break unrendered). 8 lessons lose the marker (1557 离骚, 1558 孔雀东南飞, 1577, 1580, 1588, 1720, 1732, 1733).

**Cascade (read this before any reader text change).** Each reader document carries `mediaReceiptLedgerSha256`, and the ledger is bound to the reader semantic digest. So any reader text change:
- moves every reader document's hash;
- moves every curriculum's `sourceInventory.readerSha256` and `curriculumVersion`;
- moves the language-corpus pins and calibrated item versions.

Steps:
1. Stage the media inventory, re-collect receipts, then put the new semantic digest into `reader-documents/index.json` before `build:reader-documents` (the build reads the canonical index).
2. Re-pin with exact-old-hash proof: one-off scripts in `_meta/reports/operations/bank-fix-yw-20261104/yw-release-r43/` (reader_diff_proof, repin_reader_bold, repin_calibration_status_r43).
3. Consumed calibration packets stay frozen; their tests read `scripts/fixtures/dialogue-curriculum-calibration-frozen/`.
4. The 1462 image transcription lists re-projected reader hashes in `readerSha256Reprojected`.

Not affected: formal and formative manifests, the first-read texts, existing sessions (frozen curricula) and saved reading notes. Native receipt re-signed to `95c472be…`.

**Acceptance (553).** 0 `**` in production reader documents, curricula and rendered pages of the 8 lessons. Old sessions and saved notes are shown. lesson-1556 now continues past its third round (APIS cap 96000): 21,881 prompt tokens, 71,619 µ$.

**Known.** `scripts/dialogue_e2e_fixtures.json` pins are stale since r41 and renewed only by `dialogue_e2e_renewal.mjs` before a paid e2e run. App content pointer still 2026-07-30 (signer decision pending).

## Current 2026-11-04 — r42: lesson-1722-p2:v05 redesign as formal revision batch v2 (accepted)

**Accepted:** source `c3eab77`, Pages deployment `73ebf3f0`, effective 2026-11-04T05:34:55Z; rollback to r41 `972b6381` (artifact `/private/tmp/cf-task-yw-bankfix-20261104/yw-r41/.release/site`, rebuilt from `a2d5179`, digest `a1da6a0e` = registered). The User Center went first (Worker `f6847c65` / deployment `9c33e38b`, source `f729f66`, 05:27:07Z).

**What changed.** The old item compared 「以」 across four sentences, where C 「木欣欣以向荣」 and D 「余与四人拥火以入」 share the same use, and its explanation said 因果 against the textbook note (连词，表示结果). The new item asks for the use of 「以」 in 「同心而离居，忧伤以终老」; the answer stays C. An APIS 403 `STREAM_NOT_ADMITTED` is now `gateway_stream_not_admitted` (sent once, never replayed); APIS raised its contents cap to 96000 (APIS `7e2793b`).

**Mechanism: several revision batches.** `REVISION_BATCHES` in `build_learning_manifest.mjs` lists `scripts/formal-revisions/*-v1.json` and `*-v2.json` in release order. Undoing them newest first must reproduce `6ceed2f6` (revision 1), `5bcdbb` and `e310` exactly. Batch-v1 items keep release `6ceed2f6` (now in `priorReleases`), batch-v2 items carry the current release. The manifest has `formalRevisions` (each policy with its release) and no longer `formalRevision`. An item may still be revised only once (one level of `revisionOf`); a second revision of the same item fails the build.

**Acceptance (553, 1 Claude call, 45,405 µ$).** Before r42, the r41 producer's prior identity (5bcdbb) was accepted by the new User Center; after r42, the redesigned question was served and answered C under 83caa75b, accepted; the dialogue shows v05 preserved under the new rule. No dialogue session of lesson-1722-p2 existed before r42, so no frozen session needed the old question (covered by `test_dialogue_pilot`). 0 quarantine.

**Known.** Native receipt re-signed to `8b73c933…` (「准，重簽 r42」). The App content pointer is still 2026-07-30: installed code-3 Apps require 191 reader documents and would reject the 189-lesson graph; the App grades locally and sends no evidence. The forum bold `**` left in 8 lessons' reading text is not fixed (owner undecided; fixing it re-pins all reader documents and the calibration evidence).

## Current 2026-11-04 — r41: 180 vocabulary corrections as an append-only formal revision release (accepted)

**Accepted:** source `a2d5179`, Pages deployment `972b6381`, effective 2026-11-04T04:08:35Z; rollback to r40 `307566bf` (artifact `/private/tmp/cf-task-yw-r40-20261101/yw-r40/.release/site`, digest `703cb08c` = registered). The User Center went first (Worker `c47d1088` / deployment `4339bd2f`, source `5a1189c`, 03:07:33Z; rollback `5db645a3`). Status `20261104-yw-vocab-corrections` (yw) and `20261104-my-yw-question-revision` (my).

**Mechanism (use it for any later content correction of formal items).**
- `scripts/formal-revisions/<policy>.json` lists every revised resourceKey with prior and new resourceVersion. `build_learning_manifest.mjs` reconstructs the prior versions and must reproduce e310 and 5bcdbb exactly; revised items move to the current release with `formalRevisionPolicyVersion` and `revisionOf`; everything else keeps its home release. `site/formal-scope-policy.js` holds `EXPANSION_FORMAL_RELEASE` and `FORMAL_REVISION_POLICY`.
- Do not change a vocabulary `type`: it is the manifest `questionType` and breaks the e310 reconstruction.
- The User Center must register the revision first (`yw-source-authority.js` formalRevisionPolicy and priorFormalReleases, `ywFormalItemIdentities`). Only one revision level is supported.
- Dialogue: `dialogue-source.js` passes the session's own stored vocabulary item (`frozenVocab`, memory only) to `handleDialogueOriginal`; `handleReadingVocabAttempt` grades a frozen session against it and `recordLearningInteraction` records the exact `revisionOf` identity. `build_dialogue_curriculum.mjs` adds `priorResourceVersions` to revised legacy formal items and `dialogue-legacy.js` treats them as the same unit.
- Language calibrations bound to a changed curriculum (lesson-1498, lesson-1711-p1) are re-bound with item-by-item proof (one-time script and evidence in the report folder); consumed calibration packets stay frozen and their regressions read `scripts/fixtures/dialogue-curriculum-calibration-frozen/`.
- Any content change moves the native graph digest: `scripts/native_content_audit_receipt.json` needs the owner's approval (re-signed 2026-11-04 「准，重簽」 to `adaa1a93…`).

**Acceptance (553, 13 Claude calls, 506,857 µ$).** New session lesson-1705-p2: corrected v04 「作客」 answered D, graded correct, evidence under `6ceed2f6`, UC accepted. Frozen session lesson-1499: revised v03 graded against its shown options, evidence under the prior e310 identity, UC accepted. 12/12 yw deliveries accepted after the hub release, 0 quarantine.

**Known.** lesson-1556 (氓) hits the APIS stream admission limit (contents JSON > 32000) by its third turn; YW logs it as `gateway_credential_rejected` (pre-existing). App content pointer unchanged since 2026-07-30.

## Current 2026-11-01 — r40: classical study-guide items in the paragraph reading, answered before they are shown (accepted)

**Accepted:** source `6b8c235`, Pages deployment `307566bf`, effective 2026-11-01T05:44:27Z, accepted 06:31:23Z; rollback to r39 `05965908` (artifact `/private/tmp/cf-task-yw-r38-20261031/yw-r39/.release/site`, digest `69359ed3…` = registered). On test account 553, lesson-1578 (10 Claude turns, 437,484 µ$): three words confirmed through their original choices; the guide then raised the 「之」 set item (虛詞) without its answer; an incomplete answer was recorded as attempt 1 (55, needs_revision, ineligible) with no reference or key feedback on the page; the complete answer as attempt 2 (96, passed, eligible); the item preserved, vocabulary track 9/17, lesson 55/100, and the achievement card showed the reference only then. Two option choices named by their text were not recorded (`choice_not_explicit`, the r22 rule). Status `20261101-yw-study-guide-dialogue`.

**Owner:** suen 2026-11-01 「做，其他我沒想到但可以優化的一併部署」 on `_meta/reports/operations/yw-study-guide-dialogue-20261031/DESIGN.md` (D1–D5 as recommended). Report: same folder, `REPORT.md`.

**Why.** No study-guide item (古今異義、虛詞、通假、句式、理解) had ever been raised in dialogue: the paragraph guide ordered words only, a study-guide draft was submitted only after every word, and the dialogue rule wanted the author to show the answer first. Dialogue-only ceilings were 61–92 per classical lesson (81 for the three without comprehension items; 12 lessons also lost the 20-point structure track).

**Change.**
- **Paragraph guide v2** (`yw-paragraph-guide-v2`): each item sits in the paragraph of the last sentence it quotes (script and punctuation folded), else in a closing 「通篇」 stage (193 items: 129 in paragraphs, 64 in 通篇; golden map `scripts/fixtures/study-guide-paragraph-map-r40.json`). Words and items are read in text order. An item is confirmed only by its preserved original record. An item whose answer an author turn showed, or tried three times, waits; one offered for three turns without an attempt moves to 通篇, where the least-offered item comes first. While a word question is open the focus stays on its word (r35).
- **先答後看** (`validateStudyGuideAnswer`, `yw-study-guide-answer-v1`): the author raises the item without its answer and records the student's whole turn with `studyGuideAnswers`. Admitted only when no earlier author turn showed the answer (whole reference folded, the existing line test for long references, a choice item's letters named as the answer) and the turn is not a copy of the author's words; three attempts; the same words are never graded twice. The unchanged original study-guide source then decides: answer key first, otherwise the author's grade under the original evaluator's rubric lines (`STUDY_GUIDE_GRADING_LINES`, prompt byte-identical). One source submission per turn, the study-guide answer first. The show-first draft is no longer taken in classical conversation; drafts saved before r40 still submit.
- **Page:** item chips and counts in the paragraph line; on a pass the achievement card shows the reference and explanation; a miss shows neither the reference nor the key's gap; a key that overrides the author is announced.
- **`formalStillOpen`:** live turns name demonstrated objectives whose rubric item (e.g. 初讀三詞) is still unrecorded, and POLICY asks the author to request the missing part (four real sessions had context demonstrated at 0 points; no backfill).
- **Shape:** an omitted `assessments` field is no assessment (all 13 retained `invalid_assessments_shape` turns since 10-22 had none); a single object is a one-item list; anything else is dropped with its shape and a bounded copy kept.
- **Notices:** a refused rubric item says what it still needs (「「初讀三詞」還沒有記下：…」) instead of 「下一輪可引用你先前的話補記」.
- POLICY v23: three added paragraphs; registered in `scripts/dialogue_calibration_scope.mjs` (`policyBridge.after` `f5dbe9f0…`).

**Unchanged.** Evidence rules of the original sources, answer keys, the study-guide evaluator prompt, weights and `lessonScore`, schema, bindings, budget, every stored record.

**Tests.** `scripts/test_dialogue_study_guide_r40.mjs` (14). Full suite on 2a7ea75: 109 files, 95 pass; the 14 failures are all in the r39 baseline set. Read-only mirror (production D1, 29 SELECT): all 53 sessions keep their score, tracks and objective statuses.

## Current 2026-11-01 — r39: student 8's forced self-rating corrected (accepted)

**Accepted:** source `b379402`, Pages deployment `05965908`, effective 2026-11-01T05:00:49Z; rollback to r38 `c4f6ed41` (artifact in the kept r38 release worktree, digest `f566858c` = registered). Status `20261101-yw-self-rating-correction`.

**Why.** suen, 2026-11-01: 「學生 8改正」. On lesson-1458 student 8 typed 「算了，我改成100分」 after r37 refused 「我給 76／100」「…調到 82／100」「我給 83／100」 eleven times; the stored self-rating 100 (`89cf9163…`) was not their rating.

**Change.** One `kind:'correction'` entry in `site/dialogue-retained-replay.js` (release `r39`). When student 8 next opens lesson-1458, the retained 「我給 83／100」 is re-checked and recorded as a new evaluation attempt through the ordinary original-task path (`retained_correction_saved`, mutation `yw-dialogue-local:<turn>-r39c`), only while the preserved record is exactly `89cf9163…` and still holds 100. The earlier record stays and is named as superseded; the score is unchanged (self-rating value never counts). The five r38 replays keep their ids (`…:r38-replay`).

**Tests.** Full suite 108 files with no new failure; `test_dialogue_scoring_r38` 14/14 (two correction tests). Offline end-to-end on a read-only mirror: evaluation#1=100 kept, evaluation#2=83 added, 100/100 unchanged.

## Current 2026-11-01 — r38: plainly given self-ratings and reading statements count; first-read replies always arrive (accepted)

**Accepted:** source `0d937fb`, Pages deployment `c4f6ed41`, effective 2026-11-01T04:31:33Z; rollback to r37 `81522fe8` (artifact rebuilt from `22972af`, digest equal to the registered one). On test account 553, lesson-1458 (three Claude attempts, 88,890 µ$): 「我已经通读完了你可以提问了」 recorded the reading item, 「…我给这篇 76／100。…」 recorded the self-rating, and 「我怎么拿到这个分」 got the lesson score (26/100) item by item; no refusal or misquotation notice. Status `20261101-yw-self-rating-and-reading-records`. The five replays run when each student next opens the lesson; verified offline end-to-end on a read-only mirror (one record each, idempotent: 9/1462 33→46, 37/1461 67→80, 41, 61, 63 on 1458 87→100).

**Why.** Real dialogues 10-24 to 11-01 (`_meta/reports/operations/yw-dialogue-scoring-20261031/ANALYSIS.md`, read-only): 9 students, 13 lesson sessions, 143 turns; 7 of the 9 lost credit or replies to server-side checks, not to their answers.
- `rating_not_explicit` refused 37 self-ratings such as 「我給 76／100」「60吧」「评分：85分。…扣掉的15分」; the author's reply had already acknowledged them. One student changed the rating to 100 to get past it.
- `reading_acknowledgement_not_verified` refused 「我已经通读完了你可以提问了」 five times.
- A classical first-read impression written before the third marked doubt made the source refuse `submit`, which discarded the whole turn (`reading_source_unconfirmed`): eight paid replies never reached the student.
- 13 of 16 score questions (「我怎么拿到这个分」「为什么不给我加分」) missed `SCORE_QUESTION`; the author said it could not read the score, and called the reading and self-rating points 不計分.
- About 25 of 31 「作者引用的…不是你訊息裡的原話」 notices were the student's own words in the other script.

**Change.**
- `explicitRating`: N分, N%, N／100, a bare-number clause (「85分」 after 「评分：」) or a whole reply that is only the number (「60吧」). The quoted words must hold one rating in a clause that gives it; every rating the student gives must agree unless the quoted clause states the change (「從 76 調到 82／100」); numbers in reasons do not count. Hedged, negated and conflicting ratings stay refused (「还是 78」 is still refused).
- `acknowledged`: 「通讀完」 added; a statement may share its sentence with a separate clause (「看完了，开始吧」) or run into an invitation to go on; negation, hypothesis and questions stay refused.
- Classical first read: `submit` with fewer than three marked doubts is refused as a part (`reading_summary_marks_required`), and any first-read action the source refuses drops only that part; the reply is always saved.
- `scoreAsked`: `SCORE_REQUEST` for short messages (≤ 80 characters): 滿分/加分/給分, or a question word near 分 (十分, 部分, 分析, 分成 excluded). POLICY v22 states the reading and self-rating points (registered as a reviewed delta in `scripts/dialogue_calibration_scope.mjs`).
- `unverifiedStudentQuotes` folds traditional/simplified script with `site/dialogue-script-fold.js` (2,886 ICU Hant-Hans pairs). Evidence quotes and displayed text are never converted.
- Student-facing notices for a refused self-rating / reading statement say which form is recorded.
- Owner-approved replay (`site/dialogue-retained-replay.js`; suen 2026-11-01 「連補記一起做」): five exact retained parts (63, 61, 41 on lesson-1458; 37 on lesson-1461; 9 on lesson-1462), pinned by session, student, objective and the quote's SHA-256. When that student next opens the lesson, the part is re-checked with the current validators and recorded once through the ordinary original-task path (`retained_replay_saved`, client mutation `yw-dialogue-local:<turn>-r38`). Student 8's stored self-rating (100) is unchanged: not decided by the owner.

**Unchanged.** Evidence rules, answer keys, weights, schema, bindings, budget and every stored record.

**Tests.** `scripts/test_dialogue_scoring_r38.mjs` (12). Offline replay on a read-only mirror: of the retained refusals, every plainly given rating and reading statement passes under r38; the 10 「还是 78」-type refusals still fail. Script folding leaves 7 of 31 attribution notices, all genuine paraphrases.

## Current 2026-10-24 — r37: the Claude-written 尚友 conclusion (accepted)

**Accepted:** source `22972af`, Pages deployment `81522fe8`. On test account 553, lesson-1693 (百合花):
- the first 尚友 conclusion ever saved on YW, written by Claude with one attempt (98,359 µ$) and nothing refused;
- the lesson is complete.

Status `20261024-yw-claude-first-self-study` (r36 and r37).

**Finding.** r36's first Claude-written conclusion (test account, lesson-1693) was refused with `unverified_conclusion_history`. It named an earlier record that was not a preserved objective of its domain; the free-pool schema used to restrict those ids.

**Change** (`validateConclusion`):
- **Tolerated:** unverifiable earlier-record ids are dropped, a domain keeps its first verifiable evidence, and over-long `studentSummary` or `finding` is clipped.
- **Still strict:**
  - quotes are verbatim and within 60 units;
  - the change and stance references must verify;
  - all five domains must appear, once each;
  - a domain with nothing verified refuses the conclusion;
  - `readyForShangyou` is required.

**Rollback.** r36 `83772795`.

## Current 2026-10-24 — r36: Claude first, 尚友 through Claude, no teacher review (accepted)

**Accepted:** source `8b18d87`, Pages deployment `83772795`. On test account 553:
- one Claude attempt per dispatch;
- no teacher wording;
- the first Claude-written 尚友 conclusion, which r37 then makes acceptable.

**Owner direction (suen, 2026-10-24):** "調整為免費池只做Claude完全耗盡後的備用，該結語就給，確保用戶體驗。真出現耗光我會補充付費的Gemini apikey進入項目。不要設置任何教師審閱等環節，這些線上項目就是學生自主學習的平台。"

**Changes**
- **Free pool only after Claude is exhausted** (`requestDialogueBudget`).
  - A Claude-primary budget sends `providerAttemptLimit` 1 per dispatch. The logical turn keeps 3, and the reserve is unchanged.
  - APIS counts its Claude attempt against that limit, so a failed Claude attempt is not followed by free-pool attempts in the same call.
  - The one-time learner retry (automatic) goes back to Claude.
  - The gateway skips Claude only when its credit is exhausted or unavailable; then the one attempt goes to the free pool.
  - APIS is unchanged.
- **尚友 conclusion.** On the Claude-first path no source-option schema is sent: the Claude adapter cannot take `$defs`/`anyOf`, so the conclusion used to go only to the free pool. `validateConclusion` decides, as before.
- **No teacher review**
  - POLICY v21 drops the review outcome from the author's choices.
  - `projectState`:
    - An old-rule review, or any 尚友 review, reopens.
    - Calibration or source holds, and later unsettled reviews, become optional practice (`requiredForCompletion: false`, `reviewPath: optional-practice`).
    - `historical_review` counts as done for 尚友 readiness.
  - **Page:** no teacher wording, and the request-review button is removed. The endpoint stays for old exports.

**Rollback.** r35 `d94fdbf8`. No configuration change.

## Current 2026-10-24 — r35: the dialogue from the student's side (accepted)

**Accepted:** source `29fd0b6`, Pages deployment `d94fdbf8`, effective 2026-10-24T02:14:37Z. Status `20261024-yw-student-side-dialogue`.

**Acceptance on test account 553** (3 turns, 156,836 µ$):
- **Reopened word.** 所以 had been held in review under the old rule. It reopened, came back as attempt 2 after 极 was finished, and was credited.
- **Chinese reply.** On lesson-1494, García Márquez replied in Chinese with no bookkeeping words.
- **`output_shape`.** It shows the visible reply is about 20–28% of each turn's output.

**Owner direction (suen, 2026-10-24):** "從學生視角思考如何提升對話學習體驗，核驗也要確保效度。需要做的調整都批准你執行，寫好更新記錄即可。"

**Findings** (real students, 10-21 to 10-24, read-only; full numbers in the report):
- **Wrong language:** 40 replies to Chinese students came in Russian, English or Spanish first.
- **Bookkeeping talk:** 115 of 375 replies narrated scoring or records.
- **Parked reviews:** `review` items never resolve. The next-step logic skips them, and the teacher view has no cross-account access.
- **Classical first read:** 6 of 9 classical sessions stayed at 0/100 in the first read.
- **No reply:** 12 of 387 turns got no reply, and the page said nothing when no retry was left.

**Changes**
- **POLICY v20**
  - **Language.** Foreign authors speak Chinese in the voice of the textbook translation. At most one short original phrase, with a Chinese explanation.
  - **No bookkeeping in the reply.** The reply does not mention records, submissions, backends or whether something scores. A result, or a formal score, may still be said in one natural sentence.
  - **First read.** Marks and the summary are recorded one per turn, from the student's own words.
  - **Reopened items** (`reopenedFromReview`) are brought back and credited normally when completed.
- **`oldRuleReview` / `reviewReopenable` / `projectState`.** A `review` recorded before policy v19, which the evidence rules could still turn into `demonstrated`, projects as `needs_practice` with `reopenedFromReview`. Reviews under v19 and later keep their meaning: an uncertain reading, or a source or calibration hold. "Could still" means there is no pending calibration on the language item or vocabulary item, and no pending source check. Calibration holds, `demonstrated`, `preserved` and historical review are unchanged, and nothing stored is rewritten.
- **`plannedQuestion`.** A word question held in such a review gets a fresh, unhinted attempt, bounded by `LIMITS.maxAttempts` (3).
- **Paragraph focus.** While a question is open, its word stays the paragraph focus. A reopened earlier word waits until the open question ends, so the author and the server never point at different words.
- **First-read progress.** `readingGate` (initial_reading) carries `marks`, `marksRequired` and `summaryWritten`. The page shows 已記下疑點 N／3 · 初讀感受已寫／未寫.
- **Recovery.** `CLAUDE_JSON_INVALID` is retryable on the same terms as `CLAUDE_TRUNCATED`.
- **No-reply note.** When no retry is left, the page says the words are saved and the student can simply continue.
- **`output_shape` event per turn:** `replyChars` against `totalChars` and the size of each field.

**Not changed, follow-ups:**
- **尚友 conclusion.** It still uses the free-pool-only schema, so the owner's scheduled gate windows stay valid.
- **Per-turn attempt split.** The two dead free-pool attempts still use up the retry; fixing that needs an APIS or budget-policy change.

**Rollback.** r34 `7fd7e5c9`. No configuration change.

## Current 2026-10-24 — r34: a correct but incomplete answer is needs_practice, and its follow-up can finish the word (accepted)

**Accepted:** source `09f3665`, Pages deployment `7fd7e5c9`, effective 2026-10-24T01:02:47Z. Status `20261024-yw-incomplete-answers-keep-going`.

**Acceptance on test account 553** (2 turns, 87,279 µ$):
- **Turn 1.** The answer was the meaning of 信 only. It was recorded as `needs_practice`, not `review`. Its original choice was recorded as correct (+2 points), and the author asked for the missing rewrite and basis.
- **Turn 2.** The follow-up was accepted with no rejected part, and the next word, 极, followed.

On that account 所以 stays in teacher review from the r33 turn, which was recorded under the old rule.

**Owner decision (suen, 2026-10-24):** "tell the author that an answer that is right so far but incomplete (no option chosen yet, or missing its explanation) is needs_practice with a follow-up question, and review is only for uncertain or calibration cases."

**Changes**
- **POLICY v19.** These are `needs_practice` with one focused follow-up asking for the missing step:
  - a correct but incomplete answer;
  - an answer that is right only after a hint.
  `review` is only for the following:
  - the author truly cannot tell what the student means;
  - `calibrationStatus` is not accepted;
  - the source is still being checked.
- **Original item kept on offer** (`finishTurn`). `needs_practice` moves the word's question to `needs_reformulation`. Before r34 the word's original item was offered only while a question was issued, so the follow-up answer giving the option could not be recorded. Now the word under remediation keeps its original item on offer, and a correct choice preserves the original. The paragraph guide then confirms the word and plans the next one.
- **Dropped remediation.** A remediation whose word is already preserved is dropped.

**Unchanged:** dialogue credit, original records, evidence rules and the answer key.

**Rollback.** r33 `a6f8589f`.

## Current 2026-10-23 — r33: a word confirmed by its original choice settles its open question (accepted)

**Accepted:** source `3a96eb0`, Pages deployment `a6f8589f`, effective 2026-10-23T17:02:46Z. Status `20261023-yw-evidence-quotes-and-word-flow` (covers r32 and r33).

**Acceptance on test account 553** (2 turns, 87,719 µ$):
- The stale 次 question settled (`settledBy: original_answer`).
- The next answer was bound to the new 所以 question and assessed.

**Open owner decision.** The author labels an incomplete vocabulary answer `review`, for example one that has not yet chosen the original option. That parks the word for teacher review instead of letting the student finish it: since 10-20, three of the five real-student vocabulary `review` outcomes were of this kind. The policy currently allows `review` or `needs_practice` here, so changing it changes what goes to teacher review.

**Found in the r32 acceptance** (test account, lesson-1578): at 16:13Z the correct original choice of 次 was recorded, but the same turn's dialogue assessment was refused (the punctuation case fixed in r32). The 次 question stayed `issued`. The paragraph guide had already passed 次, so the next answers, about 所以, were all bound to the 次 question; no dialogue credit was possible for them, and the author declined to grade. The same happens whenever a correct original choice (r30's same-turn item) comes with a refused or absent dialogue assessment. Production at 16:5xZ: only the test account's session was affected.

**Change** (`finishTurn`, `originalSettles`): in a conversation turn without a dialogue answer to the open question, the question is settled (`state: mastered`, `settledBy: original_answer`, guarded by `state='issued'`) when its word's original item was answered correctly in this turn or is already `preserved`. The next planned question is then the guide's next open word.

**Unchanged:** dialogue credit, original records, evidence rules and the answer key.

**Rollback.** r32 `643f4fff`.

## Current 2026-10-23 — r32: quotes that differ only in punctuation; paragraphs named by their opening words (accepted)

**Accepted:** source `5087b7a`, Pages deployment `643f4fff`, effective 16:43:34Z. Acceptance on test account 553:
- the page label reads 「是日也」一段 · 進度 2／4;
- one v18 turn (61,658 µ$) used no paragraph numbers;
- the retained 16:13Z rejection re-checks as demonstrated under r32 (r31 refused it); nothing was written.

**Found in the r31 acceptance** (16:13Z, test account): a correct assessment of 次 was refused as `unverifiable_evidence`. One passage quote read 「引以为流觞曲水,列坐其次」 with an ASCII comma, copied from the item's source sentence; the passage has 「，」. 291 of the 801 vocabulary source sentences differ from their passage only in punctuation or spacing, and `unverifiable_evidence` was refused 11 times from 10-22 to the find.

**Changes**
- **`site/dialogue-quote.js`** (`yw-quote-span-v1`): `verbatimSpan(text, quote)` returns the quote unchanged when it occurs as written. Otherwise it locates the quote with whitespace, punctuation and symbols folded away (at least two characters) and returns the exact span of the text.
- **Assessments** (`validateProposal`) and **conclusions** (`validateConclusion`) store that span for both the student quote and the passage quote. Every stored quote is still verbatim from the student or the passage; different words are still refused.
- **Paragraph names.** Each guide paragraph carries `opening` (its first clause, at most 8 characters, e.g. 「是日也」). POLICY v18 tells the author to name paragraphs that way, not by number or passage id: lesson-1578 has a picture caption as `p1`, so the page's 2/4 and the author's "third paragraph" disagreed. The page shows 「是日也」一段 · 進度 2／4.
- **Unchanged:** reading-evidence, original-answer and study-guide student-quote checks. None of their quote codes was refused in the data, so they still need an exact match.

**Rollback.** r31 `d829c588`. No configuration change.

## Current 2026-10-23 — r31: wiser dialogue that does not fail (accepted)

**Accepted:** source `7d18a38`, Pages deployment `d829c588`, effective 2026-10-23T16:08:31Z, accepted 16:16:39Z (two labelled turns on test account 553: turn B read 12,193 cached tokens at −39% cost, ledger exact). Status `20261023-yw-wiser-steadier-dialogue`.

**Owner direction:** avoid failed or stalled turns; never lose data; correct from saved data after fixes; author voice as teacher and friend with the odd joke; output up to about 6,144 tokens; quality first, resources used where they work.

**Changes**
- **POLICY v17**
  - The author speaks in the voice of their own works, as teacher and friend, with well-judged humour.
  - Wise: real insight, no lowered level, no explanation cut to save words.
  - The r30 reply-length cap is removed. Evidence quotes stay short.
- **Prompt cache.** On the Claude-first path `promptParts` sends the same prompt as three byte-identical parts (policies / lesson source / turn data) with `cacheBreakpoints [0,1]`. APIS `c210da8` caches them: reads cost about 0.05× input and 5-minute writes 1.25×.
- **Cost.** `reconciledCost` uses the gateway-priced `costMicros` when it lies within the attempt's bound.
- **Budget policy v6:** `maxOutputTokens` 6144, reserve 141,440 µ$. The pool is unchanged (`claude-promo-yw-20261021`, US$105).
- **Timing:** `LIMITS.timeoutMs` 90 s (APIS yw stream deadline 78 s with a 60 s Claude window); in-flight and abandoned windows 120 s.
- **Automatic retry.** A turn with no reply at all is re-dispatched once automatically. The server still allows exactly one re-dispatch.
- **Retention.** `proposal_parts_rejected` keeps the exact rejected parts (`retained`, ≤ 24,000 characters, `yw-rejected-retained-v1`). They are re-checked only by an owner-approved correction; nothing is credited automatically.

**Rollback.** r30 `0913aa58`. The project-level production variable `YW_DIALOGUE_BUDGET_JSON` must be restored to v5 by PATCH: a deployment rollback does not revert project configuration (r5 precedent).

**Evidence:** `_meta/reports/operations/yw-resilience-20261023/`.

## Current 2026-10-23 — r30: classical close reading paragraph by paragraph, with an immediate word achievement

**Accepted:**
- Source `b3c2b3e`, Pages deployment `0913aa58-1e6f-43e1-b9ba-97cfb983751a`, effective 2026-10-23T15:06:16Z; rollback is accepted r29 `3249541b` (artifact digest `915ff448`).
- Labelled acceptance on test account 553:
  - lesson-1578: 修 demonstrated, the original answer recorded in the same turn, achievement card +1 (26/100), stable on reload, no duplicate.
  - lesson-1743-p1: the author guided the first read and gave no grade.
  - 2 Claude attempts, 111,282 µ$.
- Public record: Status `20261023-yw-classical-paragraph-reading`.

**Problem (production data 2026-10-23, 37 sessions, read only):** long conversations earned little or nothing, worst in classical lessons.
- **First read:** 6 of 11 classical sessions never passed it, but the author kept grading. Each grade was refused (`classical_first_read_required`), and the notice told the student to cite their words again next turn. One session had three such refusals in 33 minutes.
- **Vocabulary track:** students who had confirmed all 12–13 words still showed 0/30, because the track paid nothing until every study-guide item was also done.
- **Question order:** vocabulary questions came in a random order (`sha256-session-v1`), detached from the text.

**Change (POLICY v16, score rule `legacy-track-weights-v2`, guide `yw-paragraph-guide-v1`):**
- **Paragraph guide** (`site/dialogue-paragraph-guide.js`): each required word sits in the first of its source paragraphs that contains its source sentence. The focus is the first paragraph with an open word.
  - A word is confirmed only by server-verified evidence: a demonstrated dialogue assessment or a preserved original answer.
  - Review or pending-calibration words wait; they never block the next word.
- **Question order:** classical planned questions and the `question` action follow text order (`paragraph-order-v1`).
- **Author context:** live turns pass the focus as `paragraphGuide`. Historical reconstructions and calibrations do not, so their prompt shape is unchanged.
- **Author rules:**
  - Before the first read, no formal grade, original evidence or word credit; the author guides the first read in their own voice.
  - In close reading, one paragraph at a time: the student infers the word from context, the author confirms at once and draws out the word's weight in the paragraph in their own style. No lowering of the level, no glossary dump.
- **Reading-gate notice:** says what unlocks the record and that nothing has to be rewritten.
- **Vocabulary track:** each confirmed word or study-guide item earns its share at once, `floor(weight × confirmed / total)`. The full weight still needs every original answer, every guide item and, for classical texts, no unresolved first-read mark; until then the track stays at most one point short.
- **Page:**
  - paragraph progress line (paragraph n/N · words in this paragraph · whole text);
  - an achievement card when the server confirms a word, with the points it added;
  - item progress on the vocabulary track.

**Unchanged:** evidence rules, answer keys, the original A+ gate records sent to the User Center, schema, bindings, caps and budgets.

**Also in r30** (from the 2026-10-23 audit):
- **Original word item offered in the same turn.** `questionVocabularyTask` offers the word being asked as its original answer-key item.
  - Since 10-20, `vocabAnswer` (an A+ gate item) fell from about 30 a day to 0–3.
  - The item was offered only after the dialogue had confirmed the word, but the planned question is that same item.
- **Short evidence quotes.** Each quote is the shortest decisive span (usually within 60 characters), and the JSON stays compact.
  - On 2026-10-22/23, Claude's first attempt failed on about 3% of turns: 4 were cut at the 4,096-token output cap and 8 were invalid JSON.
  - The free fallback answered once in about 15 tries, so those students got no reply.

**Open (not in r30):**
- Study-guide items: none completed in dialogue since 10-19.
- Free-pool health.
- Claude JSON robustness at APIS (structured output) and the 4,096-token output cap (budget policy).
- The roughly 3% of turns with no reply.

Details: `_meta/reports/operations/yw-classical-paragraphs-20261023/AUDIT-20261023.md`.

**Effect on the saved sessions** (local reconstruction with the r30 code; no writes): 24/lesson-1477 40 → 51, 25/lesson-1474 25 → 36, 8/lesson-1499 75 → 97, 75/lesson-1498 25 → 46. Sessions still before the first read stay at 0 until it is done.

**Tests:** `scripts/test_dialogue_paragraph_guide.mjs` (6).
**Evidence:** `_meta/reports/operations/yw-classical-paragraphs-20261023/`.

## Current 2026-10-21 — r16: self-rating evidence carries the formal manifest lineage (User Center quarantine fixed at the producer)

Defect (found in the r15 end-to-end proof, test account 553): both 篇目評價 self-ratings on added-formal-scope lessons (lesson-1717-p2 2026-10-20T13:54Z, lesson-1693 2026-10-21T08:25Z) were quarantined by the User Center as `event_contract_invalid`; reproduced locally against UC `origin/main` `c7993ab` as `resource lineage identity mismatch`. Since UC `1c82415` (live from the UC release of 2026-10-20T00:55Z) the hub verifies `sourceVersion` / `sourceReleaseId` / `canonicalUnitId` / `resourceVersion` / `mappingVersion` together for every item of its current formal manifest (`yw-e8a6b72248be1cd8`, added scope `yw-formal-scope-20261013-v2`: 764 items, 88 of them `evaluation`). `evidenceVersions` in `site/learning-evidence-source.js` stamped the evaluation item with the formative competency release (`yw-formative-f82a87ce55c0063c`, `yw-formative-learning-mapping-v1`) while `canonicalUnitId` / `resourceVersion` came from the formal item — a mixed lineage. The 242 self-ratings accepted up to 2026-10-19 were on the 101 original (e310) evaluation items, which have no `formalScopePolicyVersion` and pass the looser check.

Fix (r16): a manifest item that names its own `sourceReleaseId` / `canonicalUnitId` / `resourceVersion` uses the formal-manifest lineage branch (current release → `manifest.manifestVersion`; prior release → `priorReleases[].manifestVersion`). Process interactions without a formal item (`lessonOpened`, `readAcknowledged`, `lessonCompleted`, study-guide and first-read work) keep the formative lineage. The self-rating remains `self_report` / `none` / `non_scoring` with null score fields; `dimensionKey reflection`; nothing changes in the User Center. Tests: `scripts/test_learning_evidence_contract.mjs` (added-scope lesson-1693 lineage, original-release lesson-1458 lineage, `readAcknowledged` formative lineage).

Quarantined events: UC attempt claims are terminal (`learning_evidence_attempt_claims` `claim_kind = 'quarantined'`), so the two rows (`leq_5e9905d6…` / `be23f1b6`, `leq_f5974fab…` / `4ec62472`) are **disposed, not replayed**: both belong to the designated test account and carry no learner meaning; a replay would need a new source-owned attempt through `scripts/learning_evidence_replay.mjs` with an owner decision and a new reason code. No real student's self-rating was quarantined (UC `learning_evidence_quarantine` for `yw` holds only the 350 historical `academic_year_invalid` rows plus these two).

Verify a self-rating reached the centre (read-only): YW D1 `SELECT source_event_id, central_disposition, json_extract(envelope_json,'$.sourceReleaseId') FROM evidence_outbox WHERE json_extract(envelope_json,'$.interactionKey')='evaluation' ORDER BY id DESC LIMIT 5` must show `accepted` with `yw-release-…` (not `yw-formative-release-…`) for added-scope lessons; UC D1 `SELECT evidence_id, eligibility_status FROM learning_evidence WHERE source_event_id = ?` returns the row with `non_scoring`. Release evidence and readback: `_meta/reports/operations/apis-yw-takeover-20261019/releases-20261021/YW-SELF-RATING-LINEAGE-20261021.md`.

## Candidate 2026-10-20 — r6: execution contract, complete reply within the gateway window, root served directly (local, not released)

Branch `claude/yw-r6-complete-20261020` on r5 `5dd255a` (execution contract `?execution=`, complete account export). Changes: `LIMITS.timeoutMs` 20 s → **65 s** (the gateway lane for the Claude-first yw stream is 60 s: Claude window 40 s + free fallback; the 20 s abort cut every long structured reply before the fallback could answer — evidence turns `d2999aba`/`4b5fa833`, 2026-10-20 09:35/09:39Z, `response_unconfirmed` at 20.0 s while the gateway log shows the Claude attempt ending with `MAX_TOKENS` at 17.3 s); the in-flight pending window and the abandoned-call reconciliation cutoff move to 90 s so a call inside its window is never reconciled as abandoned; `GET /` fetches the clean asset `/dialogue` (200) instead of `/dialogue.html` (Pages answered that with a 308 that reached the browser and broke the WeCom preflight of the homework link); production var `YW_DIALOGUE_BUDGET_JSON` **v3**: `maxOutputTokens 4096`, `reserveMicros 104960` (= 32,000 × 2 + 4,096 × 10 µ$) — 4,096 tokens complete inside the 40 s Claude window at the observed ~130 tokens/s (31 s), the 1,800-character reply plus assessments fit (~3,000 tokens), and a longer answer ends as `CLAUDE_TRUNCATED` with the explicit retry instead of a silent 40 s window cut. Requires the gateway candidate `6db8fe5` (admission bound = tier cap for the claude-primary opt-in; production still refuses above 2,400 until it is accepted) to be live first. Not released; see `reports/operations/apis-yw-takeover-20261019/CONSOLIDATED-REQUEST-20261020.md` §REQUEST-1300Z.

## Current 2026-10-20 — author dialogue open to all students; Claude first with the free Gemini fallback

Production (Pages `yuwen-course`): deployment `a8fd6719` from `f98adbf` (= `1a99885` + open vars), effective 2026-10-20T06:20:30Z, accepted in `platform/release-authority.json`; Status record `20261020-yw-author-dialogue-all-students`. `GET /` is answered with a 308 to `/dialogue` for every visitor (the Worker fetches `dialogue.html`; serving `/dialogue` directly is the next small change); the legacy site stays at `/?view=legacy` and is byte-identical. Rollback: previous accepted `56c22d67` (`1a99885`, scoped), artifact `d81cd0b5…` at `/private/tmp/cf-task-yw-full-release-01a14cdd/r1e-artifact-1a99885/.release/site`; forward data (D1 dialogue tables, learning interactions, outbox) is never restored over.

Production vars (`[env.production.vars]`): `YW_DIALOGUE_ENABLED="true"`; `YW_DIALOGUE_PROVIDER_ATTEMPTS="3"`; `YW_DIALOGUE_BUDGET_JSON` policy `yw-claude-primary-gemini-fallback-v1` — `primaryModel claude-sonnet-5-5` (US$2/US$10 per million), fallback `gemini-3.8-flash` (free), `maxInputTokens 32000`, `reserveMicros 88000` per primary attempt (fallback attempts reserve 0), caps `globalDailyMicros 20000000`, `userDailyMicros 2000000`, `lessonLifetimeMicros 4000000`, `validUntil 2026-11-09T22:00:00Z` (one hour before APIS period `claude-promo-20261017-p1` ends; renew with the next credit period or the dialogue refuses new calls while saved text and reading stay available). No acceptance-scope vars.

Gateway contract: the Worker sends `tier: "claude-primary"`, `model: gemini-3.8-flash`, `providerAttemptLimit 3`; APIS (A4, version `1b37e849`) runs one Claude attempt first and relays the answer as a single delta; `done.model` is the serving model and `providerAccounting.attempts[0]` the Claude attempt. The validator (`site/dialogue-stream.js`) accepts the primary model on attempt 1 and the fallback afterwards; costs follow the model that produced the usage (`site/dialogue-budget.js`); a failed Claude attempt counts as retryable for recovery.

Recovery controls (owner direction 2026-10-20): a completed reply rejected at finish validation is retained with `stage`/`code` and may be regenerated once by an explicit learner action under the three-attempt policy; a turn whose attempts all ended before any output offers 再試一次取得回應 (`replyRetry`, `continue` with `partialDigest ""`); nothing retries silently; the budget counts unresolved calls at their reservation (`SUM(COALESCE(accounted, reserved))`) until the UTC day ends.

Evidence: `_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/formal-release-fable-20261019/` (`REPORT-ALL-USER-RELEASE-20261020.md`, `acceptance-findings-r1e.json`, receipts r1b-2/r1c/r1d/r1e/r2). Known follow-ups: the retry notice renders above the turns; revision/structure/evaluation flows not yet exercised end to end on the Claude route.

## Current 2026-10-19 — state-aware prerequisite before isolated publication

The local `scripts/dialogue_mode_preflight.mjs` prepares one bounded SELECT that returns the complete preserved call ledger and the latest three lesson sessions under the exact source student/User Center mapping. It does not perform transport, credential access or writes. Before registration, its verifier compares the full historical ledger, approved frozen/source digests, affected session/revision and exact projected curriculum. Drafts, issued questions, inflight work, partial responses, conclusions or historical completion stop before publication. A session may be absent only when explicitly allowed; absence from a call ledger is never used as proof. The post-deployment verifier rechecks session/revision/source/history pagination against this preflight before any send.

32 focused tests pass, including actual read-only SQLite execution, preservation of unknown costs, missing/changed ledger rows, owner mapping, all six blocking states, incorrect source pins and post-preflight drift. Runtime source is unchanged from the160-check source-material candidate; exact site-tree identity binds its existing artifact. Source-only published pins remain distinct from preserved-session pins. No external request, source push, activation, model or deployment occurred. A new explicit finite proposal must bind the current candidate and budgets; consumed approvals are immutable. Full189 and real mode/cache/central/My/browser/formal acceptance remain incomplete. Exact proposal/checks: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/state-aware-proposal-01a152aa/README.md.

## Historical 2026-10-19 — verified source metadata for future turns in preserved sessions

A backend regression using the exact historical modern curriculum from Gitc75e71b reproduced missing reader provenance. `dialogue-session-source.js` now adds only absent source inventory/material metadata when lesson/author/source, full passages/annotations, language items and every current objective/rubric match. New formal objectives must already have passed the existing future-answer policy. It never replaces stored curriculum_json, objectives, rubrics, persona, version or scores. A separate sessionSourceProjection records original/effective/published digests and exact supplementary fields; actual prompt provenance and saved context events carry it. Different or incomplete source evidence remains unchanged for review.

Completed work, drafts, issued questions, inflight or latest partial/unconfirmed responses retain the prior contract. The extra issued/partial guard applies to sessions missing source inventory. Repeated GET creates no learning rows; ordinary sends preserve prior rows and idempotency.160 focused checks pass including actual local backend source-context readback, preservation cases, source/rubric tampering, existing recovery, original A-plus/A-F/formal boundaries and context-prefix behavior. The older aggregate vocabulary objective remains intact and is assessable with its original criteria; its empty item list was not proof of a deadlock and was not removed.

The offline compatibility inspector mirrors the new projection and still distinguishes a historical contract from the published one. Current published sample pins are unchanged, but cannot authorize the preserved modern projection: a fresh finite plan must bind its actual effective digest and current server-owned completion/unfinished state. A historical-source continuation does not establish all new-source acceptance. No network/auth/model/push/deployment/registry/central writes occurred. Full189 and all real complete-mode/cache/central/My/browser/formal/Status gates remain open. Exact candidate, regression, build and cleanup evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/session-source-projection-01a152aa/REPORT.md.

## Historical 2026-10-19 — inspect the preserved session before another sampled-mode activation

The offline helper `scripts/dialogue_session_compatibility.mjs` compares the actual frozen lesson contract with the current published projection. It follows the runtime order of future-only formal task additions, the exact supplementary-lesson disposition and calibration. Completion/pending state must be explicit; unknown state reports all four branches and cannot silently select a convenient one. It returns both exact pins, missing/changed objectives and remaining source differences, but grants no execution authority. The published mode plan now explicitly marks session compatibility unverified. Before preparing another activation, use current server-owned session state and independently bound source evidence; an inventory plan alone cannot establish the effective learner contract.

`validateSessionSnapshot` accepts normal calibrated public projections after exact source/owner/version checks, protects unfinished work and compares supplied prior visible turns. Full ledger preservation, pagination and actual source-to-central/My acceptance remain separate requirements. The consumed executor that previously rejected `resumeCurriculum` is preserved as historical evidence, not reused.

74 focused checks pass. Applying the helper offline to the saved real ledger finds two distinct lesson contracts: poetry1498 matches its calibrated published source; modern1717-p2 remains frozen at an older version. Its future-only branch appends five original formal requirements, but still differs in source provenance, material structure/persona and a historical-only vocabulary objective. Re-pinning the older version alone cannot establish current-source acceptance. No historical curriculum, answer, grade, call or pending state has been changed. A current modern snapshot and state disposition are still missing; absence from the call ledger does not establish that another lesson has no session.

This change is local preparation tooling only. No Worker runtime change, build, network/auth/provider/push/deployment or registry mutation. The last isolated transaction is terminal and rollback-confirmed, with formal YW/APIS preserved, management111/114 (all3 remaining protected A1), publisher643, logical35/provider34 and unknown588000micros. Full189, real complete-mode/cache, central receipts/My reload, compatibility and formal go/no-go/Status remain incomplete. Detailed local evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/session-compatibility-01a152aa/REPORT.md.

## Historical 2026-10-19T03:49:55.140405+00:00 — nine required language calibrations locally projected; complete-mode acceptance pending

The remaining six Quanxue1711-p1 language items now have a private exact-source calibration supplement, based on15 existing accepted cases. Recovered er-independent attempt3 and er-misconception attempt4 retain their own execution sources, expired historical windows, original failed receipts, accounting and reviews; no attempt was replayed. The verifier now reconstructs each exact historical recovery prompt before comparing the reviewed current-policy delta.16 tampering checks reject altered/missing failed receipts, recovery authority, usage, costs, prompts or semantic review bindings.107 focused local tests pass, including both poetry and classical frozen-session preservation. An initial classical fixture wrongly prohibited newly issued questions; it was corrected to require all historical rows unchanged while permitting the intended next question.

Calibration provenance is scoped to the exact matched lesson entry. Adding an independent lesson leaves the previously used poetry1498 supplement and its interrupted-call disposition byte-for-byte unchanged. The original1498 manifest entry is preserved. Existing selected three-genre mode plan pins remain identical. All189 curricula were checked:9 required language items now locally calibrated,0 required items still pending;69 source-evidence supplemental items keep their existing deferred status and are not newly accepted. Static curricula, versions, old scores, drafts, questions and completion records are unchanged. A supplement is not student mastery or new-prompt provider quality.

Full189 plus the newer representative complete-mode amendment remain controlling. Prior isolated operation remains terminal, second-turn cause UNKNOWN, rollback/counters/budgets unchanged. No network/auth/provider/push/deploy/registry/central writes. Real complete mode, cache/latency/cost, central accepted receipts/My reload, compatibility, fresh finite isolated approval, formal YW/APIS/UC go/no-go and Status remain open. Next consolidate the exact new candidate, preserved baselines and unresolved requirements into a concrete finite isolated proposal; do not replay historical case23 or restore old28/207 quotas. [Evidence, exact source/build and closeout](/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/remaining-calibration-01a15214/REPORT.md).

## Historical 2026-10-19T03:39:44.464135+00:00 — exact-source calibration projection preserves frozen learner records

A private source-controlled calibration manifest now projects the three previously verified poetry1498 language statuses into the effective server curriculum. It is generated only after the six original readbacks and accepted semantic reviews pass the scoped historical verifier. Exact projected curriculum digest, version and item digests must match; source drift remains unmodified. Static curriculum JSON, curriculum versions and stored session snapshots remain unchanged. The supplement supplies no student mastery, score or completion: new independent evidence and every existing rule still apply. Earlier review questions remain preserved; a pending-calibration review can receive a new independently issued question under the verified supplement.

The prompt and per-turn source-context evidence carry the calibration manifest/inspection/item digests. Existing questions retain their original criteria; only their current prompt projection identifies the new calibration status. Interrupted calls retain their recorded disposition: an older call without a supplement continues without it, a matching supplement is preserved, and changed evidence blocks before dispatch. GET creates no learning facts. New sessions store the original source contract.105 focused checks pass after reproducing the frozen-session gap, including old words/drafts/questions/scores, unchanged source snapshots, independent-mastery checks, continuation and original source grading.

New sampled plan CLI uses `prepareCalibratedModeSample` (v4) so the fresh transaction pins the same effective curriculum used by runtime admission; `baseSourceDigest` and calibration digest remain separately visible. `prepareModeSample` and `loadModeCurriculum` still describe the base release projection for historical/read-only comparisons; do not use their base digest as a new runtime pin. No prior plan, consumed packet or transaction is rewritten.

This is local implementation, not new model-quality or publication acceptance. Full189 and the newer few-sample amendment remain controlling. Complete-mode quality/cache, central/My, compatibility, fresh finite isolated approval, formal go/no-go and Status remain open. Terminal prior transaction, unknown second-turn cause, rollback and all counters/budgets are unchanged. No network/auth/provider/push/deploy/registry writes. Exact source, build, source bridge and closeout: [calibration-projection-01a15214/REPORT.md](/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/calibration-projection-01a15214/REPORT.md).

## Historical 2026-10-19T03:30:03.934735+00:00 — scoped historical calibration verified; local proposal only

Six existing real calibration cases for poetry1498's three required language items now verify offline without changing their original source, prompt, raw receipt, usage, accounting, owner, expiry or semantic reviews. The provider source is `2bd882345cdaab319157905a7de160f374c3e1f0`; the separately pinned offline checker `de20dcd4f963cf82d42d39bf0b965006c973a81f` includes the previously approved deadline correction. Both Git snapshots and their input hashes are retained. Current fixtures differ only by the exact reviewed shared-policy delta; the current validator returns the same verdicts. This does not establish provider quality under the new prompt.

The new offline helper requires every original case for each explicitly selected language objective, including negative cases, and accepted case-bound semantic reviews. It emits an unapplied proposal only. 17 focused tests pass, covering incomplete/duplicate scope, substituted owner/source/receipt, unknown cost, expired records, rehashed tampering and missing or premature reviews. No curriculum status, learner session or deployment changed. Before any application, resolve version-safe calibration propagation for existing sessions without rewriting their original curriculum or history. Full189 scope and the newer representative complete-mode amendment remain controlling; fixed28/207 quotas do not control this scoped prerequisite.

Formal release remains NO-GO. Real complete mode, current-prompt model quality/cache, central accepted receipts and My ordinary reload, compatibility and formal/Status acceptance remain open. Latest isolated transaction remains terminal and its second-turn cause UNKNOWN. Counters101/104(A1three), publisher613/615phase/1669overall,35logical/34provider,unknown588000micros,paidallowance0 and original paid expiry2026-10-14T12:00Z are unchanged. No network/auth/provider/push/deployment/registry writes occurred. [Current evidence and next atomic step](/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/historical-calibration-01a15214/REPORT.md).

## Historical 2026-10-19T03:13:33.890798+00:00 — local new-transaction boundary; candidate preparation only

Local-only isolated admission v2 can bind a separately approved transaction to its exact authority digest and freeze the complete older call ledger, including earlier sampled-mode failures and unknown reservations. v1 keeps its original terminal operation boundary. Changing only the version, omitting prior calls, altering the frozen ledger, exceeding the new cap or encountering an uncertain current result stops before another provider dispatch. No history is reset, refunded or replayed. The registered publisher still requires exact approved source/artifact/config/window and an unconsumed receipt. No live capability has been granted or registered.

90 focused tests pass, including both publisher versions and exact rollback/uncertain-write behavior. Full189 scope and few-sample amendment remain controlling. The poetry1498 sample has three required unaccepted language calibrations; complete-mode acceptance cannot silently pass them or replace the sample with an easier one. All real/model/central/My/cache/compatibility/formal/Status gaps remain. Counters101/104(A1three),publisher613/615phase/1669overall,35logical/34provider,unknown588000micros and paidallowance0 remain unchanged. Evidence, exact candidate and prerequisite inventory: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-renewal-prep-01a15214/REPORT.md. No network, auth, push, deployment or registry write.

## Historical 2026-10-19T03:06:44.669034+00:00 — continuous remediation and confirmed original-answer correction

Confirmed unsuccessful original assessments now permit a later revised answer backed by new student words. Old proposals, identical input, repackaged old quotations and any uncertain same-objective result remain blocked from resubmission. Passing/historical results remain preserved. Source grading, thresholds, score projection, central contracts and student ownership are unchanged. The actual local backend now verifies vocabulary wrong-answer → reformulation → independent replacement question → two saved original answers → original grading → reload and continued dialogue, with immutable history and idempotency. All model replies in this verification are synthetic; no live quality acceptance is inferred.

210 focused tests and a 60-input in-memory Worker compile pass. Full189 (88+101) remains the goal; the newer few-sample complete-mode amendment overrides old fixed quotas. No network, real provider, authentication, push or deployment occurred. Latest isolated transaction remains terminal, second-turn cause UNKNOWN, paired rollback evidence unchanged. Counters management101/cap104 with A1three reserved, publisher613/phase615/overall1669,35logical/34provider,unknown588000micros,paidallowance0 and expiry2026-10-14T12:00Z remain unchanged. Real complete mode, cache, candidate central/My, compatibility, formal go/no-go and Status remain open. Evidence and next step: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-continuation-01a15214/REPORT.md. Earlier current entries are superseded only within this scope.

## Historical 2026-10-19T02:51:52.974133+00:00 — preserve original-answer evidence across vocabulary work

Continuous author conversation now retains complete, exact student quotations for original-answer proposals while a vocabulary question or remediation is pending. Capture grants no score or vocabulary mastery. Formal dispatch waits until vocabulary work is resolved; original source eligibility and grading remain unchanged. Retrieval finds earlier unsent objectives after a newer proposal is submitted, while any submitted objective (including an uncertain different answer) cannot be replayed via an older proposal. Raw proposal events remain intact. Policy v11. A failing backend regression precedes the fix; final 168 focused tests and 60-input in-memory Worker compile pass. No external/model/auth/push/deploy operations. Last live second-turn cause remains UNKNOWN; isolated rollback and formal/APIS preservation evidence remain authoritative. Full189 implementation and representative complete-mode acceptance, central/My, cache, compatibility and formal publication remain incomplete. This chat reached its second compaction: fresh_task_required after this atomic closeout. Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-evidence-order-01a151d7/REPORT.md.

## Historical 2026-10-19T02:42:56.252676+00:00 — natural reading confirmation and unanswered-question preservation

Local-only natural conversation now accepts explicit complete-work reading statements such as 我已經通讀全詩了, retaining exact whole student statements and rejecting negation, hypotheses, questions, commands, reported speech and partial reading. Server-derived conversationOriginalTasks makes the existing non-scoring read receipt available independently of an active vocabulary question; original scored tasks keep their existing eligibility. Historical completion and classical initial/annotated-reading prerequisites remain enforced. A conversational turn without an assessment of the pending question no longer marks that question needs_reformulation; a real assessment still controls its state. Original source receipt, null numeric score, immutable learner text and idempotency are verified in the real local backend. Conversation policyv2, same original grading/evidence criteria. Baseline d0a4623 locally reproduces two rejection gaps; the initial integrated fixture lacked a demonstrated context and was corrected, not treated as a product failure. QUESTION-RED reproduces the unwanted question transition.126focused checks and60-input in-memoryWorker compile pass. No model/network/auth/push/deploy; live second-turn cause remains UNKNOWN. Counters101/104(A1three),publisher613/615phase,35submits/34provider,unknown588000 unchanged. Full189, complete sample/central/My/cache/formal/Status still incomplete. Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-natural-reading-01a151d7/REPORT.md. Full goal including all UI/media requirements remains at /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-rejection-evidence-01a151d7/GOAL-CURRENT.md with newer sampling amendment.

## Historical 2026-10-19T02:35:10.872105+00:00 — local sampled rejection evidence; no live retry

Local-only sampled-mode failure evidence now records a fixed stage and allowlisted internal rejection code. Arbitrary exception text, raw provider payload, stack and learner quotations are excluded; unknown errors remain unclassified. Existing validators, admission policy, reservations, original grading, terminal-stop/idempotency and historical data are unchanged. One failing regression reproduced the missing evidence;82focused checks now pass across sampled admission, continuous learning and stream recovery. In-memory60-input Worker compilation passed; no release artifact or live acceptance inferred. No external/model/auth/push/deploy operations. Latest actual state remains first live turn recovered, second unconfirmed, isolated restored62e990f3/f7e5e241 with formal/APIS preserved; second-turn cause UNKNOWN. shared101/104(A1three),publisher613/615phase,cumulative35submits/34provider,unknown588000micros unchanged. Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-rejection-evidence-01a151d7/REPORT.md. Full goal including all UX/media details: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-rejection-evidence-01a151d7/GOAL-CURRENT.md; latest representative-sampling amendment persists. Prior checkpoints below are historical.

## 2026-10-19T02:08Z — sampled-mode projection repair after restored terminal attempt

## Historical 2026-10-19T02:30:05.609190+00:00 — first turn recovered, second turn unconfirmed; isolated restored

Exact approved source19e6bab/artifact6f1c96bf deployed only to isolated host. Original draft first turn passed complete stream, same-owner saved reply, source18passages/17annotations/5originalrequirements and single-provider usage/accounting0. Second natural turn returned saved→unconfirmed; source call review and learner needs_review, no teacher reply. Provider reported one completedOK attempt with usage, but storedusage/accountedMicros null; exact rejection cause UNKNOWN. Immediately stopped; paired rollback restored62e990f3/sourcef7e5e241 and original config, formalYW/APIS preserved. Transaction2provider/5business/38infra, retries0, paidallowance0. Cumulative35submits/34provider; unknownreserved588000micros; shared101/104(A1three),publisher613/615phase/1669overall. Unused allowance cannot replay terminal transaction. Complete mode, cache, central/My, formalgo/no-go and Status remain gaps. Full189 plus few-sample amendment still controlling. Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-draft-live-01a151d7/REPORT.md. Prior checkpoints below are historical; retain evidence.


Current: approved isolated source a7d8fb0 was deployed, then its first conversational POST returned429 mode_operation_review_required before any model/provider dispatch. The same-owner readback preserves the exact draft with zero call rows. Paired rollback is confirmed to62e990f3/sourcef7e5e241 and original configuration; formalYW/APIS preserved. The first rollback failed before writes because the local services-key order differed from Cloudflare; explicit supplemental authority allowed one classification reallocation and corrected exact receipt. Total infrastructure44/44, business3, one logical submit intent, actual provider0, paid0; cumulative shared93/cap96 with A1three protected, publisher583/phase584/overall1669, historical unknown504000micros unchanged. No automatic replay remains authorized.

Local cause reproduced against the actual private release module and full64-row old ledger: poetry1498/classical1578 source pins incorrectly used raw JSON, while the established release projection removes retired resource links. scripts/dialogue_mode_sample.mjs now uses the same projectReleaseJson path for the plan and exported loadModeCurriculum. Raw materials, annotations, original rubrics and runtime admission are unchanged.43 focused tests pass after a failing regression; all three corrected pins match the emitted artifact and pass the full local ledger condition. These are local results, not live recovery or completed mode acceptance. Future controllers must use loadModeCurriculum and an explicitly approved exact saved-draft continuation, never replace the preserved draft or replay consumed receipts. Direct permission for existing owner553 Brave session use persists; no credentials were saved. The detailed189 goal and representative-sampling amendment remain controlling. Formal release/cache/central-to-My/Status remain unaccepted. [Single current evidence and pending decision](/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-live-01a151d7/REPORT.md).

Earlier entries below are historical where superseded; retain their evidence.

## 2026-10-19T00:37:45.515897+00:00 — representative acceptance authority correction

Current 2026-10-19T00:37:45.515897+00:00: acceptance authority corrected: docs/dialogue/GO-NO-GO.md no longer imposes historical24/28/207/all189 execution quotas. Full189 scope verified as88+101;188text plus existing owner-approved non-scoring1572 exemption. Current UI/curricula byte-identical to browser-reviewed785b9a9; scoped prior evidence retained, no browser/test rerun.28 requirement dispositions now link current source/runtime/build and remaining real-mode/cache/central/formal gaps: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/acceptance-map-01a1517a/REQUIREMENTS.json. This is documentation-only; counters, budgets, source data and production unchanged. No new live authority; full goal incomplete. Earlier inactive sample candidate and finite proposal remain unapproved; exact source will be rebound after this docs checkpoint.

Earlier checkpoints are historical where superseded.

## Historical 2026-10-19T00:30:13.718069+00:00 — inactive sampled-mode admission and paired publisher

Historical 2026-10-19T00:30:13.718069+00:00: default-OFF sampled-mode admission is implemented locally for poetry1498/classical1578/modern1717-p2. Exact owner/host/DB/APIS/source/artifact/material pins and fresh approval/window are required; operation-wide single-attempt finite reservation preserves the entire prior ledger, including unknown costs, and stops after any failed/unaccounted result. Independent forward23/rollback13 publisher branches preserve old validators, formal/APIS baseline and secrets; bound source proof is mandatory.112 runtime checks and45 publisher-related checks pass across scoped runs; corrected fixture failures remain in evidence. Full offline artifact6f1c96bf (1482 files) and actual acceptance entrypoint compilation pass. No registry mutation, network/model/business request, push or deployment. Counters stay shared84/87(A1three),publisher548/550,cumulative32,unknown504000micros,paid0. APIS recovery remains unverified; real mode/cache, source-central-My and formal/Status acceptance remain gaps. Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-admission-01a1517a/REPORT.md. First-compaction checkpoint in owner01a1517a; finite isolated execution proposal is now prepared at /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-execution-proposal-01a1517a/README.md. Proposed120single-attempt turns/315business/44infrastructure requests,60minutes with final20reserved for rollback; UNAPPROVED/UNBOUND. No fresh allowance or YW-path recovery evidence. Runtime artifacts removed, closeout PASS. Before any live execution the persisted per-request journal must be bound to new human authority and real ledger/baseline; no runner has been activated. Proposal checkpoint 2026-10-19T00:33:57.533402+00:00. Detailed goal plus sampling amendment remain controlling.

Earlier checkpoints are historical where superseded; evidence remains retained.

## Historical 2026-10-19T00:11:54.526770+00:00 — sampled mode coverage, serial continuation

Historical 2026-10-19T00:11:54.526770+00:00: serial owner01a1517a. Local sample plan now selects poetry1498/classical1578/modern1717-p2; replaces guide-free Quanxue with Lanting and its8active objective-bound guide items, preserving three samples and all189 product scope. Coverage detects absent/inactive/review-only/unmapped guide paths; inventory coverage is not acceptance.34focused local checks pass; runtime unchanged, no new build/browser/network/push/deploy. Original45tests/build evidence remains scoped. Concrete remaining local step: default-OFF independent sampled-mode admission and same-publisher exact configuration branch; old admission still requires fixed28 and old lesson set, while isolated host cannot establish central/My writes. No old gate bypass or ledger reset. shared84/87(A1three),publisher548/550,cumulative32,unknown504000micros unchanged; no fresh live allowance. Report: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-coverage-01a1517a/REPORT.md. Detailed goal plus sampling amendment active; formal/central/Status remain unaccepted.

Earlier checkpoints are historical where superseded; their evidence is retained.

## Historical 2026-10-19T00:03:58.150278+00:00 — source-owned guide conversation follow-up

Historical 2026-10-19T00:03:58.150278+00:00: deterministic study-guide grading now answers the current learner question in continuous conversation through one existing-budget model reply. Original answer-key assessment remains authoritative; every model field except reply is discarded. Non-conversation direct-key grading remains zero-model. Failure saves the question without fabricating a source assessment; idempotent resends do not call again. Missing budget rejects dispatch.45 focused local checks pass and59-input in-memory Worker compilation passes; no provider/cache/browser/central acceptance is inferred. No external requests, push or deploy. Earlier model-grading follow-up fix remains included. All189 implementation remains; a few representative lessons must prove the complete mode. Latest real diagnostic503 and original400UNKNOWN remain unresolved; shared84/87(A1three),publisher548/550,cumulative32,unknown504000micros unchanged. No live model allowance remains. Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-guide-followup-01a15131/REPORT.md. Current chat reached second compaction: fresh_task_required after this atomic closeout; next work is serial continuation with detailed goal plus newest sampling amendment.

Earlier checkpoints are historical where superseded by this section.

## 2026-10-18T23:55:29.558139+00:00 — current learner question preserved during original model grading

Historical 2026-10-18T23:55:29.558139+00:00: continuous original model-grading now receives the new student question/preferences as reply-only context while preserving prior verified answer payload and original grading. Original and new quoted passage cues select actual source/annotations; context records turnId/hash/chars. Removed conflicting explicit AI-simulation announcement from author-voice prompt without inventing identity/biography. Reproduction1red confirmed the missing question;41focused checks now pass including actual local backend score83/input/idempotency preservation. Worker59-input in-memory compilation passes; no release artifact/live acceptance inferred. No model/external/push/deploy. Model grading remains one call; deterministic study-guide follow-up behavior is still a separate gap. Context over22000chars fails closed rather than trimming material/current question. All189 implementation with few representative complete-mode samples remains goal; latestreal503 and original400UNKNOWN, shared84/publisher548/cumulative32/unknown504000 unchanged. Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-formal-followup-01a15131/REPORT.md.

Earlier local/live checkpoints below remain history where superseded.

## 2026-10-18T23:47Z — continuous mode sample preparation, no execution authority

Current 2026-10-18T23:47Z: user now prioritizes the complete continuous learning mode through a few representative samples; all189 implementation remains. New local scripts/dialogue_mode_sample.mjs prepares same-student conversation:true requests and exact source-pinned samples 春江花月夜/勸學/荷塘月色. Old field-by-field E2E cannot establish this new mode and remains historical.29related tests pass (five new, three actual backend/in-memory DB checks), proving source-context records, no field/evaluation mutation for preference turns and idempotent sends. Local provider stubs only; no real model/browser/central acceptance inferred. Plan grants no execution authority. Real latestdiagnostic503, original400causeUNKNOWN; shared84/87(A1three),publisher548/550,cumulative32,unknown504000micros unchanged; isolated restored, formal/APIS unchanged. Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-sample-01a15131/REPORT.md. Detailed goal plus newest few-sample amendment remain controlling. Formal release still requires concrete go/no-go confirmation.

Prior transaction evidence remains the latest live baseline; the following sections are history where superseded.

## 2026-10-18T23:40:32Z — single cause diagnostic terminal503; restored; mode-focused sample acceptance

Current 2026-10-18T23:40:32Z: approved one-shot cause diagnostic at source27d699d/artifactde89c610 deployed only to isolated host and returned HTTP503 UNAVAILABLE, one completed provider attempt, no output/usage. POST/GET terminal receiptf40da9c9 agrees. Controlled rollback restored62e990f3/sourcef7e5e241 and original config; diagnostic setting removed, formal YW/APIS preserved. Both receipts consumed. shared84/87(A1three retained), publisher548/550, cumulative32provider, unknown504000micros,paid0; historical22accepted8failed unchanged. Originalcase23 cause UNKNOWN. Owned runtime1482files230400619bytes removed, closeout passed. Detailed user goal retained; newer user amendment requires a few representative lessons to run the complete mode, not fixed28/all189 exhaustive acceptance. All189 implementation and data/scoring preservation remain; formal publication still needs concrete go/no-go. Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/case23-recovery/schema/synthetic-cause-live-01a15131/REPORT.md. Goal: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/case23-recovery/schema/synthetic-cause-live-01a15131/GOAL-CURRENT.md plus newer GOAL-AMENDMENT.md. No remaining model authority; continue independent local mode preparation.

Prior local candidate/unapproved sections below are historical. They retain source/test evidence, not live authorization.

## Historical 2026-10-18T23:19:54.743443+00:00 — separate synthetic cause diagnostic locally built, unapproved

Source b1a4bf71994eee4dacc4c1e75824a9dd995e104c adds bounded error categories and
four allowlisted parameter roots only inside the fixed synthetic endpoint.
Ordinary HTTP400 projection, lesson schema, payload, validators and budgets stay
unchanged. New operation yw-synthetic-schema-cause-v1 is OFF without fresh exact
activation; consumed original operation cannot activate it. No authorization or
receipt schema version changed. Categories report wording, not proven cause.
Runtime16 plus publisher8 tests pass; full offline artifact de89c61007057608415c3ba13864c756f67e65c4b2b6c7c2dd9bac1970f91ce1
changes only dialogue-single-diagnostic.js versus6c0d1c5. Source unpushed, registry
untouched, no model/business/CF/deploy. Originalcase23 cause UNKNOWN.
Proposal pending: separate1provider/3business, unknown+84000micros,40min with
last20rollback, shared87(A1three preserved), publisher550, fresh exact guarded
source/approval/artifact/baseline/lease/rollback. All original terminal evidence,
22accepted8failed,31calls,unknown420000micros preserved; Full189 incomplete.
Report: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/case23-recovery/schema/synthetic-detail-fix-01a15131/REPORT.md

Prior official-document truncation gap is superseded by this turn's targeted
reads; the earlier evidence and local transport findings remain historical.

## 2026-10-18T22:53:32.892398+00:00 — approved public documentation reads returned truncated evidence

Human approved at most2public Google documentation reads within60seconds. Both
URLs were submitted once; tool returned in2021ms but exposed only the first
document through partial line377, with no required schema restrictions or second
document result. This is an output truncation gap, not provider incompatibility
proof. Reads2/2 consumed conservatively, retries0, model/business/Cloudflare0.
Originalcase23 cause UNKNOWN; prior runtime, counters and rollback unchanged.
Supplemental bounded reads of the same documents require fresh authorization;
no model, source push, deployment or diagnostic replay is authorized.
Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/case23-recovery/schema/official-contract-01a15131/REPORT.md

Prior local-analysis findings remain valid; its proposed first2reads have now
been approved and attempted, but contract verification remains incomplete.

## 2026-10-18T22:50:48.487218+00:00 — local schema/APIS analysis; external authority not renewed

Local-only follow-up verified unchanged schema transport through APIS48cdd90 and
proved that two distinct synthetic INVALID_ARGUMENT reasons collapse to the same
YW diagnostic projection. Original case23 cause remains UNKNOWN. Three local
stub dispatches, zero external/model/business/Cloudflare requests. No runtime
code or schema changed; original22accepted/8failed, cumulative31provider,
unknown420000micros and A1three preserved. Full189 and3E2E remain unfinished.
Concrete next step: at most2public official documentation reads, pending explicit
authority. A one-shot minimal-schema control payload is prepared as data only;
its operation/receipt/deployment and additional budgets are unapproved.
Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/case23-recovery/schema/local-contract-01a15131/REPORT.md

The prior terminal diagnostic/rollback entry remains the runtime evidence; this
analysis does not refresh its live baseline or renew its consumed receipts.

## 2026-10-18T22:36:44.548174+00:00 — authorized single synthetic attempt terminal; original isolated deployment restored

Current YW owner01a150ee. The explicit new human approval, forwarded by current
APIS owner01a15106, authorized one isolated diagnostic transaction,40minutes with
last20reserved for rollback, shared80/publisher516, provider1/business3, zero paid
allowance and unknown reserve+84000micros. Exact execution evidence:
/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/case23-recovery/schema/single-diagnostic-live-01a150ee/REPORT.md.

Source6c0d1c56cb3579310bf3460b30d4b5a178706806 was pushed to the existing dedicated
branch. Artifact7b118184 was deployed as0f987a4d-6986-4fb0-bb10-bd0b12caa6fe with
full formal/APIS preservation reads. Window22:29:43–23:09:43UTC began only after
source/build/session/live baseline checks. Original owner553 preflight matched
the pinned operation/digest. Exactly one entirely synthetic provider attempt
returned HTTP400, CLIENT_REQUEST_INVALID, Google INVALID_ARGUMENT; accounting
confirmed one completed attempt, no fallback/hedge/background calls, no usage.
POST and same-operation GET agreed on terminal receipt a3fe909c5e920ccd82a4742473e5268d66df4c1b28d0bbce3984608ee858ef0c.
This is not the historical case23 response and does not establish its root cause.
No retry/replacement batch was made, and no paid model was enabled.

The separately registered one-use rollback completed13requests. Original
62e990f3-2cd2-44ec-96d4-0b0f40e84b8e/sourcef7e5e241 was restored; both configuration
scopes matched the original expired settings and the diagnostic variable was
removed while inheriting the existing secret. Formal/APIS deployment/settings/
schedules stayed pinned. Both receipts are consumed and terminal; the new
window is closed for further diagnostic work. No extra post-rollback business
request was made beyond the approved3; rollback confirmation is the exact
provider deployment/configuration readback and preservation checks.

Final accounting: shared77/80 with all3A1calls protected; publisher514/516 for
this phase (globalcap1669), two bounded reconciliation calls unused. New provider
and logical attempts1 each; cumulative31 each. Historical22accepted/8failed is
unchanged; the synthetic failure is separate. Unknown reserve is now420000micros
(original336000+new84000), not a claimed invoice; paid allowance remains0.
The original batch/case23 stays terminal, original expiry16UTC is not renewed,
and Full189 remains incomplete. Status has an explicit pending scope/source
record because this isolated diagnostic was not an accepted public YW release;
no public accepted history or formal-site change is invented.

The previous local-only preparation entry below is historical. Its test and
artifact evidence remains valid for the exact released source; this new section
records the later real execution and rollback, not a new application change.

## Historical 2026-10-18T22:17:00.018667+00:00 — single synthetic diagnostic and controlled rollback prepared locally

Current owner: 01a150ee. This is local preparation only; no push, registration,
provider request, configuration write or deployment has occurred. Report and
exact artifact/receipt bindings: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/case23-recovery/schema/single-diagnostic-01a150ee/REPORT.md.

The separate acceptance-only `/api/dialogue/diagnostic/v1` is OFF when its one
setting is absent or disabled. It uses the existing User Center resolver for
owner 553 and the existing isolated D1 tables; no migration or new identity is
introduced. A fixed global operation key atomically reserves one server ledger
row and one 84000-micro unknown reserve. The caller submits only the operation
and reservation digest. Payload, model, schema, source, artifact, approval and
APIS pins are immutable. One service-binding provider call has no retries. GET
returns the same terminal receipt; success, refusal, failure and unknown are
terminal, and late completion cannot replace a readback-sealed unknown result.
No model text, provider message, cookie, key name or private student input is
persisted. Only bounded accounting and safe correlated HTTP400 fields survive.
The synthetic schema keeps original keywords/nesting/refs/required fields and
390 enum positions, while replacing enum values. String lengths and payload
size differ: its result cannot prove the original case23 root cause or count as
lesson acceptance. Original expired admission and terminal rows remain intact.

A distinct one-use forward receipt permits only that one configuration setting
and four reviewed private runtime modules to differ from the consumed original.
It requires clean pushed source, hashed approval/ledger/evidence and a fresh
registered publisher; the local copies used for tests grant no authority.
At most 23 forward requests include one configuration PATCH, one deployment and
three bounded status reads; missing static assets stop with no upload. An
uncertain configuration write gets one same-target readback and stops. The
callable `scripts/publish_dialogue_rollback.mjs --execute-once <absolute receipt>`
requires its own fresh hashed registration and consumed terminal forward
receipt. It uses the exact old deployment/source and preservation pins: 12
requests for inert rollback, 13 with diagnostic config removal, or at most 13
for config-only recovery after a PATCH with no deployment. Secret values are
inherited; the restore PATCH deletes only the diagnostic setting plus already
retired keys. Uncertain rollback POST stops after readback with no further write;
uncertain restore PATCH can finish only on matching readback, never a retry.

Local checks: diagnostic 9/9; new publisher/rollback 8/8. Prior HTTP400 10/10 and
inert publisher 32/32 evidence is retained and not rerun. Existing budgets remain
30 logical/provider, 22 accepted/8 failed, unknown 336000 micros, shared 70 and
publisher 480. Proposed external transaction is unapproved: 40 minutes with the
last 20 reserved for rollback, one synthetic provider call, three business HTTP
calls, unknown reserve +84000. Exact 43 infrastructure calls are 7 shared and
36 publisher; shared cap 80 (not 78) is needed to preserve the existing three A1
calls. No live source or baseline is inferred from this preparation. If a worker
crashes and no authorized readback occurs before readbackUntil, its reservation
stays conservative; there is no automatic replacement operation or replay.

The prior inert preparation section below is historical; its evidence remains.

## Historical 2026-10-18T21:48:53.673259+00:00 — inert diagnostic publisher prepared locally, not registered

Sole owner01a150ee continues the approved local-only preparation. The publisher
now supports a separately registered inert_candidate proof: the exact consumed
predecessor, byte-equivalent configuration with every original model window still
expired, and exactly one changed runtime module (dialogue-source.js). No config
PATCH, static upload/upsert, model request or admission renewal is possible in
this mode. A missing static asset stops before deployment. It preserves formal
and APIS deployment/settings/schedules before, immediately before deployment and
afterwards. One deployment and at most3status reads fit22transaction requests,
including2shared project reads and20publisher calls. Its separate maintenance
lease never changes the old16UTC model expiry. Existing active/deploy-only modes
retain their gates. This source change does not register or enable the channel.

Focused publisher regressions32/32 pass after3expected red tests; the prior
HTTP40010/10 result is reused unchanged. Build/source/receipt/rollback preparation
is recorded in the linked current report; only explicitly bound offline outputs
count. Original deadlines, schema, admission,30logical/provider,22accepted8failed,
unknown336000micros, shared70 and publisher480 remain unchanged. No push, API,
model, registry write or deployment is authorized. Full189 remains incomplete.

Current preparation authority/evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/case23-recovery/schema/inert-guard-01a150ee/REPORT.md.
The prior diagnostic-only summary below is history; its red/green evidence remains.

## Historical 2026-10-18 21:35 UTC — HTTP400 diagnostic retention verified locally, unreleased

Sole local owner: 01a150ee-47ec-70c1-85d4-dfc79c80e3d6. On the borrowed
f7e5e241 checkout, callDialogueModel now adds a diagnostic object only for an
isolated acceptance HTTP400 with matching requestId and validated provider
accounting. It copies only CLIENT_REQUEST_INVALID, enumerated numeric HTTP
statuses and the exact Google error status allowlist. Raw body, message, details,
key names, arbitrary strings and serialized raw provider JSON are omitted.
Unknown fields are absent; outer400 does not imply any provider classification.
Ordinary requests and other failure statuses retain their existing contract.
Correlation, accounting, model schema, validator, cost, receipt and retry rules
are unchanged. The existing private full-language failure save carries this
object without a persistence-schema change; no live database write was tested.

Focused Node24.18.0 regression: 10/10 pass (five existing, five new), after a
valid red run with three missing-diagnostic failures. An initial synthetic
accounting fixture used numeric400 instead of the required string and was
corrected before that red run; both logs remain. Diff whitespace check passes.
No80/175 rerun, build, commit, push, provider call or deployment in this task.

Case23 attempt3 remains terminal, with root cause UNKNOWN and no retry allowed.
The original07:14:55.135Z start and16:00UTC expiry are unchanged and expired.
Logical/provider30, accepted22, failed8, unknown336000micros, shared70/73 (three
A1-only), publisher480/1669 all remain unchanged. This patch cannot reconstruct
lost past provider data. Full189, external acceptance, formal release and Status
publication remain unfinished. Any future execution requires separate renewed
authority and fresh exact source/artifact/live reconciliation; this local work
does not activate it. The14:58 entry below is superseded history; its source was
subsequently deployed only to isolation and failed case23 acceptance, as recorded
in the existing deadline16 report.

Evidence and minimal continuation package: [/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/case23-recovery/schema/diagnostic-patch-01a150ee/REPORT.md](/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/case23-recovery/schema/diagnostic-patch-01a150ee/REPORT.md).
Earlier entries are history and do not extend the expired execution window.

## Historical 2026-10-18 14:58 UTC — directly approved16UTC amendment, local only

Human reply「批准」at2026-10-18T14:55:02Z (Sentinel_e7566398c5008191b7a728c69592aad1)
approved the same execution window through16:00UTC. fullWindowValid now permits
only the exact original07:14:55.135Z start and existing seven-pin recovery chain
at that absolute expiry; other starts/chains/extensions stay denied. Two focused
boundary tests pass, including the exact final millisecond and deadline. The
previous80/175 passed checks remain applicable and were not rerun. All counts,
failed/unknown evidence,119E2E allocation,154logical/394provider and monetary caps
remain unchanged. No new operation or model dispatch is created by this edit.

New source/artifact/config/receipt bindings are required before execution. Existing
15UTC drafts are historical and cannot be replayed. Plan to stop new work15:40
and retain20minutes for closeout/rollback;16:00 is the absolute boundary. Source
is still local and provider schema/semantic acceptance and full189 remain open.
Evidence: schema/reallocation119-01a14f72/deadline16 under execution-01a14cdd.
Earlier entries are history.

## Historical 2026-10-18 14:52 UTC — exact E2E contingency reallocation, local only

The exact seven-pin case23 schema recovery now reserves one formerly unused E2E
slot: calibration35 + E2E119 =154 logical calls. E2E provider attempts remain3
per call; this path permits392 total, within the unchanged394 ceiling. Prior
chains retain120; operation identity, original start, failed/unknown charges,
all28 calibration prerequisites and retained-failure verification remain unchanged.
Admission validation, immutable server budget, atomic SQL count and local driver
all enforce the same119 bound. No validator, response schema or answer changes.

The actual YW request uses /api/yw/dialogue-stream, stream:true and Gemini3.8 LOW.
APIS excludes streaming from Claude T1; Claude JSON unsupported-schema results
are not the YW route. An offline cross-module check preserved the exact schema
through actual YW/APIS code to one synthetic Gemini boundary, with one lease and
completion and no network calls. New APIS accepted source48cdd90/version9f0d3759
is configuration acceptance only; provider schema/semantic acceptance is pending.

Current cutoff remains2026-10-18T15:00:00Z. A proposed16:00 window is not enabled
or approved here. New source/artifact/config and a new release receipt must be
bound before any external execution; old receipts cannot be replayed. Source
is local only and full189/E2E/central/My/native/publication/Status remain unfinished.
Evidence: case23-recovery/schema/{continuation-01a14f72,reallocation119-01a14f72}
under the existing execution-01a14cdd transaction. Earlier entries are history.

## Historical 2026-10-18 14:31 UTC — source-derived conclusion schema candidate, inactive

Case23 attempt2 failed again at the unchanged60 UTF16 quote limit (61/63);
receipt f24a0654 remains terminal. The revised candidate derives short exact
clauses/sentences from the actual provided source window and student trajectory,
without case IDs, answer keys, expected verdicts, clipping model output or changing
validators. Formal ready-for-Shangyou dialogue and isolated conclusion cases use
the same responseJsonSchema. Ordinary dialogue, active vocabulary/remediation and
the exact owner-approved lesson1572 source-unavailable exception keep their prior
request shape.188 source-bearing lessons pass bounded catalog construction.

Provider generationConfig carries the schema; full prompt remains unchanged.
Schema refusal does not fall back or dispatch again. Formal source-context evidence
records the schema version/hash; calibration stores the hash with its raw result.
Google documents enum/anyOf/ref structured output; actual provider acceptance and
semantic quality are unverified, and no maxLength guarantee is assumed.

A seventh exact failure pin can admit only one proposed case23 attempt3, binding
the unchanged repaired prompt plus schema digest2f92b73663e79208c6e5d206924f6df80785d7fa50d99fccf18102a53f8c5f77.
No new activation, model or release is authorized by this local source. All22
accepted cases, seven failures and unknown252000micros remain unchanged. Shared
APIS fixed window was released; a future execution must bind its then-current
accepted source/version/config. Original start and15:00UTC cutoff remain; any
extension or budget reallocation requires explicit disposition. Full189 release,
threeE2E, central/My/native and Status gates remain open.

## 2026-10-18 13:54 UTC — case23 candidate, inactive

Exact failed receipt0e1ba065 remains immutable and rejected. A sixth explicit
recovery pin enables only conclusion-grounded-dissent attempt2 with a derived
prompt: short continuous quotations and an exact per-domain preserved-objective
list from the supplied state. No validator, packet, expected verdict, ordinary
lesson prompt, APIS or timer changes. Five earlier failures and22 accepted cases
retain their evidence; any new failure stops. Activation needs a fresh exact
approved transaction; no provider attempt or deployment is authorized here.

Batch inspection can bind each original readback to its own immutable execution
and budget. Later GETs must preserve stored raw evidence and match the current
activation. Historical APIS deployments remain individually pinned; the batch
still requires one actual model version. Expiry is checked against each original
execution. The original07:14:55.135 start persists. Direct human approval at13:51:38UTC
(Sentinel_23a94bcf0ac48191a3142e7db6c9bc20) extends only this transaction
to15:00UTC; the exception additionally requires all six exact recovery pins.
This expiry approval does not authorize the new case23 provider attempt.
39 focused and bundle checks pass, plus offline revalidation of the22 unchanged accepted
receipts; remaining ordinary27 prompts match the frozen packet. Case20 retains
its5662ms performance gap. Full189 release, five remaining cases, E2E/My/native/
Status remain open. Evidence: execution-01a14cdd/case23-recovery. Earlier sections
are retained history, not fresh activation authority.

## 2026-10-18 — exact case2 recovery accepted; remaining full goal open

Isolated source2bd8823/deployment7e38db78 completed case2 attempt4 exactly once.
Receipt5331ec67 has POST/GET agreement, one provider OK, known zero for this call,
and correct needs_practice with contiguous original quotations. All five failures,
case1 accepted result and unknown252000micros remain. Formal189 is not released.
The offline importer now uses the same receipt-bound absolute-window predicate as
the isolated runtime. The unmodified real receipt passes; changed starts, later
expiry, missing pins and altered failed accounting are rejected. This fixes only
approved deadline consistency and does not weaken source/semantic/quotation checks.
The initial local importer rejection is retained as superseded local evidence.
The original start remains07:14:55.135Z; explicitly amended cutoff14:30UTC applies.
Current evidence: case2-finite-disposition/deadline/SEMANTIC-REVIEW.json. Continue
26 unchanged representative cases then existing E2E/My/publication gates; any new
failed model case stops, no automatic recovery. Earlier sections are history.

## 2026-10-18 — bounded deadline candidate, inactive pending authorization evidence

The exact fifth failure pin can support only the original start
2026-10-18T07:14:55.135Z and absolute expiry 2026-10-18T14:30:00.000Z.
This narrow exception does not renew six hours, reset history or alter any
provider timeout, model, material, validation or retry rule. Other start times,
missing/altered pins, later expiry and a narrower acceptance expiry fail closed.
Two focused boundary tests pass; the prior 47 checks remain relevant. Coordinating
chat has conveyed a delegated decision, but its original human authorization is
not yet available through the read interface. No external activation is implied
by this source. Runtime and all receipts remain unchanged. Current exact package:
case2-finite-disposition/REPORT.md under execution-01a14cdd. Sections below are
historical preparation, not fresh execution authority.

## 2026-10-18 — inactive finite post-failure candidate

A proposed additional case2 attempt4 is pinned only to retained terminal receipt
c73e73d3ba5cb71871752c746d2b0428f3d52acb6ba0366dbf2c5ef9b8de1ba6.
Existing four-pin activation still rejects it. No additional model attempt or
production/configuration write is authorized by this local source. The new pin
preserves the exact repaired prompt, all five failures and three unknown usage
reservations, and the accepted case1 result. Dispatch retains atomic reservation
and idempotency; any new failed/unknown/invalid result stops the operation, and
attempt5 is not admitted. Model, LOW, JSON, timer, curriculum and evidence
validator remain unchanged. The original13:14:55.135UTC cutoff is not extended.

APIS source review and original receipts show intermittent outcomes, not a proven
runtime repair or recovery after the latest failure. Only explicit human approval
of the exact extra finite risk disposition can activate this candidate. Current
runtime remains f58ac141/eace9a43; all189 release remains incomplete.

## 2026-10-18 — local diagnostic correlation repair

The reviewed saved Cloudflare metadata places the request identifier under
`$metadata.requestId`, while the previous offline reader checked only
`$workers.requestId`. The reader now hashes bounded server request IDs from
either envelope, records their provenance, and rejects conflicting or invalid
values. Trace IDs, event IDs and caller/source request IDs never substitute for
request identity. Eleven focused tests pass, including the exact accepted APIS
logger source; no network query, build or deployment is required by this change.

The saved attempt3 metadata establishes one platform chain ending in TIMEOUT
while awaiting response headers. It does not independently map that chain to a
YW application attempt or identify the cancellation trigger/upstream cause.
`deadline_origin` describes timeout allocation, not the abort initiator.
No timer, retry, validation, curriculum, receipt or runtime file changes here.
Isolated runtime remains f58ac141/eace9a43; all failures and unknown252000micros,
full_boundary_stop and original2026-10-18T13:14:55.135Z cutoff remain. Formal189
release is incomplete. Current evidence authority is the case2-quotation-repair
REPORT.md under execution-01a14cdd; the earlier local preparation sections are
history and confer no fresh execution allowance.

## 2026-10-18 — case 2 quotation repair (local only, execution unapproved)

Current isolated deployment6423ca06/source6de270e completed the approved case2
attempt2; it failed the unchanged validator for a concatenated quotation.
Receipt314599a2…bf064c4 has known zero cost; both TIMEOUT liabilities remain
unknown168000micros. Case1 attempt3 remains accepted and must not be rerun.

The local candidate adds the already reviewed contiguous-quotation instruction
only to a proposed case2 attempt3, with exact derived prompt digest. The frozen
packet, base prompt, source, validator, model, LOW, single-provider limit and
original13:14:55.135UTC cutoff are unchanged. Runtime/importer retain all four
failed receipts and select each case's exact replacement. Any next failure is
terminal. Local approval authorizes repair and a precise amendment package;
no additional model request, receipt replay or deployment is authorized yet.

The earlier sections below are historical local preparation, not current runtime
or renewed execution authority.

## 2026-10-18 — approved case 2 single recovery (local preparation)

The owner explicitly accepted unchanged upstream timeout risk and authorized one
new attempt 2 for `language-er-misconception`, pinned to failed receipt
`b0e1633c7fa1d5e4a85b2fc6bf5dbcb9c789765f0af69b39468b298a434ae901`.
This is admission, not a latency repair. Preserve the original prompt, validator,
LOW/model, one-provider limit, unknown liabilities and 13:14:55.135 UTC cutoff.
Case 1 retains its successful attempt 3; per-case replacement selection applies
to runtime, importer and E2E. Any new failure remains terminal. A fresh exact
source/artifact/config receipt is required before activation.

## 2026-10-18 — terminal TIMEOUT recovery delta (local, inactive)

Supersedes the one-shot quotation recovery section below only when a new approved
receipt activates both exact failed receipt pins. Attempt 1 remains review with
known zero cost; attempt 2 (`b41d1c97…4b4f3`) remains review with unknown usage and
84,000 micro-USD reserved. No existing attempt is replayed, overwritten or refunded.
One additional attempt 3 uses the same contiguous-quotation prompt and unchanged
validator, model, single-provider limit and original 13:14:55.135 UTC deadline.
Any further failure, unknown result, mismatch or extra attempt is terminal.

The accepted APIS source sets a 12-second provider deadline; YW received its
terminal 503 after about 13 seconds, before YW's 20-second timeout. This change
does not increase either timeout or alter APIS. A local metadata-only reader now
recognizes the accepted `apis-log-v2` format; it must leave missing/ambiguous
platform correlation unresolved and cannot infer a provider phase from HTTP 503.

Calibration and the three-lesson E2E prerequisite select the exact successful
replacement, retain both pinned failures, and compare their complete stored
receipt fields again within the atomic reservation. E2E still requires all 28
accepted cases and one model version, with 120 logical / 3 provider-attempt limits.
The offline importer and current driver preserve the same receipt chain.

Local tests and build are not a deployment or renewed model authority. A fresh
schema-v1 receipt and precise additional budget/disposition must precede another
send. No credential, APIS, student history or public curriculum is changed here.

## 2026-10-18 — single contiguous-quotation recovery (local candidate)

The owner authorized one new attempt for `language-er-independent`, bound to the
retained failed attempt-1 receipt `77c5dccbb48ed924abfe6fa7082dd7d73cd00fdacb4010e84a3b0e69433e9252`.
The existing activation's `recoveryReadbacks` accepts only that exact case, receipt,
reason and derived prompt. Attempt 2 appends a format-only instruction requiring
separate continuous original quotations; the original packet and other 27 prompts
remain unchanged. The original quotation validator remains unchanged.

Both attempts remain charged and independently readable. Admission verifies the
failed receipt before each call, atomically compares its persisted source/result,
and caps calibration at 29 charges only when this exact recovery is enabled.
Other cases require the recovery to finish successfully. Another failure, unknown
result, mismatch or the original 13:14:55.135 UTC deadline stops execution. No
additional retry, secret installation, APIS change or window renewal is granted.
The existing schema-v1 publisher must bind the exact new source/artifact/config;
any additional management or aggregate model allowance still requires approval.
Local delta evidence is distinct from a deployed or accepted recovery.

## 2026-10-18 — Controlled isolated deployment-only recovery

The existing schema-v1 publisher can consume a fresh receipt after a complete,
timestamped deployment inventory proves the prior unknown single POST absent.
The consumed receipt, journal, stored-asset result, exact configuration and packed
artifact remain hash-bound. Only the publisher/test/manual source delta is allowed;
the activation retains its original runtime source and six-hour deadline. This
mode cannot PATCH configuration, install secrets or upload missing assets. It
checks the current isolated baseline, formal/APIS preservation, stored assets and
final deployment/configuration. At most17 publisher control-plane requests and one
POST are allowed. The25.76MB deployment request gets at most300seconds within the
unchanged15minute transaction, receipt and original window; no automatic retry.
A successful upload is still pending real28/3E2E acceptance, not a formal release.

<!-- yw-p2r5-01a14507 -->

當前 2026-10-18T02:43Z：44c0b5d正式APIS消費端及189篇內容保持；本機僅修正public_response_manifest對兩個未設定驗收限制欄位的讀取。此前完整公開首頁會在dialogueAcceptanceScope被誤當作禁止binding而失敗；新回歸直接執行當前首頁分支，修前5/6、修後6/6通過，外連/D1仍禁止。沒有學生端產物、評分或資料改動，沒有新增schema或publisher。native既有manifest只描述無owner限制的公開面；stage/activate應在新對話關閉且配置不變時完成，受控owner部署及最終開放分別使用普通精確配置交易。不得用此manifest證明owner驗收。隔離兩環境缺既有caller secret；本機指定store未找到對應項；Cloudflare訂閱讀取403後停止，當期額度未知。模型、provider寫入與窗口均0。唯一當前準備包仍 /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/TRANSACTION.md。正式189替換未完成。

歷史 2026-10-18T02:31:37.503163+00:00（由上段接替）：2026-10-18T02:31:37.503163+00:00：五本189篇新對話goal仍未正式上線。本輪沿5c0c1e7只適配正式APIS：APIS服務POST /api/yw/dialogue-stream、既有caller憑證、Gemini3.8免費池；移除模型cookie、APIS_ACCEPTANCE和版本覆寫，保留逐attempt/SSE/取消/超時/unknown停止語義。YW_FORMAL_APIS_VERSION只作已接受版本出處，不覆寫路由。共享APIS未修改/部署。最新已讀正式接受source0951b225、version d5ce63de，後續zw/mx路由工作不構成YW等待條件，外部執行前仍核對當時accepted版本。候選189篇、235案例包、28代表案、三篇E2E、歷史/評分及先前88項證據沿用；207延後不阻擋。221項差異測試全部通過（220首輪加1項指定scratch重驗），另29項關鍵覆驗與1項真本機打包測試通過，正式/隔離重新建置完成。詳 /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/formal-apis-01a149ff/REPORT.md、SOURCE-IDENTITY.json；唯一批准包仍../owner-gate-01a149ff/TRANSACTION.md。模型有效免費池費率0，US$32.592為保守預留提案而非帳單或批准，388attempt/6h未批准且窗口未開始。隔離caller secret provisioning、正式精確限制配置/同目標讀回、Cloudflare可用配額/費用邊界仍需完成；既有config本機打包已核對D1/services/Queue/plain vars，不能代替provider驗收。沒有模型或provider寫入；真28案、三篇E2E、source→central→My、native處置、189正式發布/Status仍未完成。

<!-- /yw-p2r5-01a14507 -->

## 2026-10-17 — Local source quote and return-focus repair

Real Chromium found collapsed quote line breaks and unfocusable source paragraphs.
The candidate preserves quote whitespace and makes source paragraphs programmatically
focusable with tabindex=-1. No data, backend, scores or source content changes.
Focused acceptance, original failures and final source identity: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/quote-01a14941/REPORT.md.
Full189 remains incomplete; all model/provider/formal/native gates and waivers persist.
No push or deployment. Earlier entries retain their evidence scopes.

## 2026-10-17 PDT — Remaining browser accessibility and source-format acceptance

Local candidate fixes two observed interface defects: Escape now returns focus from
an open palette selector to its visible summary without stealing outside focus;
the composer boundary and final catalogue-search rule now use the existing muted
colour, preserving the earlier high-contrast intent that a later rule overrode.
Only dialogue.js, dialogue.css and their HTML cache hashes change at runtime.

Actual Chromium: 221 component-text measurements across17 palettes pass; rendered
paragraph contrast17/17 and existing composer focus indicator17/17 pass. The34
previously failing input-boundary measurements now pass, minimum5.153:1 against
both adjacent surfaces. Nine new tablist/modal keyboard checks and seven focused
palette/footnote/table checks pass. Existing zoom/clipboard/model/packet checks
were not replayed. Raw failed setup, low-contrast and hidden-focus evidence remain.

All189 lessons now have actual-browser rich-source semantic checks for paragraphs,
headings, tables/cells, lists, quotations and explicit source-footnote preservation.
The first representative passed separately; remaining188 covered1138 source posts.
Only32 lesson files differ under the established public privacy projection; those
were additionally checked against the final staged artifact (495 posts). The other
157 are byte-equal. Footnotes deliberately moved inline retain exact text, source ID
and disclosure relation; ordinary list structure is not waived. No source content,
exclusion rule, score, packet, backend, native object or model authority changed.

suen explicitly confirmed “語音驗收通過，我聽到了” in this chat. Speech is accepted
as user-observed, not DOM simulation; the earlier native-tool timeout remains history.
This does not activate native content or waive unrelated device/production gates.

Normal build and staging pass1473 files. Relative to136e576, only the three public
interface files and generated marker differ; all55 Worker modules are unchanged.
Full189 remains incomplete: model207/3qualityE2E/cache, provider compressed bytes,
changed-policy provider compile, candidate live source-central-My/auth compatibility,
remote image delivery, native/device activation and formal release/Status remain.
No external/APIS/model requests, expired batch, push, production write or installation.
Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/accessibility-01a148fd/REPORT.md.
Earlier entries retain history and original evidence scopes; this entry supersedes
only the newly closed keyboard/contrast/format and user-observed speech gaps.

## 2026-10-17 PDT — Historical packet tests aligned with private artifacts

The two remaining amendment4/5 provenance tests now build a Worker fixture and read
its private ESM packet and lossless private curriculum responses. Public packet URLs
must be absent. The original 28 per-case source, raw-source, projection, prompt and
case-definition digest assertions remain unchanged for each packet, including the
six lesson-1498 projection differences and no-semantic-pass assertion. Both pass.
All 56 raw/projected source pins also match their actual historical Git sources
36ee2c4 (amendment4) and 28a6c06 (amendment5); there was no source drift to waive.

The complete frozen packet representation is preserved through ESM; its original
JSON bytes must survive privacy projection unchanged and the build must not rewrite
source. Frozen packets, contracts, case definitions, expiry, rubrics and all site
runtime/data/migrations remain byte-identical to parent136e576. No assertion was
skipped, weakened or replaced with a new expected digest. Original failures remain
linked evidence; the earlier eight preparation failures were already resolved by
the active-exchange repair and were not rerun here. This closes the two local test
contract gaps only, not the expired model207/3E2E or provider-size/quality gaps.

A separate previously-unverified check now confirms the real macOS clipboard:
one headed-browser click reads all24 pages/720 synthetic turns; native NSPasteboard
readback equals all82,520 UTF-8 bytes. The original clipboard items and all formats
were restored and verified in memory. 39 local HTTP requests,26 synthetic API GETs,
zero POST/external/model calls,4.718seconds. The exact browser and server closed.
This is actual OS clipboard delivery with synthetic data, not authenticated
production export or real-model acceptance. CLIPBOARD-RESULT.json preserves evidence.

Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/packet-contract-01a148fd/REPORT.md.
Full189 goal, evidence and waivers remain. No network/APIS/model, batch restart,
student-data write, push or production release. Prior entries below are history
for the remaining-test count; unrelated requirements retain their original scope.

## 2026-10-17 PDT — Active question preservation (local candidate)

Context layout `yw-dialogue-context-static-first-v4` retains the latest author
question and subsequent student turns when reducing older recent-turn duplicates.
Previously, source-heavy contexts could discard the question before later source
window reduction freed space, leaving an answer without the question it answered.
Stored history, source annotations, scoring/rubric rules and packet authority are
unchanged. The normal context bound still fails closed rather than silently dropping
the active exchange. Existing recent-history input limits remain unchanged.

Two targeted regressions reproduce the defect and pass after the repair. The focused
context/prefix/material/study-guide checks pass 26/26. Only the 10 previously failing
amendment4/5 cases were rerun, with original assertions: 8 now pass; 2 historical
public-packet equality assertions remain failed because the answer-free projection
intentionally strips private fields. Frozen packet bytes, contracts, old ledgers,
expiry and paid authority were not changed, and no new packet was saved or activated.
These remaining assertions require a precise historical/private-artifact evidence
contract; they are not silently removed or weakened.

The earlier 091e25a packaging-only candidate has 55 module hashes identical to the
successful provider diagnostic. This later context change alters dialogue-policy.js;
its provider compile and model quality remain untested. Do not transfer exact-cloud
acceptance to a changed module. Reading assets and native content are unchanged.
No APIS/model/provider calls, new batch, push or formal release occurred.

## 2026-10-17 PDT — Worker JSON ESM build integration (local candidate)

The normal answer-free release projection now converts only JSON modules inside the
provider-reserved `_worker.js/` directory to ordinary ESM, and redirects their JSON
imports. Source calibration packets, public/browser JSON, native immutable objects
and student data are unchanged. Output collisions and unsupported remaining JSON
imports fail the build. `esbuild` 0.27.3 is now an explicit build dependency using the
already locked version and artifacts; no package version was upgraded.

The rebuilt 55 Worker modules (24,347,719 bytes) exactly match every module hash from
the separately approved JSON-to-ESM diagnostic deployment
`78c907f6-6bce-48e4-aae8-41ea4c2bf74d`. Its diagnostic packager used esbuild 0.28.1;
the existing locked compiler produces identical bytes for all actual modules.
All other 1,417 public/control files are byte-identical to candidate d017195.
The generated release marker changes to bind the corrected private-module bytes.

Focused checks: normal build and staging validation, 15 private-data/answer-free/JSON
module tests, including two regressions reproduced before the integration and new
fail-closed collision/import cases. Existing 189 reading, scoring and model results
retain their original evidence scope; no unrelated passed suite was rerun.

This is local candidate source integration, not a new cloud deployment. The inherited
exact-module compile result is preserved; provider-compressed bytes and the 8 MB gate
remain UNVERIFIED after bounded official-interface discovery. APIS/model calls,
production writes, new source-central events and expired batches remain untouched.
Do not promote or rebuild an old consumed diagnostic transaction. Use the normal
`node scripts/build_release_site.mjs`, `--check-staging`, and
`npm run test:answer-free-artifact` for changes to this packaging boundary.
Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/esm-build-integration-01a148fd/REPORT.md.

The following packaging entries are retained history; this entry supersedes their
JSON-import packaging and module-byte figures only, not their remaining gates.

## 2026-10-16 PDT — Offline private assessment packaging reduction

Starting from exact candidate `6d0947d2f7709d1dcb89cdda04b29c83112e5fb0`, the build now interns repeated private assessment text lines inside the reserved `_worker.js/` directory. It reconstructs the same 324 response strings byte for byte, including whitespace used in curriculum and prompt digests. No source runtime, model, binding, authorization, calibration packet, public lesson or immutable App-content object changes.

The uncompressed Worker modules shrink from 34,778,187 to 24,732,816 bytes (55 modules), below 25 MiB by 1,481,584 bytes. Both artifact creation and staging verification reject an aggregate at or above 25 MiB. This is a local byte count, not provider compilation or compressed-size acceptance.

Offline checks: build, exact public/control-file and private-response comparison, answer-free audit, authenticated material route, identity, assessment, release and calibration runtime regressions. The focused run passes 178/188 tests; the 10 amendment-4/5 historical packet/source assertions also fail identically at the original 6d0947d baseline (70-test comparison: 60 pass, 10 fail on each). They remain existing gaps; no packet, expected digest, authority or assertion was weakened.

Run `node scripts/build_release_site.mjs`, `node scripts/build_release_site.mjs --check-staging`, and `npm run test:answer-free-artifact` after packaging changes. No install or network is needed for these checks. Production, models and consumed batches remain unchanged; new candidate upload requires its own exact-source/destination allowance.

## Current — 2026-10-16T13:00:13.224066+00:00: answer-free candidate, local only

P0 exact accepted artifact175f8ae restored independently; candidate parent230cf6a preserved. Per suen's explicit P1 scope decision, new public assets strip answer fields at build time;78 exact old immutable native files remain declared SHA-bound compatibility exceptions. Their1446answerIndex fields are historical exceptions, not zero-answer evidence. New/renamed/changed answer-bearing objects fail the build.

Worker dependency graph and full assessment data are packaged under provider-reserved `_worker.js/`; all189full curriculum objects and original scoring keys remain server-side. Public curriculum/static fallback is stripped. Legacy vocabulary/study-guide reads use an authenticated private/no-store endpoint, denying anonymous users and non-GET; source-mode tests retain the existing ASSETS fixture path. Shared browser modules and original native bytes remain. Actual static plus Worker response audit covers1416public files, with78legacy exceptions and0new answer fields;preview1138public files.103focused checks passed, then11affected audit/auth tests passed after response-audit enhancement.

Provider semantics: project production/preview fail_open must both be false on GET; a deployment omitting fail_open is N/A, not UNKNOWN. This is the acceptance rule for the later authorized provider window; no GET, project creation, Paid fault experiment or provider claim occurred here. Raw private modules34778187bytes, aggregate gzip estimate5563313bytes; this is not a provider compilation/upload size measurement. Registered publisher/module-package and actual provider acceptance remain pending. No model, source outbox, central write, push or production release. P2 is hard-blocked by the explicit formal-write prohibition: real source/Queue/central receipts require a bounded authorized write window; see /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/P2-01a144be/REPORT.md. P3 is unstarted. Full189 remains incomplete, new student-available lessons0. Evidence: [/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/P1-01a144be/REPORT.md](/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/P1-01a144be/REPORT.md).

Earlier current entries below are history for this build boundary; their scoped evidence and unrelated policies remain.

## Current — 2026-10-15 05:15 PDT: completed-review sources, local only

Full189 remains ACTIVE and incomplete. This supersedes the pending completed-review
source gap in the following historical entry. Original source materials are now
selected independently of submission eligibility: `originalRequirements` contains
only eligible work, while `reviewSources` contains completed, historical-review,
and held materials with `sourceOnly=true` and `submissionEligible=false`.
The193 active guides pass all579 whole-lesson/preserved/historical-review cases;
all48 held catalog entries retain their original warning and source without adding
an objective. Exact prompt/reference/explanation/rubric and source identities remain
available. No curriculum, original evaluator, answer key, historical row, score,
A+/A–F rule, migration or native graph changes.

The context reducer retains preserved/historical-review state entries, including
when extra sources trigger long-context selection. Context layout v3 replaces v2;
common teaching policy v10 and evidence rules remain unchanged. Source-only material
hashes, source descriptors, flags and actual coverage are appended to existing
source_context_prepared events. This is source provenance, not a new release schema.
Model draft validation fails closed unless server state includes that item in
originalRequirements. Existing source submission and preservation guards remain.

214 unique focused tests pass (213 integrated plus one added full189/prefix case;
the five prefix tests were rerun after that addition). Coverage includes579 review
cases,48 held items,193 pending cases,1128 source packets,full189 completed contexts,
student-isolated stable prefixes,real local SQLite exact prompt/material hashes,
ordinary reload/idempotent replay,history and scoring preservation. A first213-test
run caught a missing preserved state in the reduced context; fixed and213/213 pass.
The added corpus assertion initially assumed lesson1572 had source text; corrected
to preserve its existing explicit source-deferred exemption, without fabricating text.
All model responses are fixtures; true model calls0. No external requests or release.

This remains a local/unpushed/unpublished candidate. Source and preview/staging
verification plus exact recovery and cleanup are recorded in the linked report.
Full189 still requires207 model cases/three quality E2E/cache,central accepted
receipts→ordinary My reload,native device/screen-reader,publisher capabilities,
suen formal go/no-go,formal publication and public Status readback. Model allowance0
and expired2026-10-14T12:00Z deadline remain. OPS985af3dd is unchanged/uninstalled.
[Exact evidence and closeout](/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/review-source-01a13f75/REPORT.md).

## History — 2026-10-15 04:47 PDT: original study-guide context and reference repair, local only

Full189 remains ACTIVE and incomplete. On exact Web64b4477,55 of193 active
study-guide items were absent from author context when the student quoted that
item's actual question. The long-context reducer retained only the first original
requirement. Separately,74 structured references (24 arrays and50 objects) were
rejected despite the teacher displaying the complete reference, because the
validator implicitly coerced structured source values to plain strings.

Original requirements now include exact study-guide prompt, typed reference,
ordered readable referenceText, explanation, rubric, item/semantic revision,
PDF/printed page and answer authority. These are curated source items, not a claim
that whole PDF pages were supplied. Long contexts retain all original formal
rubrics plus relevant complete guide packets, prioritizing the current task,
explicit item/goal identity and quoted source question; other guide selection
uses bounded text overlap. Pinned required material is never silently truncated.
Omitted requirement counts remain explicit. A dense annotated paragraph uses the
existing exact excerpt+required-note selector to fit the unchanged22000-character
budget without discarding the selected source or current rubric.

Arrays and objects render all source members in source order, preserving the
existing reader's list/key-value structure. Reference validation accepts complete
readable text or complete serialized source JSON; complete legacy scalar-array
references remain usable. Partial/object-coercion placeholders or a reference
displayed after the student answer are refused. Evidence cites the actual teacher
substring, while the original typed answer remains unchanged for its source
assessment. Existing accepted records and incomplete work are not rewritten.

Context layout v2 places the supplied original requirements with stable lesson
material before private turn fields; v1 is historical. The common teaching policy
and scoring authority are unchanged. The existing source_context_prepared event
records every actually provided requirement's source descriptor and material hash
alongside prompt SHA, passage/note evidence and the explicit coverage counts.
This is additive source provenance, not a new release/authorization schema.

117 focused tests pass, including all193 active selections/references,1128
passage packets, full189 context limits, source immutability, real local SQLite
prompt receipts, private-student prefix isolation, replay/history/scoring,
reading-evidence and original study-guide answer-key regressions. Initial83/84
showed a dense lesson1558 window over budget; exact source-window selection fixed
it without raising limits. Longest full guide reference is756 characters within
the existing1800 reply limit. Real model quality, cache metrics and natural
reference rendering remain unverified; no model/provider/account/device call.

No curriculum/data/App graph, original formal evaluator, answer key, migration,
accepted grades or A+/A–F policy changed. OPS985af3dd remains uninstalled; this
Web change is local/unpushed/unpublished. Preview/staging, exact local Worker
responses, independent bundle recovery and artifact disposal are in the report.
A separate source gap remains: after a whole-lesson legacy completion,
originalRequirements is empty, so voluntary review of a study-guide item does
not yet receive its reference material. The193-item tests cover pending-learning
states; they do not close that preserved-completion review requirement.
Full189 still needs model207/three quality E2E/cache, every central accepted receipt
to ordinary My reload, native device/screen-reader, suen formal go/no-go and Status.
Model allowance0/expired deadline and all release boundaries remain unchanged.
[Exact source, diagnosis, tests, artifact and cleanup](/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/study-guide-source-01a13f17/REPORT.md).

## History — 2026-10-15 04:25 PDT: exact image-note text, local only

Full189 remains ACTIVE and incomplete. User explicitly authorized one source-image
read, then exactly one additional attempt after sandbox DNS failure. The second
attempt returned the existing lesson1462 footnote-9899-2 PNG:11,049 bytes,533×150,
SHA-256146a53fecde8bf22aefcbd798a16494049c2fcc4b546b992ec5f8949c9e7f6bc.
The prior unavailable note is now faithfully transcribed from those verified
pixels, preserving 幡然/fānrán, the definition, both examples and 也作翻然.
Layout whitespace is joined; the boxed part of speech and typographic separators
have explicit plain-text normalization. The original image/reader/curriculum and
native content remain unchanged; one exact original is retained as source evidence.

The transcription is enabled only for its exact lesson/note/reader digest,
original single-image block and unique media receipt (URL, SHA, bytes, MIME and
size). Changed or absent identities/receipts remain unprovided and cannot silently
inherit this text. The existing readerSha256 convention is SHA-256 of
JSON.stringify(parsed reader), distinct from raw file bytes; both are documented
in the source evidence. Text SHA, image SHA, normalized representation and
imagePixelsProvided=false travel with the actual supplied note. The model receives
verified text, not image pixels. Existing source_context_prepared events save the
included transcription metadata plus prompt SHA, source offsets and note IDs.
No new scoring contract, authorization schema, database migration or grading rule.

78 focused tests pass on Node24.18.0: general/formal prompt preparation, real local
SQLite source-event persistence, replay idempotency, unchanged formal score/input,
15 source mismatch variants, stable student-separated prefixes,1128 bounded corpus
source packets, stream recovery and A+/A–F scope preservation. Model responses are
local fixtures only. The initial test failure and correction of raw-byte versus
existing parsed-JSON reader digest are retained. Preview build, exact local Worker
responses, final source identity/recovery and artifact cleanup are recorded in the
linked report. No source push/install, provider account call, device, registry,
publication or model call; OPS985af3dd remains unchanged/uninstalled.

Real model207/three E2E/cache metrics, central per-event accepted receipts through
ordinary My reload, native physical-device/screen-reader acceptance and formal
suen go/no-go/Status remain outstanding. Model allowance0 and the expired deadline
stay unchanged; C2 remains withdrawn with incomplete telemetry. New source and
artifact hashes require prospective exact binding, not reuse of older manifests
or request/body proposals. This source repair does not establish live recovery.
[Exact source, acquired image, tests, artifact and cleanup](/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/image-note-01a13f17/REPORT.md).

## History — 2026-10-15 04:01 PDT: original annotation completeness repair, local only

Full189 goal remains ACTIVE and incomplete. Exact prior candidatefc8a53f showed
56 broken formal-source packets across26 lessons in1128 bounded first/last
selection cases (188 lessons with text, three character budgets, two positions).
The lesson1572 approved source-missing exception is unchanged. A formal excerpt
now enters with every referenced original annotation; surrounding text shrinks
with exact offsets until the complete source packet fits. A pinned passage that
cannot fit, or depends on unavailable annotation content, refuses before model
invocation. Optional cue notes cannot crowd out required notes. Full coverage
includes the actual serialized coverage field in its character budget.

One additional source gap is explicit: lesson1462, footnote-9899-2 is an original
image-only note (media-4bc0b5d3090892e77319), not readable text. General dialogue
sourceCoverage marks it unprovided, with annotationsExact=false; its original
media ID is retained. A formal request explicitly requiring that full passage
refuses source_annotation_unavailable. No image was downloaded/OCRed, no source
transcription was invented and no model image-reading acceptance is claimed.
Other fully supported passages from the lesson remain selectable.

74 affected tests pass on Node24.18.0, including1128 corpus packet cases with
zero dangling selected annotation references, original rubric/prompt prefix,
source immutability, scope/scoring preservation, local SQLite idempotency and
stream/recovery regressions. Preview build and staging check pass. These are
local checks; no model/provider request or live grading occurred. The two initial
failures exposed the image-only source gap and preservation of a full quoted
passage; their evidence is retained. Real model207/three E2E/cache, central
per-event accepted receipt to ordinary My reload, device and formal release/
Status acceptance remain open. Model allowance0/deadline unchanged.

Only two server prompt-preparation modules, one focused test and these manuals
change;189 curriculum files, source annotations/images, historical grades,
88-new-answer scope, A+ exclusion and A–F rules remain unchanged. OPS985af3dd
stays local/uninstalled; this Web candidate is unpushed/unreleased. New artifact
and source need exact rebinding before any future release; older artifact hashes
or provider budgets are not silently reused. No native content pointer moved.
[Exact source, local artifact, evidence, gaps and cleanup](/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/material-completeness-01a13f17/REPORT.md).

## History — prior local response/config contract correction


Current scope: local-only candidate; no push, installation, registry change,
provider call, device/model operation or stable change. This summary supersedes
older local-candidate claims only; their evidence remains historical. The installed
5954144f publisher and disabled native channel are unchanged. The full 189-lesson
goal remains incomplete and paused; every future serial handoff must include its
full original text, evidence, gaps, budgets and authorization boundaries.

Actual saved preview config is recognized but remains NO-GO because fail_open is
true. Require explicit false, typed known metadata, an explicit environment/binding
inventory, no secrets/services/queues/unknown bindings and no production D1 IDs.
This is a local validator, not permission to alter live configuration.

The existing schema-v1 receipt now binds public_response_manifest to its exact
source and upload digest. A source-owned offline runner executes the exact staged
Worker with only local ASSETS; network, D1 and deferred work are denied. It computes
every public path, including all 189 load/sanitize/JSON.stringify responses and
both root entrypoint flag settings. The publisher independently recomputes before
provider reads and again before consumption/upload; missing/duplicate/substituted
responses and inadequate request/byte budgets fail closed. Provider-only controls
remain pending runtime acceptance. No curriculum or Worker runtime was changed.

Phase and shared http_budget.max_response_bytes bound decoded public readback;
actual bytes persist in the same non-resetting journal alongside request/API counts.
An oversized received chunk is recorded and terminates the phase. These are body
bytes, not total wire traffic: provider API bodies, multipart/compression and TLS
framing are not claimed as measured. API reserve remains40 per phase/160 shared;
no budget increase is granted. Full artifact/readback inventory and restoration:
[unique local report](/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/native-contract-01a13eca/REPORT.md).

## Native artifact capability candidate — local only

The existing release builder exports buildNativeTransactionArtifact for explicit native-stage/native-activate artifacts. Staging preserves the exact accepted payload and stable pointer; activation retains prior immutable URLs while using the new formal Web projection. These outputs remain rejected by ordinary formal-stable validation. Only a separately registered native operation may publish them. No source stable pointer, App asset, production resource or model was changed. Matching publisher source and finite approval are required before use; the older1200HTTP proposal must be resized if complete Web readback exceeds it.

## 2026-10-14 PDT — local native candidate synchronization

`npm run check:native-content:candidate -- /absolute/output/candidates/version/receipt.json` verifies a clean current Web carrier against the reviewed immutable native candidate without moving `latest-stable`. Set `YW_NATIVE_CONTENT_DEPLOY_ROOT` to that candidate output root. It rebuilds the current graph, requires approved audit and matching semantic identity/counts, verifies every manifest/object byte and the release receipt, and requires the candidate receipt source to be an ancestor. The Android importer must independently validate the same pointer, audit and source-tree lock.

Success is `candidate-synced-local-only`, with `publicationAllowed=false`. A blocked candidate retains null deployment/time fields. Default `check:native-content:deploy-sync`, formal staging, immutable public readback, device acceptance and stable activation are unchanged release gates. A UI-only carrier advance reuses the existing immutable graph rather than inventing a new publication receipt.

<!-- yw-native-projection-01a13a52 -->
## 2026-10-14T12:20:05.904475+00:00 — Native learning projections repaired locally; compatibility remains open

Read-only tracing confirmed the 189-lesson native generator omitted the existing
241-item study-guide catalog (193 active, five source PDFs) and 1,697-item
formative manifest (189 lessons, 48 tombstones). Both Web source documents remain
intact. The generator now verifies them against the existing curated builders,
preserves every field, binds exact source hashes and emits both immutable objects,
core entries and aggregate counts. It rejects stale/cleared source projections
instead of treating missing data as zero. It does not change scoring or history.

Node24.18.0 passed all28 native-content/study-guide tests, including two byte-identical
builds, full source equality, source-loss rejection and URL/privacy checks. The first
iteration passed27/28; one additional object-count assertion needed the two added
objects. Second iteration passed28/28, within the declared two-iteration limit.
No native test was removed or weakened. No stable pointer, bundled App asset,
signed APK, device, external service or production state changed. The old exact
blocked189 native lock remains unchanged, so this local source repair does not
accept a new native graph. Full189 release/model/central receipt/Status gates remain
open. Source, verification and rollback: [task report](/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/C3/projection-repair-01a13a52/REPORT.md).
<!-- /yw-native-projection-01a13a52 -->

<!-- yw-registry-revision3-01a138b7 -->
## Current YW textbook registry reconciliation — 2026-10-14T04:48:24.975311+00:00

Approved A completed with4/4GET, zero retries and one locked registry CAS. Accepted textbook source175f8ae42dc5fd58f1b697a76567e79c954d9f7f / Pagesb6f5ac67-8b3b-44cf-9364-67e02d578338; rollback82e372e2-8480-455d-9de0-dcf18dafd3bb. Prior registry, prior_accepted and consumed receipts preserved. This reconciles the existing textbook release; no deployment, upload, traffic, database or model call occurred. Status remains pending without public-write authority.

Dialogue admission candidatef21d9d8 remains unpushed/unreleased. New offline aggregate comparator and11-statement YW batch cover in-flight sessions/calls and post-fence student turns:21negative/positive tests and actual local migration-schema SQL checks pass. Historical nonterminal rows require explicit disposition, never deletion/replay to pass. Source-to-each-UC-accepted-to-ordinary-Myreload, A–F/A+768/692,207calibration/3qualityE2E, real devices, second authorized nonstudent account, shared R2 and real cache evidence remain unpassed. Full189=88+101 scope is unchanged; no completion claim. Paid expiry2026-10-14T12:00Z stays fixed; this task model allowance0.

This paragraph supersedes earlier current-version claims only for this scope; retain all historical evidence. [Single current transaction package](/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-3/TRANSACTION-PACKAGE-REVISION-3.md).
<!-- /yw-registry-revision3-01a138b7 -->

## Offline release admission candidate — 2026-10-14

Unpublished task-scoped source change: `YW_RELEASE_READ_ONLY="true"` rejects valid Web/native submissions before body consumption, identity reconciliation, D1, Queue or model dispatch. It also denies the internal evaluator execution endpoint and the side-effecting learning-health drain. Existing content-type/origin rejection remains first; ordinary reading/history and deterministic lesson-blueprint reads remain available. Absent/false retains prior behavior. No production variable was changed.

For a future approved freeze, deploy this exact source first, then explicitly close admission and set the existing scheduler `YW_BACKGROUND_EVALUATION_ENABLED="false"` through a separately approved configuration transaction; scheduler source and its six accepted pins stay unchanged. The flag does not cancel already admitted work: reconcile in-flight jobs and outbox/Queue before recording T0 and compare the existing source/UC aggregates through every stage. Preserve drafts, mutation IDs, jobs, old scores and all forward data. No auto replay or schema removal. The central receiver is not modified; queue drain remains a separate live gate.

All189 scope, native disposition and real-device gaps,207 cases,3 full-quality E2E and actual source-to-My acceptance remain unchanged. Source integration/clean formal rebuild, actual flag/config readback and bounded business acceptance are still required; this local patch is not publication authority. Evidence: `/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-2/`.

Earlier dated sections below remain historical within their original scope.

## Current local artifact baseline — 2026-10-13T23:22:59.438943+00:00

CI38483467298 passed evidence, blueprint, dialogue, Reading API and binding checks, then rejected the stale tracked artifact manifest. Rebuilt the unchanged repaired runtime from published b6f3b1a:1464files/196192003bytes, full artifact SHA2565209b77255dc6f993b50ab1f99c30c5cba173fb06a1e33dde22139bc1f93045f. Staging verification and exact Node22/24 manifest checks passed. Delta from prior baseline:6new dialogue modules,9changed files including release marker,0removed. Updated only the existing generated baseline; no validation bypass or production acceptance.

## Current local entry-routing repair — 2026-10-13T23:18:35.235671+00:00

Exact-head PR CI38483277443 exposed an early feature-flag read before hostile legacy Web mutation rejection. The homepage branch now checks root path and GET/HEAD before reading YW_DIALOGUE_ENABLED; original authentication/origin/content-type rejection remains unchanged. Node22.21.1 and24.18.0 each pass107 evidence/entrypoint checks. No thresholds or assertions weakened. New exact-head CI and artifact verification pending; no deployment. Previous local preload and full189 evidence remains valid within its stated limits.

## Current local module preloading candidate — 2026-10-13T19:42:14.998115+00:00

Six existing immutable dialogue dependencies are now modulepreloaded to remove serial discovery delay. No lesson/source/score or API contract change. Node22 frontend/cache51/51 pass. Same local weak-network profile150ms/200000bytes per second, disabled cache, three first-readable-text samples2823.4/2859.3/2828.6ms, all below3000ms; actual CSS391x846, no overflow. This is one-lesson local browser acceptance, not all189/production/real-device acceptance. Historical failing3006ms sample retained. Evidence: /Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a13550/preload-performance-01a135d5.json. All model/central/native/formal-release gates remain open. Earlier current section below is superseded by this entry, its evidence preserved.

## Current local recovery, accessibility and stream candidate — 2026-10-13T15:38:41.089369+00:00

Serial owner codex-01a135d5. Offline drafts remain editable; reconnect reads saved state once without resubmission. Expired-account response restores the login entry and keeps Send disabled. Node22 focused frontend/cache50/50 and real synthetic-browser offline/reconnect pass; real-account, model, central/My, native and production gates remain open. Reading/media behavior from the preceding candidate is preserved. Exact evidence and limitations: [OFFLINE-RECOVERY-01a135d5.md](/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a13550/OFFLINE-RECOVERY-01a135d5.md). No paid call, push or deploy; all189 goal and14T12:00Z expiry unchanged.

Actual keyboard checks now cover dialog focus restoration, annotation controls, material tabs and fullscreen page/return. A195px header overflow was repaired;391px header remains compact. Screen-reader speech, actual200percent zoom and physicalIME remain unverified. Partial audit: [ACCESSIBILITY-01a135d5.md](/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a13550/ACCESSIBILITY-01a135d5.md).

Synthetic browser partial→explicit continuation accepted with2 fixture callbacks/0 providers,one student turn and retained new draft. Reconciled stale pending-status labels; frontend/cache51/51 passed. Real provider accounting is still unverified. Evidence: [STREAM-CONTINUATION-01a135d5.md](/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a13550/STREAM-CONTINUATION-01a135d5.md).

## Historical local reading candidate — 2026-10-13T14:56:38.600580+00:00

Serial owner codex-01a1359c. Policy v10 / opening v3; all189 goal remains active. Current review evidence: [/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a13550/LOCAL-READING-REVIEW.md](/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a13550/LOCAL-READING-REVIEW.md). Textbook reader supports every registered lesson page, horizontal navigation, bottom controls and click-to-full-viewport/click-to-restore with Escape. Exported rich source retains paragraphs, line breaks, lists, tables and safe links. Explicit source footnotes now follow their references as collapsed inline notes (Hongmenyan89); unmatched notes are preserved. Media has one exclusive category: 圖片影音 holds a continuous lazy-loaded gallery and audio/video; 參考資料 holds non-media destinations. All189 lessons retain661 media objects with0 cross-category duplicates (403 duplicates across113 lessons removed). Overview and fullscreen navigation are preserved. These reading details are acceptance requirements for subsequent changes.

Node22/24 focused42/42 passed before the gallery; current media-dedup frontend40/40 passed across all189 lessons. Previous full429 evidence remains historical. No lesson source/curriculum or historical grade data changed. No provider calls, push or production release. Model quality, central→My, native interaction and formal acceptance gates remain open. Preview resources remain active for user review; full task cleanup and all189 completion are not claimed.

## Historical unpublished author-conversation/source-material candidate — 2026-10-13T12:46:22.319718+00:00

All189 replacement remains active. Candidate includes author-led original learning stages, exact source text/annotations with provenance, device drafts and continuation, three reading versions and complete copy/export. Poetry and modern-text doubts, initial impressions and corrections now persist as owner/session-scoped append-only dialogue notes, with same-version source positions and red marks across reading views. Original guesses and all corrections remain; these notes confer no score or original completion receipt. Classical original handlers/rubrics and historical records remain authoritative.

226 focused tests pass on each Node22.21.1 and24.18.0, including source contexts, all-genres notes, idempotency, account isolation, original grading and immutable asset imports. Worker smoke compilation passes in memory; no new model/provider call or production mutation. Earlier full-suite snapshot408/349pass/59fail remains an unresolved frozen-v6 calibration compatibility gate. Quality calibration/207cases/full3E2E stay deferred until APIS update, without new paid calls or deadline extension. Real browser all-genres red marks, nativeIME/touch/weak-network/performance, UC central→My acceptance and formal release remain unpassed.

Latest user requirement: optimize AI integration using fixed shared instructions and per-lesson parameters to improve prompt-cache reuse, while retaining actual original text/annotation access. This new phase is handed off, not implemented or measured here. Second-compaction gate requires serial continuation after this atomic step; the exact committed source, restoration instructions, remaining gates and evidence are in /Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a134ff/HANDOFF.md. Owned browsers/server/build/download are closed or removed; task worktree is being committed and removed with its branch preserved. No push or deployment.

Earlier connectivity and release sections below are historical baselines and do not validate this candidate.

## Historical dialogue connectivity accepted; quality deferred — 2026-10-13T11:04:37.969319+00:00

Owner explicitly requests only successful AI dialogue while APIS models are being updated. One real Hetang turn passed on isolated YW88bc290/Pages132032f6 and private APIS8498919/versionb93868fb at0%; formalYW175f8ae/Pagesb6f5ac67 and APIS53dbb568100% remain unchanged. At11:00:54Z requestf83b76ae returned a154character reply in five persisted deltas; source revision8, one call row and browser reload equality verified. Actual providerCount1,brokerCompleted,true,no fallback/hedge/background. Serverfirsttoken886ms,browserfirstdelta2788ms,complete3959ms. Usage1780input+254output=2034;1169microUSD conservative tariff-equivalent,notinvoice. Original3 failedE2E rows retained, cumulative4/120.

Transport/persistence/accounting acceptance only: model teaching quality,28calibration,full3lessons and69/207language calibration deferred, not passed. Model-generated score55 is retained as an isolated raw output and has not been quality validated; no central or historical rescoring. Old3.8 calibration15unconfirmed/13unrun closedwithoutreplay. Newcalibration activation disabled. All189 scope preserved. UC production controller and source→central→My write/readback remain owner-gated; no formal release.

Evidence and recovery authority: /Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a132c3/DIALOGUE-SMOKE-RESULT.json and CHECKPOINT-ALL-LESSONS.md. Consumed90s deployment timed out/noID and was readback-absent; independent180s same-artifact1POST returned handle and exact4GET reconciliation confirmed deployment. No old publisher replay. Unique source/proposals and receipts retained; task-owned build/dependencies/checkouts being removed after source/handle checks. NativeApp pointer unchanged; partial-stream continuation, fullaccessibility/nativeIME/twolegacy touchchecks remain unpassed.

## Historical single-dialogue smoke scope — 2026-10-13T10:36:51.163846+00:00

Owner defers model quality verification during the planned APIS model update; only a real AI reply, source save and browser reload are requested now. All189 scope and historical work remain. Current isolated sourcee695dbb/Pages6d270ed2 and APISb8dd01e/32bf54d3 at0% verified; formalYW175f8ae and APIS53dbb568100% remain unchanged. Gemini3.8 stopped:15 primary cases unconfirmed/nooutput,13 unrun;3E2E calls remain counted. Quality28/full3E2E and language promotion deferred, not passed.

This candidate permits gemini-3.5-flash-lite only under exact server policy yw-dialogue-smoke-model35lite-20261013-v1 inside the existing private owner553 capability,120-call namespace and14T12 expiry. One new logical turn,max3sequential same-model attempts,stop on success or terminal failure. No rubric weakening or invented score. Full calibration activation is disabled for the smoke deployment. APIS paired new private0% candidate required. Source write/readback is isolated; UC production and formal go/no-go remain gated. Runtime pending publication and real test; current evidence /Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a132c3/CHECKPOINT-ALL-LESSONS.md.

## Historical isolated acceptance and HTTP failure repair — 2026-10-13T08:55:22.361406+00:00

YW source28a6c064 / Pagesd0a86416 and APIS source22b8823 / version6e3cb4e6 at0% are deployed. Formal YW175f8ae / Pagesb6f5ac67 and accepted APIS53dbb568 at100% remain unchanged. Both trusted isolated windows expire2026-10-14T12:00Z. Actual Gemini3.8 calibration:1/28 attempted,Google503,brokercomplete,nooutput;0semanticpasses,1unconfirmed,27unrun. Actual Hetang second logicalcall timed out after12000ms awaitingheaders,brokercomplete,nooutput. Max3 was correctly bounded by the original21s deadline: insufficient time remained for another full attempt. No deadline, lease, model, credential or retry limit is changed by this patch.

A verified runtime defect lost providerAccounting on HTTP failures before the first stream delta. This patch adds the same bounded accounting to terminal private-stream HTTP errors and validates exact request/model/attempt bounds in YW before retaining it. Unconfirmed leases remain explicitly unconfirmed; successful usage and scores are never synthesized. Existing failure rows are not rewritten. New local regression tests cover full3 failures, unconfirmed completion,12s timeout deadline stop, source persistence, and mismatched receipt rejection. The patch is not deployed. Source tests and actual evidence live in [/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a132c3/CHECKPOINT-ALL-LESSONS.md](/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a132c3/CHECKPOINT-ALL-LESSONS.md).

Paid dispatch paused after these two diagnosed failures; the owner decision was requested immediately. Known new charge unavailable,336000microUSD new reservation retained; remote cumulative conservative1522267microUSD including10267known. E2E retains original2/120 consumption, no reset or replay. Actual export verification passed; basic mobile/desktop UI and keyboard focus passed, but dialog accessible names needed an unpublished fix. Full calibration, complete3E2E,9promotion,69/207rolling calibration, successful/partial retry accounting, second testaccount, nativeIME and two baseline touch failures remain open. UC PR13537cf3c4 passed13CI but production controller/go-no-go and real centralwrite/readback are still required. NativeApp stable pointer remains unchanged/incompatible; formal release is NO-GO.

Validation: Node22.21.1 and24.18.0 each pass APIS272 full workerd checks plus27 focused retry checks, and YW379 dialogue checks. Both runtime bundles compile. Two dialog names are now associated with their headings; this still requires deployed browser verification. Actual provider recovery is not established.

Earlier dated sections below are historical where superseded.

## Historical model38 isolated candidate — 2026-10-13T07:52:38.166675+00:00

User authorized an alternative model and full recalibration after confirmed Gemini3.6Flash503 failures. Gemini3.8Flash is the new explicit isolated target; original13 calibration receipts, known10267micros and unknown924000micros remain immutable. Independent amendment5 contains all28 reviewed cases, one primary and at most one diagnosed recovery each, max56 single-provider attempts. Separate E2E retains the original cumulative120-call namespace and max3 sequential same-model attempts. Trusted activation is v2; all isolated pins expire2026-10-14T12:00Z. No production default/fallback or accepted100% version changes.

This source is unactivated until exact candidate build/tests, registered publication and readback. No model38 provider result exists yet. All189 remain scope. The actual Hetang export now passes file/server equality (74376bytes), while its saved answer remains unconfirmed with no invented assessment. UC37cf3c4 CI passes but controlled production rollout and source/central/My write-readback require owner go/no-go. Real28 semantic calibration,3 complete dialogues,207 supplemental cases, continuation/accounting, second account, nativeIME, accessibility and two baseline touch failures remain open. Native stable pointer unchanged. Evidence and resource ownership: continuation-01a132c3/CHECKPOINT-ALL-LESSONS.md.

Earlier current sections below are retained history where superseded.

## Historical execution and unreleased followup — 2026-10-13T06:07:00.854950+00:00

All189 lessons remain in scope. Isolated Pages9ee0199e-b021-4721-97cc-d4618927390f serves a5748476922a3598672de98af8bdf89525ba5e0b; exact05:28Z control readback is retained. FormalYW and APIS100% are unchanged. Seven amendment4 cases have been touched: one JSON-content-type rejection without a remote row, six terminal gateway failures, no model output or semantic pass. The driver header was repaired and26 checks passed on Node22/24. The owned Hetang read acknowledgment and one real scored-response attempt are preserved; that attempt returned503/unconfirmed, no score or completion was fabricated. Known new model cost remains unestablished; all remote unknown reservations are retained. Shared model circuit and repeated Google503 prevent meaningful further calibration; user direction was requested immediately, no fallback or replay performed.

Unreleased followup now excludes the69 pending supplements across52 lessons from completion while preserving their待校準 status and existing teacher-review path. Nine representative requirements still require actual calibration. Lesson limits derive from complete planned remediation times1.5, minimum120;1477=135 and1534=137. Source-owned save templates are status events, not new teacher turns; historical turns are preserved. Three grammar items now have the reviewed narrow-context primary sources, without mandatory grammar labels; regenerated curriculum still totals189 and no model acceptance was inferred.335 dialogue checks passed on each pinned Node22.21.1/24.18.0; source Worker smoke bundle compiled, not a release artifact or deployment.

The owner extended paid authority to2026-10-14T12:00Z. Deployed activation remains2026-10-13T12:00Z until the next necessary isolated publication updates all pins; no expiry-only publication. Representative full dialogue,28 semantic cases, rolling207 supplemental cases, central write/readback, retry accounting, second account, real download, native IME, accessibility and two baseline touch failures remain open. Mac is locked; web export reports generated but no new downloaded file is confirmed. Native stable pointer is unchanged/incompatible. Used.release/.acceptance derivatives were removed,382351936bytes; unique evidence retained.

Current checkpoint: /Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a132c3/CHECKPOINT-ALL-LESSONS.md. All dated sections below are history where they conflict.

## Historical all-lesson candidate and authority — 2026-10-13T04:13:40.301264+00:00

Projection correction — 2026-10-13T04:10Z: the unexecuted amendment4 packet now pins the same privacy and Web-resource JSON projection served by the release builder, with each raw curriculum digest retained separately. All28 case specifications, questions, answers, rubrics and source reviews are unchanged; six lesson1498 source pins changed; all prompt pins are unchanged. The shared helper and packet fixed-point check prevent release-time hash drift.99 focused checks pass on Node22.21.1 and24.18.0, including all28 source admissions through the actual handler with synthetic model responses and pre-reservation semantic-tamper rejection. This establishes offline projection compatibility only; no model calibration, runtime acceptance or publication is claimed. The previous unexecuted packet is retained byte-for-byte in `continuation-01a132c3/AMENDMENT4-PROJECTION-PREDECESSOR.packet.json`; correction and verification are in `continuation-01a132c3/AMENDMENT4-PROJECTION-REVIEW.json`. The seven historical calls and their costs remain unchanged.

All189 lessons are the delivery scope; three representative lessons remain validation samples. Full189 generated curriculum now maps1633 source items and1697 formative units, with193 active study-guide items. Original869formal/1021formative objects, historical grades/completion/drafts and annual A+768baseline/692threshold remain preserved. New88compulsory lessons add676 formally scored/displayed units plus88 non-scoring selfreports; every new unit is excluded from the existing A+gate. Effective policy yw-formal-scope-20261013-v2 begins2026-10-13T02:03:44.252Z for newanswers only. Exact descriptors are in FORMAL-SCOPE-CANDIDATE.json, not this prose. UC compatible consumer and authenticated central acceptance remain candidate work.

Lesson1572 is ownerapproved supplemental pass with zero fabricated score; source missing正文 remains recorded. All67classical/traditionalpoetry lessons have source-linked vocabulary/functionword/grammar area presence, not an exhaustivelexicalinventory or semanticpass. Of69new supplements,52 carryXCentryIDs/pages and17 authoredgrammar analyses now contain14 source-context-reviewed and3 pendingverification items; separate five representative grammar items are source-context-reviewed. All22 remain authored teaching analysis, never dictionary authority; all nine representative real-model language calibrations are pending. Modelcalibration remains separate from source verification.

Conversation now hides source-owned bookkeeping in the materialdrawer; grades and correction controls remain on demand. Original source records are retained. Node22/24 curriculum16 and E2Edriver17 checks pass; source scope164 perversion passed independently. Frontend32 and partial-retry backend83 checks passed. Final dialogue328, native23 and release-site7 checks pass on Node22.21.1/24.18.0. Broader integration completed with two mobile touch-scroll failures reproduced on635299 baseline; not passed. The predecessor ee2cc4e exact CI38343620947 passed both pinned Nodeversions. Its source-projection correction passes99 focused checks perversion; the corrected source requires a new artifact/CI and real acceptance. Historical-local-answer edit defect was found in independent review and repaired with actual input-event→Send/reload tests29 perNodeversion. Local synthetic desktop/390x844 checks and actual exported-file readback passed, separately from real model evidence.

Amendment3 expired2026-10-13T02:13:38.293Z and is closed withoutreplay. Three newattempts involved2uniquecases,0passed,22unrun; cumulative7attempts,known10267+unknownreserved420000microUSD,588000reserved. Realfirsttoken6055ms missed5000target. User subsequently authorized alltaskcosts and directcontinuouswork, superseding pendingcostapproval and serialhandoff instructions only. Newamendment4 and separate120call fullE2E remain finite/sourcepinned, may execute aftercandidatechecks; nooldledgerreset. Exactauthority COST-EXECUTION-AUTHORITY.json and closedwindow CALIBRATION-WINDOW-3-CLOSEOUT.json.

Currentisolatedlive source635299bd8f4d1a85bffe583ba5e34f8180307e8e / Pages7ca300f6-7744-4ed6-90de-4615af0825f4. FormalYW175f8ae/Pagesb6f5ac67 remains unchanged. APIS exact02569 candidate fcf90a5e-6e2e-4e7f-be3d-b59670e6d488 is attached at0%, accepted53dbb568 remains100%; deployment06e12644-749d-4470-bcb3-802848c15fde passed source/bundle/config readback at2026-10-13T04:02:35.318Z. Actual provider retry/accounting remains unverified. Newall189/score-only/streamretry source is not yet deployed. Formalproduction remains subject to actualgo/no-go evidence; do not infer acceptance from tests orcostauthority.

Requiredremainingacceptance: fullreal semantic/persona/difficultycases; complete3dialogues with尚友; same-model sequentialmax3retry andpartialcontinuation/accounting; actualUCsource→consumer→reload; secondrealaccountisolation; real-dialogue export (local synthetic actual file already verified); nativephoneIME; paid120vsdocumentedlongremediationpaths; accessibility; all78 supplemental language items across54 lessons real calibration (28initialcases cover9representativeitems,69remaining need individual acceptance); reversibleexactrelease andpublicStatus afteracceptance. Rootownsresourcecloseout; allchildren FINAL-only and exactdispositions recorded.

Native compatibility remains independently blocked: canonical importer rejects current first-read wire format and189reader graph; reviewed development-only importer/runtime patches are being prepared. Stable191 pointer remains unchanged, no App activation or APK release is claimed. This does not stop isolated Web acceptance. Normal authenticated browser dialogue route is usable; no session credential file was created.

Canonical current evidence: /Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a132c3/REPORT.md. All conflicting dated sections below are historical.

## Historical all-lesson implementation — 2026-10-13T01:44Z

Suen explicitly requires all189 lessons; three former pilot lessons are representative validation samples only. Preserve the complete original internal structure, source requirements, validation, records and scoring; the normal learner flow completes these through conversation with minimal extra confirmation. Four GPT-6 Astra children own curriculum, frontend, source assessment and independent acceptance review, with exact per-child convergence and runtime-artifact closeout. The source candidate remains unpublished to formal YW.

All189 curricula and original869formal/1021formative/193active-guide mappings are generated. The source-owned learning-turn planner collects immutable student turns and invokes original scoring evaluators; server-side task/version/idempotency checks remain authoritative. Public and resumed curriculum projections redact answer keys. Existing grades/completion and source rubric versions remain unchanged; new unscored mastery remains separate. Supplemental classical-source coverage and real semantic acceptance are still being completed; generated files are not proof of teaching acceptance.

Exact lesson1572《聽聽那冷雨》 is now an owner-approved supplemental pass, per direct instruction「這篇直接視為通過，因為是我補充的」. Its missing正文 source remains honestly unverified; no PDF download, fabricated response/numericgrade or historical rewrite is permitted. The source-controlled exemption is exactlesson-only and non-scoring. UI shows「已通過（補充篇目）」. Authority: continuation-01a132c3/OWNER-EXEMPTION-1572.json.

Private acceptance live635299/Pages7ca300f6 uses the separate syntheticDB and original APIS0%candidate. Amendment3 recovery attempt3 returned partialstream then confirmedFETCH_ERROR/brokercompletion without usage/finalassessment; same-receipt readback passed. Seven cumulative calls,10267known+420000unknownreserved microUSD; paidcalls stopped, no automatic replay. Original deadline02:13:38.293Z and final suen formal-publication gate remain. This does not block independent local implementation. Exact evidence and current gaps: [continuation report](/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a132c3/REPORT.md). Older sections below are retained history where superseded.

## Historical finite continuation implementation — 2026-10-13T01:04:56.532337+00:00

Suen confirmed amendment3 at2026-10-13T00:54:51Z; authority is `continuation-01a13217/AUTHORIZATION-3.json`. Four immutable old calls remain:4678microUSD known plus252000 unknown reserved. New distinct namespace allows26 new attempts for24 unchanged fixed cases and at most2 recoveries,30 cumulative and2520000microUSD cumulative reservation. First new intent starts60minutes; hard expiry remains2026-10-13T12:00Z. The clock started2026-10-13T01:13:38.293Z and expires02:13:38.293Z; it never resets. Formal publication still needs independent suen go/no-go.

The executor now reconciles all four historical receipts, enforces the cumulative budget atomically, and blocks further paid work on unresolved provider outcomes. Confirmed503 recovery requires same-target receipt-pinned provider/broker/no-output evidence,2minute then4minute/provider cooldown and at most2 recoveries; third consecutive503 stops paid execution. Semantic recovery needs a recorded diagnosis/correction and permits at most one percase. Generic503 never proves broker completion. The existing APIS response does not carry that confirmation, so an operator joins the same-request readback using the bounded diagnostic allowance, pins it in the existing calibration contract, tests and publishes the exact isolated source before recovery. No shared APIS change, new authority schema, fallback, hedge or ledger reset.

Three consumed packets are preserved byte-for-byte. Fixed case/source/prompt digest remains4fb2ac792516d95c00022ad08bda42063e8606bec4989b3d46bc6b86c6a67317 and strict evidence validation is unchanged.156 focused checks pass under Node22.21.1 and24.19.0. Isolated0af3328/Pages72bd02fe is deployed. First fixed case returned real stream/5589microUSD but exposed a question/rubric mismatch; second returned confirmed provider503 with broker completion/no output and retained84000 reservation. Same-owner readback matched; exact receipt-pinned recovery is prepared, not yet executed. All old rows remain, cumulative6 attempts,10267known+336000unknownmicroUSD. Full twelve-part target and accepted Web/record/restore evidence remain in the predecessor TARGET-STATUS.md. [Current continuation evidence](/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a132c3/REPORT.md). Earlier conflicting current statements below are history.

## Historical Web acceptance reassessment — 2026-10-13T00:42:57.951660+00:00

Teacher review action only writes an idempotent own-session marker; it does not send notifications. UI save/duplicate/reload passed2026-10-13T00:32:57.908Z with one unchanged event/zero model calls. Android APK installation/physical-phone requirements do not apply automatically to this Web candidate. Mobile Web keyboard-layout and Enter checks passed; physical IME is separately unverified.

Runtime remains df42b7e/Pagesf407ce01 on the isolated host; formal175f8ae and the full twelve-part objective are unchanged. The expired calibration window does not stop independent Web work. No new paid call or production approval is inferred.

Current requirement-by-requirement disposition, root causes and evidence: [/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a13217/TARGET-STATUS.md](/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a13217/TARGET-STATUS.md). Earlier conflicting entries below are history.

## Historical isolated acceptance — 2026-10-12T22:13Z

Amendment2 source df42b7e874af454641cceb1a6a4097b82c452f10 deployed to isolated Pages f407ce01-c5b4-4d5a-a716-84c86f06f49b at 2026-10-12T22:00:46.394705Z. Restricted artifact ebaade2dbcf6e0052d29b9cbf59e243b58c5138bb2ae3f22976dd0e57099736c.142 focused checks on Node22/24 and exact CI38313823541 passed. Formal YW baseline175f8ae/Pagesb6f5ac67 and APIS53dbb568@100/66cfaab9@0 remain unchanged.

Two new distinct fixed cases each reached exactly one gemini-3.6-flash call and returned confirmed503; broker completion confirmed, no fallback/hedge/background calls. Same-case receipt readbacks matched. Cumulative4/26 attempts;4,678microUSD known plus252,000 unknown reservation, conservative256,678microUSD.22 attempts remain but the immutable first-intent deadline is2026-10-12T22:21:24.094399Z, not a fresh allowance. Three bounded telemetry queries completed; no recovery proof. Do not replay uncertain calls, replace failed rows, reset the window or weaken semantic evidence rules.

390x844 browser acceptance preserved draft/selection across text/conversation with no horizontal overflow; draft cleared. Three authorized weak-network reads passed (median1162ms), anonymous read401. Original XC mobile 而 entry and PDF132/printed120 image1634x2400 loaded; isolated embedding remains deliberately blocked by same-origin CSP. These are browser checks, not physical keyboard acceptance or embedded dictionary acceptance.

The original twelve-part goal remains incomplete: full semantic/persona/difficulty calibration, physical mobile keyboard, authorized foreign-account and teacher-review acceptance, stream interruption/accounting, independent suen go/no-go, formal rollout/readback and public Status remain open. Previous source-role/mapping defects are fixed and deployed; accepted backup/restore and sourcefanout evidence are inherited. No formal production publication is authorized by this amendment. This documentation update is not another runtime deployment.

Current evidence, immutable receipts, source/rollback pins and full acceptance disposition: [/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a13217/REPORT.md](/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a13217/REPORT.md). Earlier headings are historical where superseded.

## Historical text-role repair, not deployed — 2026-10-12T16:12:14.285549+00:00

Four textbook editor guidance blocks in 劝学 are preserved verbatim as labelled teaching references, excluded from author passages/assessment citations. Original resources, learning guidance (including memorization instruction), scoring rules and stored curricula remain preserved. This is source-role correction, not a new recitation score or waived requirement. The two pilot classical-first-read mapping rows now describe the implemented original process bridge. Same-owner real first-read submit/acknowledge/three corrections now survive reload with original guesses intact; see the linked report. Physical mobile remains unverified.

127focused checks pass on Node22.21.1/24.19.0; formal1256-file artifactea601097f38c1b5eb93b75b82f7df11c8144bb2ffd93402e8107c6f9d3005c3d builds/checks. Two consumed calibration packets remain byte-identical; regression tests reconstruct their exact source by digest rather than silently rebind them to revised curricula. Actual current-source drift blocks the old executor before reservation. Newly prepared24-case digest4fb2ac792516d95c00022ad08bda42063e8606bec4989b3d46bc6b86c6a67317 is unapproved-source-preview, with no amendment authority. Original2attempts/4678known+84000unknownmicroUSD remain unchanged. The reviewed proposal is26cumulative attempts/US$2.184,20minutes,zero retry,firstfailure stop,unchanged expiry; it is not permission. No deployment/provider call in this repair. Isolated runtime remains5045fb9/eb519808; formal YW and APIS allocations remain unchanged.

Current report, exact verification, remaining12-part acceptance, proposed continuation and cleanup: [text-role repair](/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a130b1-text-role/REPORT.md). Earlier current statements below are history where superseded.

## Historical stopped calibration — 2026-10-12T15:52:39.443855+00:00

Approved amendment source5045fb9f22b5b26b45b5005c2a94d0fe255113c1 deployed once to isolated Pages eb519808-5804-4dd6-a8bb-76a9f4d0953e; restricted artifact194b3d959b0f64fa4a4ef55960e30d8efec78be54d127c6108a3fbcbac15407a. Exact CI38272132831 passes on Node22.21.1/24.18.0;126 local focused checks each on22.21.1/24.19.0 and bundle binding check pass. Formal YW remains175f8ae/Pagesb6f5ac67, APIS53dbb568@100/66cfaab9@0 unchanged.

First revised case at15:44:56.122Z returned gateway_unavailable; same-case GET readback matches. One bounded telemetry query returned14/14 events at ABR1, one candidate invocation in15:44:50–15:45:05Z. Identity verified and admission allowed; exactly one gemini-3.6-flash provider attempt returned503 UNAVAILABLE at1053ms; broker completion confirmed; fallback/hedge/background calls0. No model text or usage arrived. This is upstream availability failure, not a semantic calibration result. Old semantic failure remains immutable at4678microUSD; new unknown cost retains84000microUSD reservation. Cumulative provider attempts2, known-plus-unknown conservative accounting88678microUSD.23 revised cases were not executed. Neither failed row may be replayed, replaced, refunded, or reset automatically.

Operation is terminal under the approved first-failure stop rule; the original20minute deadline16:04:46.609188Z and host expiry2026-10-13T12:00Z remain. No automatic retry or new allowance is authorized. Completing24 corrected cases would require a separately approved cumulative26-attempt/US$2.184 amendment, preserving both prior receipts and the unknown reservation; proposal is review-only. Teacher-review denial, real physical mobile/keyboard, weak-network/stream/accounting and full semantic acceptance remain open. Physical device inventory was empty.170 fanout source inventory intents do not mean170 runtime regression passes. Final production go/no-go and publication/Status remain separate.

Current evidence, stopped ledger, diagnosis, restoration pins and cleanup receipt: [calibration report](/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a130b1-calibration/REPORT.md). Earlier entries below are history.

## Historical approved calibration amendment — 2026-10-12T15:41:47.024876+00:00

Suen explicitly approved cumulative25attempts (old failure1 plus corrected24), cumulative conservative reservationUS$2.100,20minutes from the first corrected attempt,zero retries,first mismatch stop; original host expiry2026-10-13T12:00Z unchanged. The amended server admission requires the exact same-owner original failed receipt, preserves all old rows, counts old+new attempts and reservations, and exposes prior evidence in readback. Old POST action cannot trigger a corrected attempt. Neither policy evidence requirements nor validator is weakened. Original packet is preserved byte-for-byte in scripts/fixtures/dialogue-calibration-stopped-packet.json; corrected packet887a2537… uses policyv6/evidencev3 and a distinct amendment namespace.

126focused checks pass on Node22.21.1 and24.19.0, plus actual isolated bundle binding check. Formal1256file artifact5dd9118f… and restricted artifact194b3d95… built. No new provider request or deployment yet at this checkpoint. Existing sourcec2fcf53/Pagesc4fa78f4 remains live until a fresh transaction is consumed. Existing source/backup/fanout evidence retained;170 inventory intents are not170 runtime regression passes. Production gate remains independent suen go/no-go. Physical mobile inventory found the already-running ADB service but no attached device; no pairing or device change was attempted.

Current evidence and authorization: [/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a130b1-calibration/AUTHORIZATION.json](/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a130b1-calibration/AUTHORIZATION.json). The linked dated REPORT.md owns subsequent deployment and per-case results. Earlier sections below are history where superseded.

## Historical prompt repair — 2026-10-12T15:25:26.047996+00:00

Policyv6 makes the existing complete-criterion evidence contract explicit; evidencev3 and validator are unchanged. The real first failed response remains rejected and its original execution packet/ledger are immutable.105 focused checks pass on pinned Node22.21.1 and24.19.0; formal artifact1255files/d2f285b5cbe5b3ff220666cac16d8fed98471f96aa2808a0f0f1468e527bd730. This is local verification, not real semantic acceptance or deployment.

Original paid operation remains STOPPED1/24,4678microUSD; no new call. Completing24 corrected cases needs25 total attempts and an explicit bounded continuation amendment, proposed maximumUS$2.100,20minutes,zero retries,original expiry retained. No implicit reset or production approval. Current runtime remains c2fcf53/Pagesc4fa78f4; APIS and production are unchanged. Exact source, regression, proposed packet and remaining gates: [/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a130b1-prompt-repair/REPORT.md](/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a130b1-prompt-repair/REPORT.md).

## Historical real acceptance — 2026-10-12T15:08:09.731392+00:00

The actual owner553 My browser session saved and reloaded one synthetic first-read mark in the isolated D1: same ownerRef,markId,text and guess; HTTP200. No login replay or teacher-review request. The fixed24-case executor is now deployed only at yw-acceptance.bdfz.net: source `c2fcf53cde109b28f487ac3ebc70aee594146c2c`, Pages `c4fa78f4-5740-4086-8393-6a514164bb53`, artifact8758aa8d91246ac76518c283c8b054bee05d94809d6c37e960ec343305edc40d. Original packet95b8f943... remains exact; Node22/24 each26checks and actual bundle check pass.

Private APIS routing and real Gemini stream/usage are verified by the first fixed case. At2026-10-12T15:03:35.502Z, gemini-3.6-flash returned228 output tokens,5097 input,total5325; first token2817ms,total3179ms; actual-equivalent4678microUSD. The model claimed demonstrated but returned onlycontext_meaning evidence, omittingexplanation andindependent; validateProposal rejected missing_criterion. Raw response,three partial chunks and exact same-case readback are preserved. No grade/assessment was accepted.

The original operation is STOPPED at1/24 under its first-failure rule;23cases remain unexecuted,no retry/reset. This is a failed model acceptance, not a production release. Any corrected prompt/packet and disposition for further calls need explicit handling of that stopped operation; do not silently start a replacement batch or weaken the validator. Formal YW unchanged; APIS baseline100/candidate0 unchanged; hard expiry2026-10-13T12:00Z. Evidence: `/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a1300f-live-acceptance/REPORT.md`. Earlier current sections are history where superseded.

## Historical authenticated acceptance and fixed-case repair — 2026-10-12T14:57Z

Real owner553 reused an existing My browser session. One synthetic first-read mark was saved through the normal UI and verified after reload: same ownerRef,markId,selected text and guess,HTTP200. No login replay, teacher-review request, model call or production write occurred. Evidence: `/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a1300f-live-acceptance/OWNER-SAVE-RELOAD.json`.

The fixed24-case packet reproduces digest95b8f943e519191aba697a0c01984621ee8ea12549e164379363f5ef54a04f09, but the deployed normal dialogue endpoint cannot execute its hypothetical fixture states. The new candidate adds a capability-gated fixed-case branch inside the same isolated API. It accepts only case IDs and ownerRef, uses server-pinned prompts and source hashes, reserves through existing dialogue_calls with original shared count/cost limits, persists partial/result/usage evidence and forbids replay, reorder,source drift or continuation after a failed/unknown case. Fixture sessions use a separate lesson namespace and never write assessments or central evidence. Existing curriculum remains pending; no real grade is awarded. No schema migration,APIS change,new caller or credential is required.

This runtime repair is locally tested and built but NOT deployed. Its exact source/artifact needs a fresh consumed release transaction for the existing isolated project; the earlier publisher window has ended. Original model operation remains0/24,USD2.016,20 minutes from first actual attempt,20 seconds per request,no retries. Each result still needs semantic review before the next case. Private cloud APIS routing remains unverified until the first admitted exact case produces real provenance/usage. Current candidate review: `/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a1300f-live-acceptance/CALIBRATION-REVIEW.md`. Earlier current headings are history where superseded.

## Historical isolated deployment — 2026-10-12T14:36:21.588121+00:00

The isolated host https://yw-acceptance.bdfz.net/dialogue now passes six real public asset/auth/origin/host boundary probes. Runtime `4b5e345de8daad1057e5ff68824bdf057ba4243b`, deployment `ff26a501-1d2d-401a-9bac-16c42791aa5f`, artifact `0e7eb06b470b6f6e9bba9e781769c38bcc48013bc65e622a73b7ffbfa3f70226`. The narrow Pages extensionless-routing repair is live; Node22/24 isolation tests12 each and actual upload-bundle check pass. All1245 unique assets are indexed; the uploader now separates successful upload from hash-index confirmation and retains bounded transfer metrics. Prior missing-index observations did not prove missing physical content.

Formal YW and APIS100/0 allocation remain unchanged; new synthetic D1 and original hard expiry2026-10-13T12:00Z remain. Model calls0. Same-owner authenticated save/reload, foreign-owner denial, actual private APIS version routing,24-case calibration and final production acceptance are still open. No public production release or Status success is claimed. Current evidence and exact resource/rollback/cleanup mapping: `/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a1300f-upload-repair/REPORT.md`. Earlier current entries are historical where superseded.

## Historical isolated routing repair — 2026-10-12T14:34Z

The separate acceptance project is deployed at `yw-acceptance.bdfz.net` from c1c050f, but its first public readback found a self-redirect: the wrapper rewrote `/dialogue` to `.html`, and Pages redirected it back. This scoped repair preserves the incoming asset path and lets Pages handle extensionless HTML; the fixture now models the real Pages redirect. Twelve isolation tests pass on Node22 and24. The user's instruction authorizes fixing blockers to this same isolated deployment; exact new source/artifact will be bound to a separate consumed release receipt before upload. Production YW, APIS100/0 allocation, credentials, synthetic database and expiry remain unchanged; no model calls. Live repair acceptance is pending and is recorded in the linked report when complete.

The large-file upload has recovered: all1,245 unique assets are indexed. Upload ACK and asset-index absence were previously conflated; successful upload followed by upsert-hashes resolves that mismatch without retransmitting acknowledged content. Exact current evidence: `/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a1300f-upload-repair/REPORT.md`. Earlier current-state headings below are historical where superseded.

## Historical isolated acceptance checkpoint — 2026-10-12T13:49:01.231865+00:00

APIS candidate66cfaab9 is attached at0% with accepted53dbb568 at100% (allocationb8f8ce5f, exact readback passed). New isolated D1c45988a6 has13 accepted migrations and Pages yuwen-course-dialogue-acceptance has verified private bindings. Asset continuation stopped: first2 assets acknowledged; next22MB payload unacknowledged at120s, no replay. No Pages deployment/domain or paid calls; student-usable capacity unchanged.33/34 control-plane reads used; original model budget unstarted. Runtime source remains YWc1c050f/APISc757068, not this documentation commit. Exact receipts, rollback and remaining work: [/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a1300f/REPORT.md](/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a1300f/REPORT.md). Earlier preparation/secret-blocker statements are historical. Never replay consumed publishers or increase candidate traffic.

## Historical private APIS acceptance preparation — 2026-10-12T13:05Z

The isolated artifact now reuses APIS through a named private service binding and existing My session; the production Pages caller secret no longer needs to be recovered. Production YW and its credential remain unchanged. Twelve local YW isolation tests and the real workerd APIS transport scenario pass; live deployment/calibration have not begun. Revised exact sources and binding require release review; original expiry/budgets and final suen go/no-go remain. See [dialogue/ISOLATED-ACCEPTANCE.md](dialogue/ISOLATED-ACCEPTANCE.md). Earlier secret-recovery requirements are historical.

## Historical restricted acceptance preparation — 2026-10-12T12:07Z

Suen approved preparation of a separate, expiring, owner-restricted My acceptance entry. The source now checks the designated numeric identity before D1 access, uses only a new synthetic DB, exposes only dialogue APIs/assets, omits central Queue/history, and pins APIS only in the separate acceptance context. Ordinary previews, production configuration, historical data and App content remain unchanged. Owner confirmed the designated account is non-student; successful one-attempt login and exact identity mapping are recorded privately in task evidence. No deployment, remote migration, provider call or learner-capacity change occurred.

117 focused checks pass per pinned Node22/24, including actual upload binding metadata; original Reading API74 passes. See [implementation and first-deployment boundary](dialogue/ISOLATED-ACCEPTANCE.md). First deployment still requires suen's exact source/host/account/artifact review; real calibration remains0/24 and final production go/no-go is separate. The accepted backup/restore and terminal source inventory must not be replayed. Earlier checkpoints below are historical where superseded by this entry.

## Historical source-inventory checkpoint — 2026-10-12T11:42Z

The complete conservative APIS source-reference inventory is now reconciled:116 Workers,42 Pages dispositions,108 aliases/source roots (not108 products), and2,868 unchanged local reference hashes. The existing shared-hub receipt validates. APIS live module SHA81cd964 matches accepted111fa29/version53dbb568 at100%; YW remains the newer textbook release175f8ae/Pagesb6f5ac67. No runtime, data, flag, model call or deployment changed. Exact evidence and finite request ledgers: [/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a12fd6/FANOUT.md](/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a12fd6/FANOUT.md).

Real acceptance remains open. Ordinary YW previews intentionally lack production identity/evidence bindings, and Web mutations require the exact YW Origin. APIS exports Durable Objects, so ordinary Version URLs are unavailable; an explicit0% version override would require the existing governed deployment transaction. A narrow owner decision is pending before preparing any new authenticated preview exception. Do not forge Origin, enable ordinary-preview identity, reset provider quotas or infer release acceptance. The24-case budget remains0used; the accepted backup/restore must not be repeated. Prior checks and runtime artifacts remain unchanged.

Earlier checkpoint sections below are historical where superseded by this entry.

## Historical dialogue candidate — 2026-10-12T11:07:15.466196+00:00

Nine separately recorded language questions now use the same bounded instance/review path while original grades and immutable old curricula remain preserved.99 focused checks per Node22/24 and Reading API74 pass. Production runtime capacity remains unchanged; the approved private backup is retained and disposable restore resources were removed. The only current teaching/calibration state is [PILOT.md](dialogue/PILOT.md), with exact24-case budget and remaining gates in [CALIBRATION.md](dialogue/CALIBRATION.md). Earlier candidate sections are history. Source review now accepts six existing XC images for 于/何/但; semantic calibration remains pending. Explicitly approved encrypted backup and native isolated D1 restore now pass; full28-table/39,540-row typed/schema/sequence comparison and local additive migration preservation pass. See [data preservation](dialogue/DATA-PRESERVATION.md).

## Historical dialogue candidate — 2026-10-12T08:47:07Z

Five original AI formal interactions now share the dialogue budget and commit source assessment, visible reply and usage atomically. Original results and unknown-attempt readback fences are preserved. Feature remains disabled; no new production capacity, migration or paid call. Exact checks, remaining frontend/teaching/restore/release work and the active goal are in [the current candidate contract](dialogue/PILOT.md). Earlier candidate entries below are historical.

## Historical dialogue candidate — 2026-10-12T07:56:32Z

Serial owner codex-01a12ee3. Candidate historical bridging now accepts the original evaluator's passed outcome, preserves non-scoring self-reports and original course completion, retains versioned first-read marks/tombstones, and reads owner-scoped browser/shared history on demand. Append-only correction notes preserve original turns and assessments, with owner isolation, idempotency and export. New dialogue is optional for an already-completed original course. No grade changes or cross-student grants.

58 focused checks pass on Node22 and24; original Reading API74 passes. Synthetic browser saved and reloaded original plus correction. Real shared HTTP/account, model calibration, source-evaluator bridge, backup/restore and release acceptance remain open. Production unchanged; feature disabled and accepted self-study capacity has not increased. Evidence: `/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a12ee3/REPORT.md`. Prior candidate sections are historical; this section supersedes their history/correction/source-reference status.


Source vocabulary type, options, answer and difficulty are retained in dialogue variants, including the pronunciation of 暴. Two dictionary original pages are visually verified; two Beijing examination newspaper question references are text-verified and explicitly distinguished from original papers/official marking. Four textbook/dictionary-grounded language examples are teaching references only, awaiting calibration and not new mastery gates. Source-reference rendering passed a synthetic browser check with no console errors. The dialogue UI now reuses the original first-read source/controller: unpunctuated text,3 marks,12-character summary, exact version/offset checks, annotated-read acknowledgement and original-guess-preserving correction. Owner-fenced transport does not delete local legacy records or automatically reconcile. Ambiguous submit recovers through one same-owner source read. Unresolved original marks block final readiness; vocabulary precedes later discussion. Original controller checks pass30 lessons/102 paragraphs; browser confirms save/unlock/reload/correction/acknowledgement with synthetic data. Full formal/guide evaluator bridge remains unimplemented.

## Historical dialogue candidate — 2026-10-12T06:47:49+00:00

Owner codex-01a12ea0; change `20261012-apis-yw-stream`. Local true-stream/persistence/budget and owner-only My admission are implemented; permanent retention is user-approved. Full-history evidence references and session-stable randomized vocabulary order now pass focused checks and a200-turn synthetic browser readback. Feature remains disabled. Production still serves source `175f8ae42dc5fd58f1b697a76567e79c954d9f7f`; no migration or paid provider request occurred. Accepted self-study capacity has not increased.

See [the current candidate contract](dialogue/PILOT.md) for exact behavior, validation and remaining historical/teaching/live acceptance gates; source evidence is in `/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a12ea0/`. Earlier candidate statements below are historical and superseded by that linked current section.


## 2026-10-11 — Textbook plates from the current-edition PDF (candidate, not deployed)

## 2026-10-12T04:16:33+00:00 — Conversation pilot candidate; production unchanged

The conversation-led three-lesson redesign is a disabled, unaccepted candidate on
`codex/yw-dialogue-pilot-20261012`, based on `175f8ae42dc5fd58f1b697a76567e79c954d9f7f`.
No production migration, student write, paid AI call or deployment occurred. Existing
accepted self-study capacity did not increase. 56 focused local checks pass; live
backup/restore, historical completion equivalence, teacher/privacy policy, real AI
quality/streaming/cost and hard-interruption recovery remain unresolved.

Candidate design/inventory: [dialogue pilot](dialogue/PILOT.md).
Review and exact blockers: [go/no-go](dialogue/GO-NO-GO.md).
Central evidence: `/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/REPORT.md`.
This entry supersedes earlier dialogue design notes for the current candidate only;
it does not supersede the accepted release authority or historical evidence below.


The "原圖" dialog no longer uses the lesson file's legacy page-image addresses. `site/data/textbook-pages.v1.json` maps each lesson to pages of the current edition's PDF, and `site/assets/textbook-pages.js` builds the only plate address, `https://sun.bdfz.net/files/page/<edition>/<sha12>/<pdf page>.webp?w=240|960|1440` (immutable; it names the edition and the PDF hash).

- Regenerate: `node scripts/resolve_textbook_pages.mjs --catalog <local copy of the SUN catalog release>`; `--check` compares only. Offline and deterministic. A legacy page resolves only through its own page-map row or a `legacy_also` entry; no offset and no neighbouring page. The file records the catalog release it was resolved from; when sun.bdfz.net serves another release, regenerate, rerun the tests and release again.
- Printed page labels come only from rows the catalog marks verified; otherwise the label is the PDF page.
- A lesson whose pages have no counterpart opens the dialog with a note and no image. A content-revised page carries a visible note.
- Lesson-level overrides: the legacy page ranges were heuristic, so some lessons showed a neighbour's pages. `scripts/audit_textbook_lesson_pages.py --pdf-dir <dir> --catalog <release copy>` (PyMuPDF; PDFs named by SHA-256) audits every displayed lesson against the PDF's own text layer. Proof standard: the lesson is one entry of the PDF's contents pages; the printed page the contents give is a verified printed label of one PDF page and the title is a line of that page; a yw lesson is the whole numbered lesson, so following entries that belong to no other yw lesson and start inside the exact-row pages are its later texts; the first entry after them is the boundary, proven the same way, and the range ends before it (or on its page when it does not open the page). Section headings (古诗词诵读) are never re-ranged. `--out` writes the audit, `--write-overrides <date>` rewrites `scripts/textbook_page_overrides.v1.json`, `--verify-overrides` re-proves it. The resolver applies an override after exact rows: pages the exact rows already gave keep their row; added pages carry `override: true`; `exactRowPages` records what exact rows alone would show.
- An override may never remove a page the exact rows show unless it names, per page, the other yw lesson that owns it (`removedPages[].ownerLesson`); the resolver refuses it otherwise, and also when the named owner shows pages but not that one. A lesson whose proposed range would drop un-owned pages keeps its exact rows (audit action `kept-exact-rows`).
- Lessons absent from the current edition: `scripts/textbook_absent_lessons.v1.json` (written by `--write-absent <date>`, re-proven by `--verify-absent`; evidence: no contents entry and the title is a line of no page). Such a lesson has `status: "absent"`, shows no page and makes no request; the note is 「本課不在現行版教材中」. If an exact row at its position is content-revised it is only pointed to (`samePosition`, link to the PDF viewer), never shown as the lesson's page. "absent" is distinct from an unmapped legacy page.
- Loading: thumbnails at 240 px, two at a time, no retry; the main plate retries after about 3, 6 and 12 s, parks while the tab is hidden and stops when another page is shown or the dialog closes. "圖頁暫時無法載入" (load failure) is distinct from "沒有對應頁" (no counterpart).
- The page data must not contain URL-shaped strings: the release-site builder normalises them.
- Phase 1 is leaf-only. Lesson files, `manifest.json`, the learning and formative manifests, the interaction registry, the Worker, migrations and `app-content/` are byte-identical to accepted source `7bfe60c` (`node --test scripts/test_textbook_pages_phase1_identity.mjs`), so `resourceVersion`, `sourceReleaseId`, the A+ counts, User Center pins, the daily plan and the App content are unchanged. The legacy addresses still present inside lesson files and the App content release are inert provenance; removing them changes 487 resource versions and belongs to the coordinated phase 2 with User Center. YW disposition: `compatible-no-client-release`; no native pointer or content mutation.
- The "textbook page opened" trace (`resource_opened`, non-scoring) is unchanged for every lesson: it is recorded on every open with the value the lesson file alone gives (`legacyTraceLabel`: `p<textbook.pages[index]>`, else the position), independent of the page data; a test compares it with the accepted source's value for all 185 displayed lessons. The sidebar shows the verified printed page; if the page data cannot load it keeps the previous `p<n>`.
- Checks (run directly; `package.json` is a registry-pinned file and is unchanged in this phase, so they are not yet part of `release:check`): `node --test scripts/test_textbook_pages.mjs` (with `YW_RELEASE_CHECK=1 YW_SUN_CATALOG=<release copy>` in a release, so a missing catalog copy fails instead of skipping), `node --test scripts/test_textbook_pages_phase1_identity.mjs`, `node --test scripts/test_static_asset_cache_authority.mjs`; browser `node scripts/qa_textbook_pages.mjs` (local staged artifact) or with `BASE_URL=<preview or production>`.

## 2026-10-08 — Shared dictionary candidate

Selected-word lookup uses the shared student-dictionary component pinned to c41ff5236bdbd65171a719a90c4a23593b06fc8d at dict.bdfz.net. The component preserves the host URL/theme and disconnects on close. Definitions, source scans and rare fonts use the dictionary VPS with credentials omitted; no additional Worker query chain. Original source wording, explicit variants and source caveats remain visible. Host learning/poll/content/identity contracts remain unchanged. YW disposition: compatible-no-client-release; no native pointer or content mutation. Production acceptance and public Status remain pending the registered release transaction. Suen explicitly reviews after publication.

Local browser acceptance used a synthetic anonymous identity response for YW and the real local CY dataset; selected text opens the panel, CY search returns12 results, close unmounts, URL unchanged, no horizontal overflow (YW558px/YQ447px). The YW global mouse/touch selection handler excludes dock-origin events, preventing recursive lookup resets. These are candidate checks, not production acceptance. Evidence: /Users/ylsuen/CF/sites/tools/unified-dictionary-candidate/evidence/local-backend/hosts-local.json.

## 2026-10-07 — Indexed backlog query candidate

Source-only candidate: the existing backlog aggregate uses two state-index ranges
instead of scanning completed jobs. Output fields, NULL behavior, age thresholds,
alerts, scheduler, retry budgets and all data stay unchanged. No migration or
new index is required. In-memory SQLite tests cover state/age boundaries and
require the existing index to be used. This candidate is not deployed; the
paired Pages/scheduler release and acceptance gates remain required.

## 2026-10-04 — Evaluation backlog recovery and prevention released

Runtime source `a9ccd3251395a85cca212728468223d60f59154c` (PR82). Pages
`b611beec-2922-4ea4-90c1-d37a64a30da2` at 12:52 UTC; scheduler version
`a58850fe-975a-4df5-b898-919c1f6c4a5b` at 100%, deployment
`946d8145-6c4c-4512-9e5b-fe644b6c2313`, effective 12:52:58 UTC (20:52:58 Beijing).

The current-policy jobs with definite APIS 503 DEADLINE_EXCEEDED or
UPSTREAM_UNAVAILABLE use 30/60/120-second early retry delays plus existing
0–10-second jitter. Actual starts also depend on minute ticks, same-resource
ordering and the unchanged per-student/global budgets. Retry-After is a hard
floor. Four/eight-call lifetime ceilings, 24-hour horizon, 429/capacity/uncertain
transport handling and 1/3/6/12-hour extended backoff remain unchanged. Existing
queued deadlines are not rewritten; expired grants remain expired.

The existing minute scheduler now reads up to 20 central delivery receipts even
on idle ticks, through the existing Pages YuwenEvidenceIdentity contract. The
only added binding is USER_CENTER_EVIDENCE. Per-row CAS and 15-minute leases
preserve ownership; the reader does not resend the outbox or create central
evidence. Shared hubs, model policy, schema, rubric, content and App remain unchanged.

Acceptance: 135 focused checks, 38 exact workerd/D1 cases, dual-Node CI, isolated
preview and 16 production asset checks pass. Existing dedicated acceptance
record returns the identical assessment by mutation/pending ID and on reload;
mismatch 404/anonymous 401, unchanged history and session revocation pass. Original
12 incident jobs have 12/12 source and central accepted; original/snapshot/result
hashes and provider-call counts are unchanged. They completed naturally before
this repair; do not attribute their model recovery to the later deployment.
New-version natural ticks independently read central receipts. The post-cutover
window (629 seconds) has 0 Worker errors and 0 host 5xx,
with backlog 0 and recovered:ok. No production answer or diagnostic provider call.
Retry timing is verified locally; future provider availability and one-hour/
24-hour behavior are not promised or claimed measured. Existing Pulse remains
the monitor; no new schedule was created.

Rollback through a fresh governed transaction: Pages
`c6fbe908-2575-4dfa-bfbf-43743e3802f6` (source b26c358); scheduler
`dc6ab044-c426-4107-bd8f-60df41987129` (source ce9326c). Preserve all forward
D1/central records and call ledgers. Compatible-no-client-release; all 276 App
objects and latest-stable pointer unchanged.

[Public update](https://status.bdfz.net/?update=yw-evaluation-recovery-20261004&revision=1).
Single release, acceptance and rollback authority:
/Users/ylsuen/CF/reports/operations/yw-backlog-20261004/REPAIR.md.
This closeout changes documentation only; runtime remains a9ccd325.

## 2026-10-04 — Same-lesson identity/render race released and accepted

Runtime source `b26c3585e0c93d64b5079600650346d34a8b3ea5` (PR80); Pages `c6fbe908-2575-4dfa-bfbf-43743e3802f6`.
Identity re-verification and an answer/result render could interleave without any
lesson switch: old code left five inert child rounds and a stale login notice
after the outer host recovered. Same-account rendering now waits until identity
settles, then applies updates and restores the same connected editor/selection
without scrolling. Account changes/logout still discard old authority and drafts.

103 focused tests, desktop1280/mobile390 actual submit/edit race, existing owner,
logout, reconnect, delayed-result and route contracts pass. Both Node CI jobs
passed. Formal1232-file artifact changes only app/index/release marker; Worker,
scoring, content, shared contracts and all276App objects/pointer remain unchanged.
Preview6eab31cc, both production domains, anonymous401 and exact config passed.
Existing authenticated operator readback confirms unlocked controls, stable mobile
focus/position and desktop normal reload. Actual submit/continued-typing race is
verified with local synthetic responses; no production answers or provider calls.
Physical mobile keyboard and affected student's exact browser remain untested.

Immediate rollback: Pages `b3db4a02-d625-470b-a24f-3b0b8d41d2e4`, source
`da038fa268c400e79e4a20f29e98b572acfe4ae6`, through a fresh governed transaction,
preserving forward learner data. Compatible-no-client-release. Public update and
closeout authority: `/Users/ylsuen/CF/reports/operations/yw-auth-edit-20261004/REPORT.md`.
Existing self-study lesson count unchanged; six-site source review is untouched.

## 2026-10-03 viewport stability released and accepted

Runtime source `da038fa268c400e79e4a20f29e98b572acfe4ae6` (PR77), Pages `b3db4a02-d625-470b-a24f-3b0b8d41d2e4`, effective 2026-10-03 08:52:25 UTC. Preview `c822746a-6000-45b9-bfb7-6edcb1dca93d` and production accepted; both domains serve the exact HTML-referenced versioned assets. Formal artifact aggregate `9fe0a1c8d90b64a537c653f147f4ac390b4abd606723836f8e7a9c0b037e4f2d` (1232 files).
Answer-stage refresh now preserves keyed live controls and visible anchors within
the same lesson, owner, identity mode and first-read session. Unsent study-guide
forms, Chinese composition, focus and selection survive background results;
changing authority still discards old DOM. One abortable listener set prevents
duplicate handlers. Correct vocabulary advancement no longer centers the entire
round, and background dialogue results no longer move keyboard focus. Dictionary
focus uses preventScroll. Global implicit smooth scrolling is disabled; explicit
lesson/checkpoint navigation keeps its requested animation.

Desktop1280/mobile390 baseline lost focus/selection and moved quiz content42/95px;
initial corrected readback preserves node/focus/selection and measures0px quiz
movement. Broader regression includes longer earlier feedback, unsent forms,
correct/wrong answers and existing owner/reload contracts. Local synthetic
composition does not establish physical-phone keyboard behavior. No new model
calls or production answers. Worker, scheduler, learning content, scoring,
identity contracts and native App content are unchanged; App disposition is
compatible-no-client-release. Existing self-study lesson count is unchanged.

Acceptance: 82 focused checks, dual-Node CI and desktop/mobile browser regression pass. Authenticated production 1280/390px rendering, identity gate, no overflow, focused input position and reload verified without new learner answers or model calls. Precontent's two macOS synthetic touch checks retain the documented baseline limitation. Bare immutable `assets/app.js` may retain an old cache entry; verify the versioned URL referenced by HTML. Only the exactly identified Cloudflare hidden content link is normalized in raw HTML parity checks; no cache/security settings changed.

[Release evidence](/Users/ylsuen/CF/reports/operations/yw-scroll-20261003/REPORT.md). [Public update](https://status.bdfz.net/?update=yw-viewport-stability-20261003&revision=1). Immediate rollback: Pages `8e5b0262-68a0-4d42-8679-c44f5da0d577`, source `ce9326c1a02a01ba14415ca713ee6a464cfdf543`, using a fresh governed transaction and preserving forward data. Scheduler remains `dc6ab044-c426-4107-bd8f-60df41987129` at100%; its accepted AI behavior is retained.

## 2026-10-03 AI progress and recovery released and accepted

Runtime source `ce9326c1a02a01ba14415ca713ee6a464cfdf543` (PR76). Pages `8e5b0262-68a0-4d42-8679-c44f5da0d577` at08:24UTC; scheduler `dc6ab044-c426-4107-bd8f-60df41987129` at100%, deployment `f8ec16ce-5766-470f-b005-0f923a46d2ca` at08:37:52UTC. Exact bytes, bindings and configuration read back; existing expired grants unchanged.

The authenticated pending endpoint accepts either
stable mutation ID or source pending ID; both must match when supplied together.
It projects saved/evaluating/retry/predecessor/reconciliation/attention/completed
states without claims, evaluator calls, resumes or outbox delivery. The frontend
keeps immediate POST evaluation and observes through a separate bounded GET lane.
A delayed POST cannot replace an already applied result or a newer draft.
Durable recovery uses GET; legacy non-durable resumes stay separate.

Polling: four reads at3/8/15/25s while POST is active, then at most20reads per job
per10minutes, one read per page; hidden/offline/unresolved identity suspends.
Retry eligibility is independent of poll frequency. Legacy retryAfterSeconds60
remains. Scheduler: up to10 valid saved replies in a separate5s dispatch budget,
then up to4 new evaluations with at most2 concurrent, no new starts after15s.
In-flight machine deadline35s, work lease90s and scheduler lock240s remain.
Definite429/503 or unknown transport stops further dispatch. Same-resource
ordering, call ledgers,4/8-call/24h policies and consumed owner grants remain.
Valid immutable replies bypass only the model retry clock, never commit fences.
No schema, model, rubric, App content, identity or evidence contract change.

Acceptance: authenticated existing synthetic result has identical full assessment by mutation ID and pending ID, identical reread, mismatch404 and anonymous401. Source calls/events/interactions did not increase; the central receipt and evidence remain accepted. The authorized operator browser restored existing Daxue and Lunyu records on normal reload; Lunyu12vocabulary/19study-guide items and ready controls returned. Natural scheduler readback after cutover:263completed,backlog0,recovered:ok,zero new calls or failure events in the bounded window. No new production answer or diagnostic provider request.

Local exact-bundle workerd32/32,focused176,frontend/cache58 and dual-Node CI passed. Full precontent retains2 synthetic-touch failures reproduced unchanged on the accepted baseline; do not call the entire suite green. Delayed-result races and two-owner isolation passed local tests; neither was manufactured in production. One live Daxue→Lunyu switch left an identity-wait gate that cleared on direct reload; cause unproven and recorded for the separately owned UI follow-up.

No natural50-job comparison exists; first-pass speed/success-rate improvement and20%P95 target remain unverified. APIS short-profile/low-thinking quality experiment is not enabled. Current single-item prompts already contain exact question/reference/rubric, so no speculative prompt trimming was released. No monitor, model migration or historical replay.

Rollback: Pages `e73ab78b-bd61-472b-839a-a92de74093c0`; scheduler `a497bfd7-e27d-4392-b052-bad80c81decf`, both source `b3e1a93c6a91d0a069d979fa74027c39ccbf3c56`. Use a new exact guarded transaction and preserve forward D1/UC data, lifetime-call history and the waitUntil fix. No schema or App pointer change.

Evidence: /Users/ylsuen/CF/reports/operations/yw-ai-latency-20261003/IMPLEMENTATION.md.
Public update: https://status.bdfz.net/?update=yw-ai-progress-recovery-20261003&revision=1#updates . Runtime source stays ce9326c; this is documentation only. The separate scroll task starts from this accepted runtime and must refresh source/ownership before publication.

## 2026-10-03 immediate evaluation persistence released and accepted

Runtime source `b3e1a93c6a91d0a069d979fa74027c39ccbf3c56` (PR74). Pages `e73ab78b-bd61-472b-839a-a92de74093c0`; scheduler version `a497bfd7-e27d-4392-b052-bad80c81decf`, deployment `241cf692-8667-4208-8db9-be537b652acf`.

Immediate evaluation remains the first path. The full interaction/study-guide/resume and signed machine execution now retain `waitUntil` lifetime through saving the reply and result on caller disconnect; the independent scheduler handles unfinished saved jobs. The original real submission completed at03:08:57Z after one reviewed replacement: original/snapshot/history hashes unchanged,2 lifetime calls,one valid reply/result/interaction,central accepted at03:09:05Z and source receipt mirrored. Backlog0 and natural `recovered:ok`; no alert suppression, submission reset or production test answer.

152 focused tests,26 exact-bundle workerd cases,dual Node CI,1232-file formal artifact,unchanged App contents,preview and both production domains passed. Current operator browser reloaded the original lesson and restored an existing acceptance record. The affected student was not impersonated; exact source/central readback is the result acceptance. The precise foreground termination cause remains unproven. Queue-first PR73 was preview-only and superseded before production by the owner's immediate-first instruction.

Rollback Pages `5ef8426e-2f9b-4a5d-a867-2d0ee24b1478` / source3109ae27; scheduler `bca419d0-b562-472e-88b7-aa0783c0873f` / sourcee79fdd5c. Preserve all forward data and lifetime calls. The single recovery scope expires2026-10-03T05:30Z and cannot trigger a third call. Canonical evidence: `/Users/ylsuen/CF/reports/operations/yw-evaluation-durable-20261003/REPORT.md`. Public record: https://status.bdfz.net/?update=yw-evaluation-persistence-20261003&revision=1#updates . Existing lessons/content remain unchanged.

## 2026-10-03 immediate evaluation persistence and original-result recovery candidate

A real saved study-guide submission reached APIS successfully but the foreground Pages invocation did not persist its response. The exact connection termination cause is unproven. Per the owner's clarification, submissions still start evaluation immediately and return the completed result when successful. The entire interaction, study-guide and pending-resume request retains a waitUntil lifetime through reply persistence and result commit if the browser leaves. The signed scheduler endpoint receives the same protection. The independent scheduler remains a fallback only for saved unfinished jobs.

One reviewed original uncertain job is scoped by SHA256 and expiry2026-10-03T05:30Z. It may receive one replacement evaluation in the same job after request and expired-execution evidence are verified, with no saved reply. Its immutable reconciliation event permanently caps total calls at2. Original answers, snapshots, calls and events remain; other uncertain jobs gain no automatic retry. A failed bounded replacement requires diagnosis and a new reviewed action, never erased history or false success. No schema, scoring, learning content or App change.

Candidate until paired Pages/scheduler release and original source/central acceptance. Rollback Pages5ef8426e-2f9b-4a5d-a867-2d0ee24b1478/source3109ae27; schedulerbca419d0-b562-472e-88b7-aa0783c0873f/sourcee79fdd5c. Preserve forward data. Evidence: /Users/ylsuen/CF/reports/operations/yw-evaluation-durable-20261003/. Queue-first PR73 was previewed only and superseded before production following the owner's clarification.

## 2026-09-29 mobile question readability released

Pages `5ef8426e-2f9b-4a5d-a867-2d0ee24b1478`, runtime source `3109ae27f5269a0beb312ab36294ccbd13b1570d` (PR72).
Preserves source newlines in 11 study-guide prompts, wraps narrow action/source
rows, and sets mobile lookup/submit/retry controls to at least44px. Textbook
「壹是」and all question/assessment/App data remain unchanged.
Full precontent and source checks,964cards at5widths,11multiline prompts at4widths,
both CI jobs, preview/production browser, exact versioned assets,278App files,
health200 and anonymous401 passed. General Web polish29/31; two unchanged
external zw iframe checks are blocked by its CSP and recorded explicitly.
Rollback Pages6a3d5d0c/e79fdd5, preserving all forward data and native content.
Single acceptance authority: `/Users/ylsuen/CF/reports/operations/yw-text-mobile-20260929/REPORT.md`.

## 2026-09-29 outage recovery released and accepted

Runtime sourcee79fdd5 (PR70); Pages6a3d5d0c, schedulerbca419d0/deployment3499bc7a. Original approved job completed on its fifth call at05:15:35Z, all original/failure hashes retained, exactly one source result and central accepted evidence, backlog0 and naturalrecovered. Source outboxaccepted receipt confirmed. No sixth request, data reset, App change or shared-service change.

New submissions use transient-only8calls/24h recovery with1/5/15min then1/3/6/12h delays; old jobs retain original budgets. Permanent/invalid/unknown outcomes do not gain extra calls. Exact source/central acceptance,168focused/18source+18immutableworkerd tests,dualNodeCI,1232-file formal artifact,App-preservation and authenticated normal reload verified. Long-outage behavior is failure-injection tested, not a claim of future provider uptime or24h live observation. Original student browser impersonation was not performed.

Immediate rollback: Pagesa6cd7cd7/schedulerd593a75e, source87cdc041; preserve all forward data and do not reset call counters. Canonical release/evidence/cleanup report: /Users/ylsuen/CF/reports/operations/yw-durable-recovery-20260929/REPORT.md. This accepted section supersedes the candidate section below. Reliability of existing self-study lessons advanced; lesson count unchanged.

## 2026-09-29 bounded transient outage recovery candidate

Owner approval: "批准，此後不要有類似錯誤不是這一次糾錯". New submissions from 2026-09-29T04:20Z retain the first four attempts, then may continue only with a complete ledger of definite APIS429 or503 DEADLINE_EXCEEDED/UPSTREAM_UNAVAILABLE failures and no replies. Total maximum8 requests within24hours; delays after failures1–7 are1min,5min,15min,1h,3h,6h,12h plus bounded jitter/Retry-After. Per-student/window quotas remain. Permanent errors, invalid replies, missing failure evidence and unknown transport never earn extra calls; valid saved replies still commit locally. Alerting remains truthful.

Older jobs retain their budget. Exactly one approved original hash56de471fe5b283f48fade8d98cfbe5bf19a7a7be4b36b54d38601019b32e0e23 may take its fifth request before2026-09-29T05:30Z; failure or unknown outcome stops, no sixth. No ledger reset, migration, new submission, model-pool change or shared-hub change. User-facing saved-answer/result contracts and App content stay compatible.

Candidate is not production acceptance. Paired Pages/scheduler release and original source/central/readback remain required. Exact evidence and rollback: /Users/ylsuen/CF/reports/operations/yw-durable-recovery-20260929/. Prior accepted Pages a6cd7cd7 and scheduler d593a75e, source87cdc041; preserve all forward data. This advances the production reliability of existing self-study lessons, not lesson count.

## 2026-09-28 frozen backlog recovery candidate

APIS v6.20.0 is active and a public short-answer grading request returned valid output without student writes. This candidate extends the existing expiring one-shot setting to a frozen list of at most 26 SHA256 job identifiers. Each job can receive only its fifth lifetime gateway call; four recorded definite 503 failures and no saved reply remain prerequisites. No attempt/history reset. Only one grant per scheduler tick; any scoped fifth lease not completed, or an already queued grant, freezes further grants. Existing normal successor ordering and four-call budgets remain intact. The frozen scope expires at 2026-09-29T03:00Z. No database or identity schema changes.

Not yet deployed or claimed recovered. Local real D1/workerd tests cover two-job serial success and fail-stop. Release requires exact accepted Pages/scheduler pairing, preserved App artifact, and individual source/central result readback. Evidence and finite budget: `/Users/ylsuen/CF/reports/operations/apis-free-pool-release-20260928/yw-frozen-recovery-plan.json`. Code rollback preserves all forward records; never reset or erase the lifetime ledger.

## 2026-09-28 — Single-job reconciliation released and accepted

Source d21abfa (PR68 merged main). Pages649dbdb4-fe0b-4e02-9eab-d5c4bdd82e25; scheduler versiond834c2b0-eff5-4a4a-9391-85b3206cca39 / deployment5b1ebcfa-86f3-4713-bd75-a266fd27ea3c. Existing blocked job completed08:17:50Z with exactly5 lifetime APIS calls, one valid289-character reply/result/interaction; original and all prior calls/events unchanged. Backlog0 and recovered:ok at08:17:51Z. UC accepted at08:17:59Z; all6 previously affected jobs have central evidence. Source receipt mirror may lag. Grant is inert after completed lease5 and expires2026-09-29T07:00Z; no sixth call. Rollback Pages6037b165 / scheduler37b94ddc, preserving forward data. App pointer/276objects unchanged; existing exact-main Web-only gate passed. Evidence: /Users/ylsuen/CF/reports/operations/yw-apis-recovery-20260928/REPORT.md.

## 2026-09-28 — Single existing evaluation reconciliation (candidate)

Owner authorized at most one additional APIS call for existing blocked job hash prefix930090dd2287f220 after APIS recovery. Default lifetime four-call policy remains. An expiring SHA256 scope applies only to that job, with four recorded definite APIS503 failures, no saved reply and original lease4. Reconciliation appends an immutable retry event; lease5 can reserve call5. A failed or ambiguous fifth call cannot be re-armed. Original submission, four prior failures, ledger, per-window budgets and all newer learning history remain intact. Wrong/missing/expired/overlong scopes fail closed. Bindings expire2026-09-29T07:00Z; no automatic sixth call.

Release order: APIS text-feedback recovery, Pages call reservation, scheduler single-job reconciliation. Evidence: /Users/ylsuen/CF/reports/operations/yw-apis-recovery-20260928/. Candidate only until live result and authenticated readback. Rollback: Pages6037b165; scheduler37b94ddc; preserve forward D1 data. No schema, scoring, content, App contract or user-resubmission change.

## 2026-09-26 — invalid replies retried within budget; blocked-invalid reconciliation

Incident: P0 `YW_EVALUATION_NEEDS_RECONCILIATION` (pending_backlog, from 18:10 Beijing). One background job (lesson-1488, authorQuestion) blocked as `invalid_ai_assessment`: APIS v6.16.0 answered the grading request with gemini-3.8-flash, and APIS returned only the first of several text parts, so the saved reply was "{". APIS v6.16.1 (be251c01) now joins every non-thought part. On the YW side the job could never recover: blocked jobs are never scanned, and a later lease would have reused the saved invalid reply ("repair projection without another model call").

Change (released and accepted 2026-09-26):
- A saved reply is reused only if it passes the same scoring contract as foreground scoring (`usableEvaluationReply`: shared `extractJsonObject` + `normalizeOpenStudyGuideAssessment`). Invalid replies stay in `learning_evaluation_replies` and their `assistant.reply` events; nothing is deleted or rewritten.
- `invalid_ai_assessment` now queues the job for a fresh model call (1/5/15-minute backoff) while fewer than four lifetime calls exist, recording `ai.failure` (reason `invalid_ai_assessment`, parent = the invalid reply's event) and `ai.retry` (`executionKind: apis_call`); `last_error_class` is `invalid_reply`. With four calls spent it blocks as before.
- Reconciliation for jobs blocked by the old rule: the only path to `blocked` + `last_error_class='reply_saved'` was an invalid assessment. Each scheduler tick requeues up to two such jobs whose latest reply is invalid and whose call budget remains, recording `ai.retry` with `retryKind: reconciliation` (key `reconcile-<epoch>`, parent = the `evaluation.blocked` event, or the reply event). Jobs with a spent budget stay blocked.
- Release order: Pages first (reuse and retry rules), then `yw-evaluation-jobs` (reconciliation pass). No schema, binding or configuration change.

Release (owner approval "批准 YW 對帳發布"): Pages `6037b165-e4c5-43d2-a66b-5a03cce55816` (12:01:15Z) through the registered Pages adapter, artifact 1232 files that differ from the accepted `edbb05d2` artifact only in the three program files and the release marker; rollback `edbb05d2` / 367e8f6. Scheduler `yw-evaluation-jobs` version `37b94ddc-60e3-4828-9270-8b91016e511d` (deployment `dd2ec637`, 12:07:48Z) with the same activation vars and inherited machine secret; rollback `4db3adc4` / 6049d87. Natural acceptance: on its first tick the scheduler reconciled the blocked lesson-1488 job (12:08:07Z): one fresh call answered by gemini-3.6-flash (386 characters), `evaluation.result` and completion sync recorded, the 2-character invalid reply preserved; open jobs 0 and the Pulse alert state `recovered:ok`. Evidence: `/Users/ylsuen/CF/reports/operations/yw-reconcile-20260926/`.

Verification: 4 workerd durable tests (1 prior, 3 new: invalid reply retried and completed, budget exhaustion blocks without a fifth call, legacy blocked job reconciled once), evidence contract 120/120 with three tests updated from "blocked" to the retry policy, study-guide assessment 17, frontend/pending recovery 46, recorder 10, identity 8, formative 4, preview workerd 2, preview bindings 5.

## 2026-09-26 — detailed recorder published and accepted

Current Web release is Pages `edbb05d2-8139-4c41-be98-d9c230d5b42e`, exact
runtime source `367e8f61026532a1f90e196f93b5f4a7bf8d0d6a` (PR64), accepted
through the separately reviewed publisher `5d315c8561790dc04ea467ff96b9640478b8c283`
(PR70). This documentation update does not change the deployed source.

The dedicated synthetic account's three authorized submissions produced 32
immutable operations. The normal production browser delivered them to the
existing User Center recorder. Full content, original times, parent links,
SHA-256 and record_only status matched; reload retained IDs/receipts, the
source cursor was 32 and the local pending queue was empty. The initial 24
captured events plus eight later synchronization observations (six requests,
two receipts) reconcile completely. Recorder acceptance created no answers,
model calls or notifications. Anonymous source and central reads returned 401.
Different-owner isolation is covered by actual local two-owner Worker fixtures;
only one dedicated account was used in production. Existing lost-ack/IndexedDB
and large-event fixtures remain separate local evidence.

The prerequisite PR65 binding repair was accepted first with real202 followed
by signed scheduler completion, full replies and normal lesson UI/reload.
Immediate rollback is that accepted Pages `51837754-3070-4868-87d2-155ada4687fb`
at source `41c8ceee28616308888a21af782475b57140ba1d`. Preserve all forward D1,
central and browser outbox data. Worker `yw-evaluation-jobs`, its enabled flags,
App pointer and all276content objects remain unchanged. Consumed transactions
cannot be replayed; any later rollback needs fresh exact authority.

Canonical operational evidence:
`/Users/ylsuen/CF/reports/operations/learning-records-validity-20260925/YW_RECORDER_RELEASE.md`.
This proves the synthetic production path, not general natural-traffic recovery
or a future report run. Earlier candidate/pending notes below are history.

## 2026-09-26 — corrected durable baseline accepted; recorder ready for its own release

PR65 is accepted at Pages `51837754-3070-4868-87d2-155ada4687fb`, source
`41c8ceee28616308888a21af782475b57140ba1d`. The dedicated synthetic account
verified a normal202 followed by signed scheduled completion, full original,
reply and immutable events, then normal lesson UI submission and exact reload.
Existing completed browser status and anonymous401 isolation also passed.
The user explicitly authorized the account, finite model calls and same-thread
publication. Evidence: workspace `reports/operations/learning-records-validity-20260925/yw-binding-production-acceptance.json`.

This PR64 candidate now includes that production binding correction. Recorder
JS remains the reviewed2a5c1e3 implementation. Its own exact source/artifact/App
receipt, preview, controlled production transaction and real authenticated
full-content/time/reload/account-isolation acceptance remain required. It must
not inherit the prior release's consumed receipt. Preserve enabled scheduler,
all forward D1/UC/private artifact/browser outbox data and unchanged App pointer.
Earlier prepared/unshipped/f8808e83 acceptance claims below are retained history.

## 2026-09-25 — detailed-learning recorder candidate

See [LEARNING_RECORDER_BRIDGE.md](LEARNING_RECORDER_BRIDGE.md). The Web candidate
reads complete immutable source facts only for the authenticated owner, verifies
canonical hashes, and durably hands them to the accepted UC `record_only`
recorder. Its private full-content observations are separate from the unchanged
minimized scoring projection. No S2S logger, source re-evaluation, history
backfill, migration, shared contract, App pointer or background Worker change.
Current production background and alerts are true; earlier disabled/unshipped
sections below predate the completed source6049/Pagesf8808e83 rollout and window
handoff. Natural completion acceptance still belongs to the original repair
task; this new candidate is not production acceptance.
## 2026-09-26 — production runtime variable packaging correction

Pages uses wrangler.toml to construct its uploaded Worker bindings. Declaring
YW_DURABLE_EVALUATION_ENABLED only in project API settings is insufficient: the
f8808e83 dedicated-account acceptance returned a legacy result with no durable
job despite metadata reporting true. Keep `[env.production.vars]` with the string
`YW_DURABLE_EVALUATION_ENABLED = "true"` in reviewed source. Preview must remain
isolated and must not inherit that production variable or production services.
`test:preview-bindings` now inspects actual Wrangler multipart bundle metadata
for both environments, rather than relying solely on configuration text.

This correction is prepared, not deployed or accepted. Use a fresh registered
transaction to replace the failed prerequisite, then verify an actual202,
signed background completion, complete original/reply/event chain and frontend
readback on the authorized dedicated account. Preserve the independent remote
machine secret, Worker flags and all forward D1; do not replay the failed batch
or mark f8808e83 accepted. The separate recorder release follows full acceptance.

## 2026-09-25 20:33 UTC — additive migration compatibility correction

PR62 signed pending runtime is merged at 1c5a32d but Pages remains accepted PR59 ffa3689 / ff11ac3d. A disabled scheduler was created and exact bytes read back. The private D1 backup restored correctly; remote0009 was atomically rejected with incomplete input, and readback confirms only0001–0008, no new schema objects and no Pages machine settings. Correct only the two trigger predicates from unparenthesized CASE/END to equivalent trigger WHEN conditions (Cloudflare workers-sdk#4727). Retain every lease and immutable-event abort. Local source/recovery/workerd tests pass with fixture models. The consumed transaction cannot replay; a new exact reconciliation/backup/config transaction and source-matched Pages gate are required. No accepted pending/background claim. Evidence: /Users/ylsuen/CF/reports/operations/yw-http503-20260925/review-20260925/migration-failure-readback.json.

## Signed background execution candidate — 2026-09-25

PR62 uses `/api/internal/evaluation-jobs/execute` with a separate 32-byte HMAC secret (`YW_EVALUATION_MACHINE_SECRET`) in Pages and `yw-evaluation-jobs` only. Existing APIS credentials remain unchanged. The scheduler retains D1/Pulse bindings, no APIS/Queue bindings, and no public route. Machine bodies contain only opaque job id/lease epoch. Enforce 60-second freshness, nonce uniqueness, snapshot ownership and D1 epoch-start CAS; unauthorized calls return 404. Unknown delivery cannot automatically start another provider call; saved replies recover from the journal. Workers requires redirect mode `manual`, followed by explicit non-200 rejection.

Release is pending: Worker disabled, backed-up additive 0009 without historical enrollment, Pages exact configuration and guarded release/authenticated readback, separate Pulse release/natural readback, then background activation/natural completion. Preserve all forward data on rollback. Recorder schema remains bdfz-learning-operation-v1; the later authenticated bridge supplies scope. See PROJECT_STATE and workspace reports/operations/yw-http503-20260925/review-20260925/PENDING_RELEASE_GAPS.md for the current transaction.

## 2026-09-25 recorder source preservation (unpublished)

The unshipped0009 additionally creates learning_evaluation_events. Each private source fact has a permanent `yw:` ID derived from source/kind/stable ledger key (canonical tuple SHA-256 when required by the12–180 character rule), immutable original event time, parent ID, canonical full JSON, SHA-256 and UTF-8 bytes. Conflict/update/delete triggers prevent silent overwrites. Content is stored inline, so a future bridge need not trust mutable snapshot pointers. The bridge owns authentic UC scope and exact central acknowledgement; this leaf never computes scope, impersonates a browser or submits to a second logger. The event schema is the recorder successor's bdfz-learning-operation-v1 with scope intentionally absent until authenticated bridging.

Submission event and original input save together; each actual send intent precedes model I/O and includes stable call-ledger identity, epoch and request ID. Preserve all typed failures, planned retry decisions and local-only recovery decisions separately from job state. Full AI answer and exact successful APIS response JSON save before the secondary assistant.reply event; an event write failure retains the reply and later reconstructs its original time without another model call. Invalid replies are preserved, never converted to zero grades and never reused; since 2026-09-26 the job asks the model again within its lifetime call budget and blocks only when that budget is spent. Normalized source result/model suggestion remain separate; result, grade, pending completion and score outbox are one fenced transaction. Queue acknowledgement is pending, not central accepted. Central receipt reads and typed failures have their own immutable observations.

Production stays PR59ffa3689/ff11ac3d. Source facts are private student data and must be included in the additive backup/restore contract. Code rollback preserves every original, reply, event and score/outbox row. Neither0009 nor this event code has been published. Existing background credential architecture and independent stale-Cron monitoring blockers remain.

## 2026-09-25 pending candidate (inactive; not release authority)

Publication blocker: the separate Worker currently cannot be provisioned with the existing unreadable Pages-only APIS caller secret. Do not rotate APIS credentials or substitute the legacy global credential under this candidate. A signed machine-only Pages execution bridge is a proposed design change awaiting selection, not implemented.

The accepted baseline remains PR59 ffa3689 / Pages ff11ac3d. Candidate migration0009 is additive: original submission records, evaluator jobs, append-only AI replies, fenced score commits, scheduler lease and alert delivery checkpoint. Original content stays in YW D1; central v2 evidence remains unchanged. Missing provider model revision is explicitly unavailable. Delayed reply receipt/evaluation timestamps remain distinct from original submission time.

`YW_DURABLE_EVALUATION_ENABLED=true` is required on Pages; the dedicated `yw-evaluation-jobs` Worker uses `YW_BACKGROUND_EVALUATION_ENABLED=true` and `YW_EVALUATION_ALERTS_ENABLED=true` only after its exact-source registration, D1 backup/migration, APIS credential provisioning and paired release checks. Candidate defaults are false. Cron has no public execution endpoint; two jobs maximum per minute, one scheduler lease, at most four lifetime APIS calls per new submission including foreground, plus existing user/window budgets. Explicit old-pending resume keeps its accepted legacy path; no automatic historical backfill.

Temporary typed429/503 failures defer1/5/15minutes plus bounded jitter, honoring Retry-After. Unknown transport stays uncertain; invalid feedback is retried with a fresh call within the four-call budget (see the 2026-09-26 reconciliation section). Both remain in age/count signals and retain content. A saved reply retries only the local score transaction. Pulse's existing named RPC receives bounded site/code/count events; no identity or content, with existing dedupe/recovery. The worker emits detailed aggregate age logs. A fully absent Cron cannot self-report; independent scheduler-staleness monitoring is still a release gap and must not be claimed as accepted.

Release must be paired: additive schema and disabled background, exact Pages candidate, then bounded activation; verify authenticated pending/reload/complete and source/outbox/central receipt without new synthetic model calls. Rollback first disables new background claims, reconciles leased work and preserves all forward records; only then roll back Pages. Never drop0009 tables, reset call counts, erase replies or resurrect the retired readiness pin. Existing Pages-only executor does not authorize schema/config/bootstrap writes; resolve those exact registered transactions before publication.

## 2026-09-25 — PR59 released; authenticated existing-record readback accepted

Runtime source `ffa368975cba988b0427a86046a27efe986a6859` (PR59), Pages `ff11ac3d-2cd1-4aca-beb0-c2dc3e0cfd06`,
existing v2 executor `e9dab38d0408c272a38d6f3d5408c8ee2fe4b2c0`, formal artifact
`f096ba14941bc0a395d47febc19d63f7abdcc6aa08e3ea82075b39a46786e0d0` (1226 files).
The terminal PR60 b212a93a pin is disabled; GET404 and ordinary authenticated
POSTchat/low behavior are preserved.111complete string reference answers plus
reviewed gloss aliases use deterministic server checking without a model call.

All155focused tests, full precontent, five original PDF/extraction receipts,
108publisher tests, and both CI runtimes pass. Exact preview and production
config/assets/App readbacks pass. The currently signed-in browser reloaded
lesson1476 and received the existing submitted initial-reading record with
three marks, unchanged annotation gate and zero pending submissions. No new
production answer/grade was created; live acceptance covers existing-record
readback. Deterministic scoring/idempotency are proved by real Worker/SQLite
local tests, not a fabricated student attempt. APIS availability is independent.

Code-only rollback is Pagesa8d33941/sourcee4705fe (known previous pending baseline,
not retrospective APIS acceptance), preserving all forward D1/Queue/My records.
Accepted journal `d62cbcf27c7823b479863d5e1b0c86a078132e321b4a7311fc350bda6b944e6b`. App disposition remains
compatible-no-client-release. Later documentation commits are not runtime source.
Single report: `/Users/ylsuen/CF/reports/operations/yw-pr59-release-20260925/REPORT.md`.

## 2026-09-25 — PR59 serial release preparation and retired validation pin

User authorized PR59 at original head 9ffda372. Integrated current main PR60;
its b212a93a validation batch is terminal and the pin is now disabled at every
time. Authenticated GET returns 404; ordinary authenticated POST retains the
original chat/low path, admission and quota behavior. No validation batch is
replayed, extended, or replaced. APIS and Recite publication remain separately owned.

Observed live baseline is Pages a8d33941 / source e4705fe; prior accepted registry
source remains 522edfd. The baseline is not retrospectively accepted. Release
uses the existing v2 publisher, a new exact artifact and one-use journal; rollback
preserves forward D1/Queue evidence. PR59 deterministically checks 111 complete
string answers plus reviewed aliases without model calls. Catalog, resource
versions, App content, scoring thresholds and historical records remain unchanged.

Current release and signed-in readback evidence:
`/Users/ylsuen/CF/reports/operations/yw-pr59-release-20260925/REPORT.md`.

## 2026-09-25 — study-guide concise-answer candidate

The screenshot answer 大人之學 now matches a server-owned reviewed gloss key;
ten single-word ancient-meaning questions have exact question/reference-bound
simplified/traditional equivalents. Another 86 active vocabulary/syntax string keys
are checked for complete equality before AI; open and multi-part answers remain
under rubric evaluation. Unmatched phrasing still receives AI review,
with question-appropriate evidence requirements. Empty rubrics show practice
guidance; evaluator failure explicitly means no verdict, not an incorrect answer.

Local 139 tests and formal artifact build/manifest checks pass, including real Worker route
and SQLite proof of zero AI calls and idempotent evidence for the screenshot answer.
Catalog, semantic resource revisions, App content, history and scoring thresholds
are unchanged. Production release and live acceptance remain pending coordination
with the existing YW/APIS incident publisher; do not mix into its bounded canary.
Report: `/Users/ylsuen/CF/reports/operations/yw-study-guide-20260925/REPORT.md`.

## 2026-09-25 integrated APIS readiness pin — pending publication

The owner transferred APIS release ownership to task20260925-recite-repair, approved integration preserving YW ae08fd3, and authorized at most six model-bearing synthetic requests across YW and Recite. This source changes only the existing server-owned readiness pin from ac0d0697 to integrated b212a93a; the16:00Z expiry, authentication, fixed prompt, no-learning-write behavior, lesson content and App remain unchanged. Three YW readiness samples are planned; no previous candidate sample is reused. Exact report and source-bound qualification: /Users/ylsuen/CF/reports/operations/recite-repair-20260925/. Accepted existing features and the pending study-guide PR59 are preserved; PR59 is not included or implicitly published here.

## 2026-09-25 — second bounded APIS repair validation candidate

Advance only the existing fixed readiness pin to APIS ac0d0697-9611-4713-86f4-42fa6e8a13aa / sourceae08fd30b96a59c0e53771863e3a646fb41b6002; expiry remains2026-09-25T16:00Z. Preserve accepted YW522edfd/Pages8950948e and P11. The first APIS batch stopped at11/12 after an actual503; no samples are replaced. Owner explicitly authorized a separate new batch of at most12 synthetic requests, all successful, max2provider attempts and under21s, across1/5/25/100 stages; first failure stops without replacement. Authentication, no-learning-write behavior, App content and original post-expiry behavior are unchanged. Evidence: /Users/ylsuen/CF/reports/operations/yw-http503-20260925/revision2/.

## 2026-09-25 — bounded APIS repair validation prepared

User authorized at most12 synthetic requests across1/5/25/100 percent APIS stages. Existing authenticated AI-readiness route targets candidate11eabd6c-b092-4267-97cf-f4782bfdb47c as feedback until2026-09-25T16:00Z; a temporary authenticated GET page permits one explicit request per load. No student content, learning write, quota change, client-selected version, or App change. After expiry the existing POST resumes ordinary chat behavior and GET is unavailable. Preserve accepted P11 source23bd13d. Release/acceptance pending; authority and evidence: /Users/ylsuen/CF/reports/operations/yw-http503-20260925/. Web-only compatible-no-client-release.

## 2026-09-25 — P11 bounded evidence replay released and accepted

The release went through the registered one-use executor `849785a`, taking production to Pages `8673f37d-dabf-4299-b0ca-3cc0361e8025` (source `23bd13d`, formal artifact `e4a7b28e…`).

- Config, bindings, Queue, App pointer and content are unchanged.
- Rollback: Pages `cf2c9943` (source `f817be5`).
- Migration `0008` (additive `evidence_replay_ledger`) was applied after a full D1 export and Time Travel bookmarks. All existing table counts were identical before and after.

One bounded run replayed exactly the 350 reviewed quarantined rows (plan `6b17793f…`):
- 275 rows labelled 2025-2026 were relabelled 2026-2027 by owner decision;
- 75 rows labelled 2026-2027 had been blocked by UC's old `occurredAt` check.

Each row now carries one new source-owned attempt. The ledger archives the prior envelope and delivery state byte for byte.

Delivery used the existing `/api/learning/health` drain.

Results:
- **UC:** accepted 350/350 (275 + 75), with 0 new quarantine claims.
- **UC history:** unchanged. The old attempts remain terminal, and UC's quarantine table still has its 350 rows.
- **Credits** (distinct canonical units, the 2 affected users): A+ 1 → 28 and formative 4 → 24. Both equal before ∪ replayed units exactly, so nothing is double-counted.
- **yw reconciliation:** all 350 replayed rows reconciled to central `accepted` (outbox accepted 2898 → 3248; 0 enqueued/pending/pending_mapping/quarantined).

Registry receipts, each registered and consumed once:
- `20260925-yw-p11-evidence-replay` (Pages);
- `20260925-yw-d1-0008-replay-ledger` (new data target `yw-reading-db-data`);
- `20260925-yw-p11-replay-run`.

Single authority: `/Users/ylsuen/CF/reports/operations/yw-evidence-replay-20260924/REPORT.md`.

Rollback options:
- **Code:** Pages `cf2c9943`.
- **yw data:** the ledger restore.
- **UC credits:** UC has no evidence withdrawal path, so withdrawing credits needs a separate owner decision, either a targeted removal of the 350 new attempts or a Time Travel restore.

## 2026-09-25 — P11 bounded evidence replay prepared

The owner decided on 2026-09-24 ("全部授權"):
- replay the 75 events labelled 2026-2027, which User Center's old `occurredAt` check quarantined by mistake;
- replay the 275 events labelled 2025-2026 (work from 2026-08-21 to 08-25) as 2026-2027 evidence;
- delete nothing: User Center quarantine rows and every prior outbox envelope stay.

User Center treats a quarantined attempt as terminal and requires `sourceAttemptId === sourceEventId` for YW event-v2. Each replay therefore gives the same outbox row one new deterministic attempt (`scripts/learning_evidence_replay.mjs`). The rest of the envelope is handled as follows:
- `sourcePayloadRef` keeps pointing at the original `learning_interactions` row;
- `occurredAt` and the learner's `attemptNo` are unchanged;
- no supersession is used, because it would stall the new attempt in `pending_mapping`.

Reconciliation now asks User Center for receipts by the envelope `sourceAttemptId`, falling back to `source_event_id`, and applies a receipt only to the row that still carries that attempt. For ordinary rows this is identical to before. For a replayed row, the old terminal receipt can no longer re-quarantine it.

Additive migration `0008_learning_evidence_replay_ledger.sql` adds `evidence_replay_ledger`:
- it archives the exact prior envelope and delivery state before the new attempt is written;
- its primary key makes the replay idempotent.

The operator executes an exact reviewed plan (350 = 275 + 75, one D1 batch per row) with a guarded dry run. It is never a public route. Delivery uses the existing `/api/learning/health` drain and User Center's hourly probe. Runtime tables, health contract `reading-schema-v6`, bindings, Queue, App content and native pointer are unchanged.

Local proof, real code only:
- 93/93 evidence contract tests, including the replay suite;
- an end-to-end run of the real replay executor, the YW drain and User Center `94197b6` consumer, receipts and credit derivation on production-identical schemas;
- result: 350/350 accepted (275 + 75), redelivery idempotent, old attempts still quarantined;
- credits equal before ∪ replayed units exactly.

Release, migration, run and acceptance are recorded in `/Users/ylsuen/CF/reports/operations/yw-evidence-replay-20260924/`.

Rollback:
- code: Pages `cf2c9943-92a9-4157-9321-3aaa6f8b7c82`;
- data: the ledger archives every prior envelope, and the pre-run D1 Time Travel bookmarks are recorded in that report.

## 2026-09-21 16:13 UTC — foreground continuation release accepted within scope

Production Pagescf2c9943-92a9-4157-9321-3aaa6f8b7c82, runtime sourcef817be5a91d99049f514cc4929359d2221da34e8, executorb388f07fc51930b95bdeb3cfd54eba6ad42c8984, formal artifact3e8d46f1653d552371a7d5f5b5631614cc6e833ceb2b5586d677090803aeb492.
Saved submissions receive bounded authenticated foreground continuation and
receipt-based study-guide card reconciliation. Accepted backend, source lease,
rate budget, evidence dedupe, shared config and native pointer/content remain
unchanged. Full precontent,46focused checks,85source contracts,108executor tests,
both CI environments, exact immutable preview/production readback and real
current-account UI reload passed. The isolated actual browser verified503,
60second cooldown and same-capture success with no external/model call.

The fixed16:00–16:10 natural window contained zero qualifying records. This
release accepts the Web behavior and authenticated interface; it does not prove
natural503 recovery or resolve the provider/Pulse incident. No generated formal
answers or readiness probes. Closing all clients retains the capture but does
not execute background grading. Immediate code-only rollback is Pages8b194940;
preserve all forward D1/Queue/My data. Documentation commits do not change the
pinned runtime or executor source.

Single acceptance authority:
/Users/ylsuen/CF/reports/operations/yw-pulse-permanent-repair-20260921/yw-continuation-production-acceptance.json.

## 2026-09-21 — saved evaluation continuation prepared

Accepted live remains Pages8b194940/source962ebcd. The temporary readiness
candidate was rolled back after its one verified upstream503; this source
restores accepted readiness routing and removes the expired trial pin.

Captured submissions now receive at most three serialized replay passes per
active lesson/owner and ten-minute window, with at least60seconds between
transient failures and longer server cooldowns respected. Visibility, offline,
identity and lesson fences prevent stale callbacks from posting the next item.
Closing the page retains the server capture; reopening uses the same authenticated
resume path. No background service, model, schema, Queue or policy change.
The original source lease, per-mutation/student budgets and source/My dedupe
remain authoritative. Server-resumed study-guide results update the matching
current card; missing receipts remain pending and ineligible results stay unpassed.

Full precontent and final46focused frontend/recovery/cache checks passed;85source
contracts passed. The actual isolated browser loaded the formal artifact and
verified503,60second cooldown,same-capture success and source-receipt reconciliation
with zero production/model calls. Exact external executor, publication and natural
record acceptance remain pending;
this does not claim provider recovery. Single authority:
/Users/ylsuen/CF/reports/operations/yw-pulse-permanent-repair-20260921/YW_CONTINUATION_PLAN.md.

## 2026-09-21 — authenticated feedback readiness qualification prepared

The existing AI-readiness endpoint now exercises feedback/medium through the verified YW service caller, using the same fixed non-student READY prompt. It retains authentication and same-origin enforcement, ignores client prompts and version headers, and writes no learning, grade or A+ records. Only this readiness call pins APIS candidate d17a995b until 2026-09-21 18:00 UTC; afterward it returns to normal routing. Formal evaluations retain their accepted behavior and normal routing.

Local validation and exact-source release are tracked in /Users/ylsuen/CF/reports/operations/yw-pulse-permanent-repair-20260921/APIS_DEADLINE_PLAN.md. This preparation is not provider acceptance. Current YW baseline/rollback is Pages8b194940-58a4-4afc-af4d-f27ec7f061b9, source962ebcd; preserve all forward data and native content.

## 2026-09-21 — bounded evaluator recovery prepared

Study-guide and formal evaluations retain one captured submission and one lease while allowing at most two APIS calls within the existing 45-second total evaluation deadline. Only a completed HTTP503 response with structured DEADLINE_EXCEEDED or UPSTREAM_UNAVAILABLE qualifies, with at least ten seconds remaining. Each outbound call consumes the existing durable four-per-mutation / sixty-per-student-window budget. Quota, circuit, credential, transport/abort, malformed answer and strict-normalization failures do not trigger another call. Cancellation reaches APIS; success records one authoritative result and deduplicated replays make no provider call. Failed evaluations retain the answer and truthful retryable status.

Opaque operation/attempt request IDs propagate into APIS logs; diagnostic events contain no identity, answer, prompt, credential or raw upstream message. Pages-log persistence remains a separate availability question. No APIS routing, model, global timeout, shared schema, frontend or native-content change. This repairs bounded leaf recovery; it does not claim the provider outage is cured. Immediate rollback is Pages1c54b957-d7ce-4123-8558-1539f8b451d6, preserving all forward data.

Release and live business acceptance are pending. Evidence: /Users/ylsuen/CF/reports/operations/yw-pulse-permanent-repair-20260921/RELEASE.md.

## 2026-09-20 — YW session display and evidence repair accepted

Production Pages `1c54b957-d7ce-4123-8558-1539f8b451d6`, runtime YW
`593e34ace5718e236ebaf3bb291935401cecf110`, executor `accac35ca739cefa0ac16868ec303aab2d3574f5`.
Resolved status and login controls are actually hidden on authenticated
desktop/mobile atlas states. Study-guide pending resumes use the correct
handler and retain captured event identity across rate windows. Bilibili
video pages retain direct playback links without rejected proxy calls.

Frozen seven-day source/My reconciliation matches 1453 events. A real
non-scoring lesson-open event has one matching accepted My receipt and
survives reload; central reading position and the current account remain
consistent after the final release. Raw answers and historical pending or
quarantined records are preserved, with no invented scores or bulk replay.
Full precontent, focused browser/source/controller regressions and both CI
matrices passed. Shared configuration and native content are unchanged.
Immediate code-only rollback is `c9e67cae-cad8-43d5-80a7-6a83c4d7bb62`; preserve
all forward D1/Queue/My data. The previous repair journal remains immutable.
[Single diagnosis, acceptance and recovery authority](/Users/ylsuen/CF/reports/operations/yw-session-evidence-20260920/REPORT.md).
Documentation commits do not change these pinned runtime/executor sources.

## 2026-09-20 — authenticated login-link visibility follow-up

The three initial session/evidence repairs are deployed as Pages c9e67cae.
A real non-scoring lesson-open event reached My with an accepted receipt and
matching source/central hash; reload restored central reading position. Final
visual inspection additionally found the hidden login link overridden by
`.text-button` styling. This follow-up fixes actual visibility, adds a desktop/mobile regression,
and sends known-rejected Bilibili video previews to their intact original
playback links without a repeated proxy failure. Release acceptance and exact rollback are
tracked in `/Users/ylsuen/CF/reports/operations/yw-session-evidence-20260920/REPORT.md`.

## 2026-09-20 — identity status and durable retry repair prepared

See [the exact diagnosis and validation](SESSION_EVIDENCE_REPAIR_20260920.md).
The candidate fixes an atlas/status CSS collision and preserves captured
submission identity when reacquiring current-window retry capacity. Source/My
1449-event reconciliation has no missing records. Existing pending evaluations,
history, grades, Queue transport, shared contracts and App content are preserved.
The accepted runtime and rollback are recorded in the linked task report;
this preparation section alone is not deployment acceptance.

Study-guide pending captures now resume through their original evaluator using
server-owned input and the same structured errors as direct submissions.

## 2026-09-20 — YW reader stability repair released and accepted

Production Pages `6d7ed869-9ca5-49e8-93bd-e0c920bcca85`, runtime YW
`25f57937503ba2c696db6245df702e8774bb3aa2`, executor
`dc791ac2b9c9587d38aec71cf2c869fcf2bd6271`. Authenticated desktop/mobile
focus retained exactly1400px, the same reader DOM and login, with zero extra
first-read fetches. Ordinary reload preserved login and existing first-read.
Full precontent, focused browser/owner tests,113executor tests and both CI
matrices passed. App pointer/tree and shared configuration are unchanged;
compatible-no-client-release. Exact rollback `ec81bef8` preserves all forward
data. [Single release, evidence and recovery authority](/Users/ylsuen/CF/reports/operations/yw-scroll-auth-20260920/REPORT.md).
Earlier preparation sections below are historical; documentation commits do
not change the pinned runtime or executor required for recovery.

## 2026-09-20 — reader scroll and identity refresh repair prepared

Authenticated production focus reproduced scrollY 1440 → 0. The Web repair
preserves the same owner's reader during background verification, pauses
writes without false logout, and prevents cloud resume from taking over the
open lesson. Desktop/mobile and full precontent checks pass, including simulated
account-switch/logout isolation and navigation during a pending identity check.
This source is prepared; deployment and live acceptance are recorded separately.
[Cause and verification](SCROLL_AUTH_REPAIR_20260920.md).

## 2026-09-18 — Lunyu citation display released and accepted

Pages `ec81bef8-4c28-47c4-8093-378be3666b31`, runtime source
`d08bc39ffc4ce4a9c60ecd7096d3392be30cef00`, is accepted. Twelve chapter citations
now appear on separate smaller lines. Actual desktop/mobile and ordinary reload
checks pass, with exact controller/stylesheet hashes and zero reading API writes.
The backend, lesson text/versions, saved mark offsets and native App content are
unchanged. Immediate rollback is `43b6e706-bfc0-4f5c-a11b-d956e2955d0e`; preserve
all forward data. [Implementation and verification](FIRST_READ_CITATIONS_20260918.md).
Full release/controller/rollback evidence:
`/Users/ylsuen/CF/reports/operations/yw-first-read-citations-20260918/release/RELEASE.md`.

## 2026-09-15 — web repair deployed and browser display accepted

Production Pages `43b6e706-bfc0-4f5c-a11b-d956e2955d0e`, runtime source `7ff736fd900ca0857666395e6188e528945b43d8`, formal artifact `6fa5f5749109843bdaa46a7bcefdd9cd6ef96accae97562049dfac50fc296be0` (1224 files). The renewed existing v2 leaf control accepted this deployment after source/build/CI, exact project/config/App readbacks, isolated public preview, and authenticated production browser checks. User-approved release-validation annotations in lesson1476 were saved (3 x HTTP200), first-read submitted (200), and reloaded with submitted/unlocked=true and all three labeled marks retained. The ordinary unlocked Yuque resource shows the saved first viewport, its 2026-08-11 date and not-full-text caption; original link and enlarged image were visually verified. No external full-text access is claimed.

Truthful assessment failure/cooldown and missing-rubric display are in the exact live artifact;40 focused tests and14 preview regressions pass. No AI-graded answer was submitted. Intermittent assessment availability remains unresolved while the separately prepared APIS recovery cannot complete authenticated qualification: the user-authorized ceiling is16 provider attempts, currently0 observed. Local credential search found no usable YW caller value; the prior paired-rotation receipt records temporary credential cleanup. Natural YW18:46 and UC19:02 Beijing recovery events preceded candidate traffic and are not release acceptance.

Rollback remains Pages `0670bd26-e2d8-494b-bef0-97ebce877ce5`; retain D1/Queue data. Full Pages projection, bindings, preview logger and App pointer/tree are unchanged. The fixed11:41:40.702–11:51:40.702Z host window has6sampled requests, all200; this limited aggregate is not AI grading acceptance. The independent UC candidate later failed NH heartbeat acceptance and was rolled back to0c252890; YW Web behavior and its own release acceptance remain unchanged. Shared receipt and final scope are recorded in the single live report: `/Users/ylsuen/CF/reports/operations/yw-uc-incident-20260915/serial-release/REPORT.md`. Earlier preparation entries below are historical.

## 2026-09-15 — assessment failure and empty rubric repair prepared

Incident continuation confirms the supplied lesson-1474 screen has no completed grade: the source retained one retryable assessment at10:05Z, and the matching APIS window contains a Lite8000ms TIMEOUT/503. The public source rubric is an empty array. The frontend now preserves typed failure status/cooldown and displays the appropriate durable retry guidance; missing rubric is explicitly disclosed without inventing criteria. Existing answer, mutation identity, score authority and retry deduplication remain unchanged.40 focused assessment/frontend tests pass. This is prepared source, not production acceptance.

Release evidence and persistent 上線 /16-provider-call authority: `/Users/ylsuen/CF/reports/operations/yw-uc-incident-20260915/HANDOFF-release.md`; current continuation evidence in `serial-release/`. Pages rollback0670bd26 preserves forward data; App pointer remains unchanged under compatible-no-client-release.

## 2026-09-15 — Yuque preview incident; candidate prepared

Status: source candidate only, not deployed. Pages remains
`0670bd26-e2d8-494b-bef0-97ebce877ce5`, source `5ed3e1b`.
The 07:00–07:15Z eyeball-only re-query has141adaptive observations and6failures:
2preview525 and4study-guide503. The user's alert denominator is142 and is kept
separate. Internal edge fetches and EarlyHints504s are not user failures.
The 09:00Z recovery alert predates any deployment and is natural recovery.

A bounded registered-resource probe reproduced525 for the existing Yuque
`rv463p?singleDoc` resource in lesson1476《大学之道》. Direct public HEAD returns200;
this does not prove the Worker-side path works. The original two terminal logs
identify only `other_registered`, so the new reproduction is not a retrospective
per-request identification of those two historical targets.

The candidate extends the existing first-viewport policy to this one exact
registered Yuque URL, using the unchanged reviewed16228-byte WebP with SHA256
`49db95bef8d2020345bd9680fed97840de58f95b49a17fa46232caa6411e518a`.
It labels the saved first screen as not full text, keeps the original link and
supports enlargement. A missing local image remains visibly failed without an
automatic remote retry. This mitigates preview availability; it does not repair
Yuque's full-text service. CText behavior remains covered by regression tests.

14 preview tests pass; formal staging and artifact checks pass with1224files.
The backend, source data, scoring, D1/Queue, logger, credentials and immutable
native objects/pointer are byte-preserved. The native default synchronization
gate reports an existing stale semantic digest, so release must use the existing
`compatible-no-client-release` receipt path after source publication/review;
do not move the native pointer or claim a full release gate has passed.

The independent assessment failures remain unresolved: complete125-event APIS
readback identifies8YWinvocations,6HTTP200 and2HTTP503/TIMEOUT. The remaining
2source503s are not attributed without evidence. The user separately authorized APIS repair with at most6new model calls;
qualification and production acceptance remain pending in the incident report.

Single incident evidence and review checklist:
`/Users/ylsuen/CF/reports/operations/yw-uc-incident-20260915/REPORT.md`.
Candidate rollback after an authorized release is the exact current0670bd26;
the earlierc66da540 anchor stays historical. No rollback or deployment occurred.

# `yw.bdfz.net` maintenance manual

## 2026-09-09 — CText preview mitigation accepted in production

Current Pages **0670bd26-e2d8-494b-bef0-97ebce877ce5**, runtime source **5ed3e1b7262c510de0434d4d690465f04931f7d4** (PR39). Existing v2 executor **1de239210af218ca8b94e726744dd76fee6a31a0** (ops PR40) accepted the deployment after real authentication and post-release telemetry. Immediate rollback is **c66da540-07dc-4f2f-9adf-dbf27fdd251d**, sourcea9d7f654. Artifact1224files/164473235bytes, digestc4026ac38605f1c42b270d87c2aae72423ae625e9bbe04cdf9146ffc03c29566; full config7c6d35e2feb54a7aa1965e9551b253755c315658caaea6b149d9a7753117def6. Logger36279914, bindings, credentials, D1/Queue and native276objects/pointer are unchanged.

Four exact CText references now show existing reviewed1024×640 WebP first screens dated2026-08-11, with explicit not-full-text captions and original URLs, including Liji #n9662. Real owner flow saved3marks and submitted initial reading06:50:34Z; My contained the corresponding non-scoring initialReadingSubmitted and5resourceOpened events. Both source and My UI read back after reload at06:59:58Z. All4compact,4enlarged and4reloaded images decoded, with0CTextproxyrequests. This verifies the actual preview/initial-reading path; screenshots do not restore the publisher's full-text service.

Fixed06:44:10–07:10Z telemetry: private logger78/78 retained ABR1 events,14requests withterminals,9HTTP200/5non-CText403/0CText/0HTTP521. Zone133adaptive aggregate requests,0HTTP5xx/521; sampleintervals1–4, so this is not133raw requests. Prior4storedCText521s are absent from the exercised repaired path. Five other preview403s are existing-policy redirect denials after upstream301/302/307, not raw upstream403. One learning/interactions422 at07:00:24.953Z remains unexplained. Those defects and fullYW/AI/fleethealth remain independently open; do not claim overall completion.

Acceptance authority: `/Users/ylsuen/CF/_meta/reports/operations/.my-architecture-serial7-20260909/yw-521-production-acceptance.json` (SHA25643b04bf8dc33b200020dfbb8bb084323eee4e9a3dddc06cc20c3374578cdd4b4); exact accept output `yw-521-production-accept-output.log`; final telemetry `yw-521-postrelease-freeze.json` supersedes the initial metadata-ID/null interpretation. Journal `yw-ctext-release-control/journal.jsonl` is **accepted**, SHA2564c56af5d391524a0b8b17e1fa7335e3c401ee37a118a061dcfef5612e382145c. Ownercodex-my-architecture-serial7.

Rollback procedure: use clean registered worktrees pinned to the exact YW5ed3e1b and executor1de2392 commits, Node24.18.0, then run `node foundation-yw-pages-leaf-release.mjs rollback --ops-dir <OPS_WORKTREE> --yw-dir <YW_WORKTREE> --executor-sha 1de239210af218ca8b94e726744dd76fee6a31a0` from the opsworktree. The existing v2 rollback explicitly accepts an accepted journal, verifies the exact owned candidate, and restores c66da540 with full config/Web readback. Never replay deploy or edit the immutable journal; preserve all forward student evidence. Later documentation commits are not deployed runtime authority.

Resource location/restore: source and four WebP inputs remain Git-backed in ieduer/yuwen-course; executor inieduer/cf-ops-scripts. Restore into absent manifest-registered worktrees using `git worktree add --detach <ABSENT_YW_WORKTREE> 5ed3e1b7262c510de0434d4d690465f04931f7d4` and equivalent opscommit1de239210af218ca8b94e726744dd76fee6a31a0; verify exactHEAD/clean status before rollback. Existingone-usejournal and sanitizedevidence remain retain_hot under E7, review2026-09-16, until superseding recovery acceptance; review date is not deletion authority. Reproducible taskworktrees/builds remain root-owned for exact cleanup. No new dataset/archive/credential is added. CAPABILITY_FIT=no-new-capability.

The older dated states below are historical where this accepted release supersedes them. `/api/learning/health` drains the outbox and `/api/preview` may issue a CText loginPOST; neither is a read-only health probe.


## 2026-09-09 CText 521 incident — repair prepared, not yet deployed

Owner: `codex-my-architecture-serial7`; independent transaction
`20260909-yw-ctext-local-preview`. Current live Pages is
`c66da540-07dc-4f2f-9adf-dbf27fdd251d`, runtime source
`a9d7f6549c017fc4f392a35f797103ff2d9707c9`. This is also the immediate
rollback anchor for the new repair; preserve the older e0ffb33c anchor as history.

Four persisted requests at 2026-09-09 05:35:42Z failed with upstream CText521
in `/api/preview`, all in lesson-1474《論語》十二章. These are not proof of a
whole-site origin outage. The 13:45 Beijing alert reports9/50; a separate
05:35–05:50 sampled aggregate reports8/31 with sample interval8. Those counts
and the four stored terminal records have different scopes. One later200
under very low traffic does not establish recovery.

The candidate uses four existing reviewed local screenshots before attempting
remote preview. It labels them as first-screen captures from2026-08-11, not
full text; original URLs, queries and #n9662 remain accessible. Local image
failure stays visible. Other resources retain their current behavior, and the
backend continues recording/returning real upstream errors. This changes only
Web presentation and the entry-asset cache hash; lesson data, stable IDs,
learning evidence, D1/Queue, authentication, APIS, native content, and the
private logger remain unchanged. `CAPABILITY_FIT=no-new-capability`;
Node24.18.0 and Wrangler4.100.0 remain the exact release tools.

Release uses the renewed existing v2 external executor in cf-ops-scripts,
with one new journal under the evidence directory below. The previous accepted
journal is immutable. Existing logger36279914 is verified read-only; this repair
must never create/upload a logger or mutate a binding. Current user authorization
delegates release methods and publication; no additional authorization schema,
credential or security exception is introduced. Exact published source and
executor pins, artifact digest and pending/accepted state belong to the new
transaction receipt, not to a guessed deployment ID.

Evidence authority: `/Users/ylsuen/CF/reports/operations/.my-architecture-serial7-20260909/`
(`yw-521-control-readback.json`, `yw-521-preview-log-readback.json`,
`yw-521-target-map.json`, `yw-521-preview-implementation.json`, root review,
formal build and release receipts). Transaction receipt:
`reports/operations/shared_hub_changes/2026-09-09-yw-ctext-local-preview.json`.
Executable checklist: `docs/VERIFICATION_STANDARD.md` and existing
`docs/VERIFICATION.md`. Local checks are distinct from actual authenticated
lesson navigation, enlarged previews and post-reload acceptance, which remain
pending. Do not report full CText source availability as fixed by screenshots.

Do not use `/api/learning/health` as a read-only probe: it drains the outbox.
`/api/preview` may perform the configured CText login POST; it is not a
read-only diagnostics endpoint. Inspect persisted events and control-plane
records first. No submission, credential change or notification is needed for
this presentation acceptance.

Resource location and restore: source and the four existing WebP inputs remain
Git-backed under this project; no external source or new data archive is added.
The owned release worktree is `/private/tmp/cf-task-20260909-my-architecture-serial7/yw-ctext-release`;
restore source from the exact published branch/commit recorded in the receipt
into an absent worktree, then run the pinned verification and artifact checks.
Canonical pre-existing dirty documents are preserved; the release worktree owns
only its declared files. Git source is retain_hot, private evidence retain_hot
with review2026-09-16 while this incident and the larger fleet goal remain open;
reproducible task worktrees/builds/profiles are removed at root cleanup.


## 2026-09-07 backup transaction remains unaccepted

YW preview runtime acceptance remains unchanged. The separate backup-only
transaction20260907-restorability-p0 now has full UC private-files offsite restore
proof, which is not YW D1 proof. YW database99c541e7-e70b-4584-b939-7e88a6dd68c5
still requires cloud-side encrypted export and full real temporary Cloudflare D1
restore with every-table API counts, sample integrity and exact deletion/readback.
The existing GitHub encryption key is usable in its environment, but the old
readonly credential's actual UC export failed401; new SUEN D1 Read credential
creation is blocked by automatic approval review pending fresh explicit approval.
No new D1 credential, data import, production database write or schedule occurred.
Existing master and five original environment secrets are preserved. Original
12R2baseline objects remain; their presence is not current full-restore acceptance.
Report and recovery owner: `/Users/ylsuen/CF/reports/operations/restorability_p0_20260907.md`,
codex-restorability. R3first/repeat/stale tests have not started. This documentation
commit is not a new Pages or logger deployment; canonical YW5dirty files unchanged.
`CAPABILITY_FIT=no-new-capability`.


## 2026-09-07 preview lifecycle and persisted diagnostics accepted

Release code is `a9d7f6549c017fc4f392a35f797103ff2d9707c9` (PR36), Pages
`c66da540-07dc-4f2f-9adf-dbf27fdd251d`. The exact external executor is
`ieduer/cf-ops-scripts@c4e5f4805b0242889fc92446c82aac7f4d66004b` (PR32).
Its one-use journal reached `accepted` on September7 after source/configuration,
full deployment history, formal artifact and custom/atomic host readback.
The 1224-file artifact is `ce3d9268253e984726abb86e34d047afb1a0fe9d16104c4d3cb43ac5b7075662`.
The isolated preview `6057d79f-0121-4783-80d5-5942aef701ef` was accepted first.

Private receiver `yw-preview-logs` version
`36279914-26b8-4f80-8e74-fb1828ee281e` is live through production `PREVIEW_LOGS`
only. Source, 10ms CPU cap, 100% custom logs, no other bindings, disabled
workers.dev/preview URLs/invocation logs/traces were read back. Preview has no
receiver binding. No model, UC, D1, Queue, credential or App data changed.
The Web-only receipt passed with unchanged App pointer `a5ccd441` and all276
immutable App objects; no client release is required.

Real anonymous Brave acceptance loaded189 lessons, rendered the registered
three-page PDF and visibly turned to page2, opened the registered HTML material,
and rendered HTML again after reload. HEAD returned200 with no body; Range
returned206 and exactly1024 PDF bytes. Two browser response UUIDs each matched
five stored stage events and one terminal success after reload, with104/77ms
and91353 bytes. No Pages/Workers tail was started for this acceptance. Stored
natural failures separately identified redirect-denied403 and upstream522.
The original eight502 causes are not retrospectively proven. Best-effort log
delivery, unset timeout/byte caps and unproven incoming-disconnect notification
remain explicit limits. No learner submission was used.

Evidence: workspace `reports/operations/.restorability-p0-20260907/` contains
`yw-production-acceptance.json` (SHA256 `b42a9f07933d1c526ef72fa0f467a3d649fbbacbe5faea20061a7443b55efde6`),
`yw-browser-correlated-log-readback.json`, `yw-head-range-readback.json`, and
`yw-release/journal.jsonl`; public transaction is
`reports/operations/shared_hub_changes/2026-09-07-yw-preview-logs.json`.
The provider query omits null-valued fields; never invent an error code from an
absent field on a successful terminal record. Events may arrive out of order.

Rollback uses the exact executor's `rollback` command with clean checkouts pinned
to the above executor and release-code commits and the existing journal. It
restores Pages `e0ffb33c-5604-449f-9ace-b34bb2f7b94f` / source `9842940`,
preserving D1, Queue, credentials and App content. The private binding may remain
inert. Do not repeat `deploy`, modify its immutable journal, or bypass the gate.
New documentation commits do not change the deployed code SHA. Source is
`retain_hot`; private evidence is retained for review on2026-10-07; reproducible
worktrees/builds/profiles remain owned by the original task for exact cleanup.
This accepted section supersedes the historical candidate statuses below.


## 2026-09-07 preview telemetry and persistence candidate

Owner `codex-restorability`, task `20260907-restorability-p0`, source branch
`codex/yw-preview-telemetry-20260907` based on the reviewed lifecycle candidate
`1e8b087` and live `9842940`. Canonical five dirty files remain untouched.
This candidate is not yet deployed; production remains Pages
`e0ffb33c-5604-449f-9ace-b34bb2f7b94f`.

- Adds fixed `YW_PREVIEW_STAGE_STARTED` and `YW_PREVIEW_TERMINAL` events with
  an opaque request UUID, stage, public host/MIME class, status, fetch/redirect/
  retry counts, byte/timing measurements and censored failure classification.
  No full URL/query, resource/student identifier, cookies, credentials, body or
  raw exception is logged. `response_constructed` means the Response object
  exists; it is not proof that headers reached the network/client. Raw upstream
  bytes are counted once, excluding transformed HTML output.
- Pages logs do not persist. A proposed private `yw-preview-logs` Worker,
  callable only through production `PREVIEW_LOGS`, independently sanitizes
  <=4096-byte event bodies and writes Workers Logs at 100% sampling. Public
  workers.dev, preview URLs and automatic invocation logs are disabled. No
  D1/KV/R2/Queue, Google, APIS or User Center writes are involved. The Worker
  resource and binding remain candidates, not existing live facts.
- Delivery uses `ctx.waitUntil`, a 1500 ms abort and at most 20 stage events
  plus one terminal event per request. A sink failure emits one safe local
  `YW_PREVIEW_LOG_DELIVERY_FAILED` and preserves the preview response. It is
  best-effort diagnostics, not a durable exactly-once queue. Events may arrive
  out of order; correlate by UUID/stage/duration, not arrival order.
- Prior lifecycle changes retain registry/SSRF/HTML/CSP/Range rules, cancel
  discarded streams and classify upstream errors. Actual timeoutMs/maxBytes
  remain unset pending representative natural timing/size evidence. The
  May12 compatibility date/flags are unchanged, so actual incoming-signal
  disconnect notification remains unproven; output-body cancellation is tested.
- 61 focused tests pass, including workerd HTML/PDF failures, real handler
  delivery into the receiver, receiver privacy/size rejection, and sink failure
  isolation. Wrangler4.100 strict logger dry-run is 4.57KiB. Full precontent
  initially stopped at macOS direct-browser SIGABRT; the existing LaunchServices
  launcher passed16/16 with approved local execution. The rest of precontent
  passed after adding the new modules to the Reading API fixture:74/74Reading
  checks,30/30native/release checks, and five PDF/extraction receipts verified.
  Formal staging and artifact-manifest checks pass: 1224 files, digest
  `ce3d9268253e984726abb86e34d047afb1a0fe9d16104c4d3cb43ac5b7075662`.
  The exact merged-source Web-only App receipt remains pending.
  See docs/PREVIEW_TELEMETRY.md for capability fit and per-operation cost bounds.
- Release must use an exact renewed external UC+YW executor, merged clean
  source, formal artifact, Web-only App receipt, private logger readback and
  live persisted event query after closing the Pages tail. No direct Pages
  Wrangler bypass. Rollback Pages e0ffb33c preserving data, credentials and
  App content; the private log Worker can remain inert for its evidence window.

Resource location: all new code is in this YW repository under `site/`,
`diagnostics/` and `scripts/`; no external source dataset is added. Private
receipts live in workspace `reports/operations/.restorability-p0-20260907`,
with runtime builds only under the registered task root. Source is retain_hot;
reproducible builds/profiles are remove-on-closeout. Restore source from the
reviewed Git commit into an absent manifest-registered worktree and verify Git
SHA/clean state before building. Logger data is provider-retained diagnostics,
not restore authority for student records.

Last reviewed: 2026-09-03 (America/Los_Angeles)

## 2026-09-07 preview lifecycle candidate — not released

Owner: codex-yw-preview-candidate. Candidate branch
`codex/yw-preview-lifecycle-20260907` in the existing YW object store; base is
GitHub `main@984294096954892993467f02cab2b307724d5fa3`. Pages GET on
2026-09-07 05:35/05:42 UTC still reports production
`e0ffb33c-5604-449f-9ace-b34bb2f7b94f`, with that SHA and clean metadata.
Metadata is a source pointer, not rebuilt artifact parity or user acceptance.

The leaf-only candidate cancels unused redirect/retry/auth/fallback bodies and
owns upstream and sanitized output streams until completion or cancellation.
It preserves the exact registry, SSRF policy, redirect ceiling, Range/HEAD,
HTML sanitization, successful-response cache headers and authentication rules.
HTTP failures retain their status and Retry-After and cannot turn into a PDF
fallback 200. Error responses intentionally use no-store and safe generic text;
network failures remain 502, redirect-policy refusal is 403. Before response
commit, source-injected deadlines produce 504; after commit they error the
stream and cannot change its status. Stream error details may be lost at the
transport/client boundary and require real browser acceptance.

**Hold:** `timeoutMs` and `maxBytes` remain null in the actual route. No
upstream/body p99 exists, and exact live source had no preview-specific byte
cap. Fixture limits only prove machinery; this is not a deployed bounded-time
fix. Registry ASSETS fetch/json and short-URL asset lookup precede this
external-transfer lifetime and retain their current behavior. Ctext login is
an existing upstream POST/session-cache side effect; abort is not rollback and
no new retry is introduced. Other preview fetches are existing GET/HEAD.

Live Pages compatibility date is 2026-05-12 with no flags. Incoming client
Request.signal notification is gated by `enable_request_signal` in the current
Cloudflare docs; do not claim real pre-header disconnect cleanup from injected
Node signals. Outbound AbortController and output-body cancellation are tested.
No compatibility flag, date, binding, capability or production setting changed.
CAPABILITY_FIT: leaf `no-new-capability`; same runtime, stores, costs and hubs.

Run Node 24.18.0 `npm run test:preview-transfer`, `npm run test:preview-workerd`,
`npm run test:preview-targets`, preview binding/resource/screenshot/import
suites, and `npm run check:preview-targets`. `release:check` contains no deploy,
but invokes the whole content/browser/precheck suite, native graph build and
formal staging/manifest gates. It is not the focused test for this candidate;
full release/build/browser/real-user verification remains unrun and required
before release. No install, alternate cache or browser was created.

Release remains exclusively through the separately reviewed external UC+YW
executor required by AGENTS.md lines 129–134. That is an explicit project
execution rule, not an inferred request for new user approval or permission to
change UC. The historical one-use executor is bound to an older exact SHA;
its callable authority for this candidate is unverified. Freeze current leaf
consumers before release: YW iframe/HEAD-preflight, sanitized HTML, PDF/download,
Range media; verify App no-content-change and shared-hub no-contract-change
dispositions. No full current fan-out or executor approval is claimed here.
Re-read production before release; the currently live e0ffb33c deployment is a
prospective code rollback anchor, not a tested rollback operation. Preserve
D1, Queue, central evidence, APIS credential pair and App pointers.

Candidate resource/recovery: the source branch above is `retain_hot` pending
review by suen/command task on 2026-09-08. It is local-only, not remote backup.
The disposable worktree is removed only after its commit is verified in the
canonical object store. After disk/manifest preflight and with the destination
absent, restore with `git -C /Users/ylsuen/CF/sites/chinese/yuwen-course worktree
add /private/tmp/cf-task-<TASK_ID>/worktree codex/yw-preview-lifecycle-20260907`;
verify `git rev-parse HEAD` against the candidate receipt and `git diff --exit-code`.
No external input was moved or archived; original dirty files remain untouched.
Receipt and measurement/release holds:
`/Users/ylsuen/CF/reports/operations/yw_preview_candidate_20260907.md`.

## 2026-09-03 Phase 2 bounded Web-only release gate

The App pointer is intentionally not part of this Web release. The default
`npm run check:native-content:deploy-sync` behavior remains unchanged and
fail-closed whenever the current Web graph differs from `latest-stable.json`.
There is no environment-variable bypass.

For change `20260902-user-center-yw-progress-resilience-v2` only, build and
verify one `formal-stable` `.release/site` tree, update the existing shared-hub
receipt with `path_decision.web_only_release`, and run:

```sh
npm run check:native-content:web-only -- \
  --receipt /Users/ylsuen/CF/reports/operations/shared_hub_changes/2026-09-02-user-center-yw-progress-resilience-v2.json
```

The gate requires an exact clean pushed `origin/main` SHA; the formal artifact
file count, byte count and aggregate digest; the exact
`compatible-no-client-release` disposition; and pre/post equality of both the
stable App pointer hash and the complete immutable App-content tree hash. It
still validates the current native audit, pointer schema/source-clean flag,
manifest, core bundle, immutable object inventory and release receipt. Only the
new Web graph's equality to the older stable App semantic digest is exempted.

Upload that same frozen artifact first to a non-`main` preview branch for
artifact/static/anonymous smoke, then without rebuilding to `main`. Preview is
neither a traffic canary nor a rollback target. Production acceptance and exact
live/rollback deployment IDs remain authoritative in the shared-hub receipt;
Pages rollback preserves D1, pending submissions, Queue/DLQ and central
evidence, and never moves the App pointer.

## 2026-09-02 retryable replay candidate

Automatic replay uses the original `clientMutationId` and admits at most one
local/server attempt for that mutation in a single pass. A retryable HTTP,
provider, timeout, transport or restorable-authentication outcome releases only
the in-memory replay guard so online/focus/visible-page or persisted-BFCache
recovery can try again; terminal contract and conflict outcomes remain blocked
for the page. The captured D1 answer stays authoritative and is never copied
into logs or list responses.

A retryable 503 must say that the answer is preserved but not evaluated or
counted; it must not tell the learner that a durably captured answer was not
recorded. APIS transport/error taxonomy and diagnostic-contract changes remain
outside this Phase 2 transaction.

Exact Node 24.18.0 source verification passed the complete precontent sequence,
including the focused evidence/replay matrix, 29/29 study-guide frontend cases,
72/72 evidence-contract cases, 74/74 local Worker integration checks, 16/16
mobile browser checks and the 13/13 plus browser shared-state contract. The
formal artifact contains 1,221 files / 164,453,537 bytes at aggregate SHA-256
`dfa64b4d179904e83c1ff2c6506e1a83e5fa5f0c8eab764e1b392c6cb78d70bc`.
Real authenticated offline/reload/reconnect acceptance is still required.
Until that passes, retain Pages
`9ec50748-5e2f-4c8f-a2b3-a759b439f61d`; code rollback never deletes migration
0007, D1 pending rows, Queue history or central evidence.

## 2026-09-02 resumable learning-evaluation authority

Every authenticated formal `/api/interaction-check` submission must be stored
in `learning_pending_submissions` before APIS is called. The authoritative
states are `captured`, `retryable`, and `completed`; the unique owner/mutation
constraint and source-event primary key make the original `clientMutationId`
the idempotency authority. Do not reconstruct, infer, or fabricate an answer
from logs, UI text or an AI response. Resume only the encrypted-at-rest D1 value
captured from the original authenticated request.

`GET /api/learning/pending-interactions?lessonId=<LESSON_ID>` returns only the
privacy-safe summary fields needed by the browser. `POST
/api/learning/pending-interactions/resume` accepts only a
`clientMutationId`, re-resolves the current authenticated owner, loads the
server-captured payload, and re-enters the ordinary evaluation transaction.
Neither route may return or log the raw answer, identity, session material or
caller token. The frontend first replays its same-browser pending item with the
original mutation ID, then resumes any server-only item after identity
hydration; failures remain retryable and must not be rendered as completion.

Production authority is GitHub
`main@17c24f50b7baef71f0a48dd21cbcf76bfc453069`, Pages
`9ec50748-5e2f-4c8f-a2b3-a759b439f61d`, and additive D1 migration 0007. The
pre-migration Time Travel bookmark is
`000002e5-00000008-000050da-a400788edb2aa159331df56ad9e3654a` at
`2026-09-02T20:46:00Z`. Do not restore that bookmark for an application-only
rollback: the new table is backward-compatible and completed evidence must be
preserved. A destructive D1 restore requires a separate incident transaction,
new rescue bookmark and exact impact review.

The APIS/YW caller pair is part of the same synchronized transaction. Current
APIS deployment `9b94a01c-4a44-42c5-a706-5baab1479777` serves secret-change
version `3742f239-31c5-4330-b385-fe666ce334e0` at 100%. Never promote the old
digest version while leaving the new Pages secret, or restore old Pages code
while changing only APIS credentials. The old raw caller token is not readable
from Cloudflare by design; credential recovery therefore mints a fresh value,
updates the 27-entry APIS digest map at 0%, proves `/caller-identity`, promotes
APIS, then installs the matching YW secret. No raw token or digest map belongs
in this manual.

The live release gate is: valid 27/27 APIS registry-policy parity, exact caller
identity, authenticated readiness 200, a real formal interaction with one
captured/completed row, one interaction/evaluation/evaluator-call/slot, one
central accepted disposition, healthy learning receipt, zero transport
pending, and Pulse `tracked` with no YW errors. Roll back code to Pages
`6ddd891e-cbb5-438f-8803-26ed4faf44b5` if those invariants regress, while
preserving D1, Queue, User Center and the working caller pair.

This is `CAPABILITY_FIT=no-new-capability`. The stable App pointer remains
`yw-3e77f0f7ffa5d042a6d06763`; the independently audited current native graph
is not activated. The explicit App disposition is
`compatible-no-client-release`.

## 2026-09-01 browser-dependent jitter release authority

The lesson masthead portrait ring must be visually static. It is a concentric,
rotationally symmetric decoration; rotating it cannot communicate state. The
former `portrait-orbit` infinite transform caused continuous compositor
resampling of thin circular lines. Safari and some Chromium builds can render
that subpixel paint churn as a persistent shimmer or page jitter even though
DOM geometry does not move.

Do not restore a perpetual animation on `.lesson-portraits::before`. The ring,
portrait controls, responsive layout and entry animations remain present. The
release test must reject an `animation` property on that pseudo-element and a
`portrait-orbit` keyframe. Browser acceptance waits for lesson data to settle,
then compares two frames at least 120 ms apart: the affected portrait region
must be byte-stable and `document.getAnimations()` must contain no running
`portrait-orbit` animation.

The same incident exposed an independent title-layout feedback loop.
`ResizeObserver` watches the title container, so `fitLessonTitle()` must be
idempotent when title text, available width and the compact breakpoint are
unchanged. Never restore unconditional removal and reapplication of the live
title font size inside an observer callback. A font-ready event may force one
bounded refit. The mobile-atlas browser suite must keep the title style and
portrait geometry unchanged for two seconds at desktop, desktop
reduced-motion and mobile widths.

This is a leaf-only `no-new-capability` CSS repair. It changes no content graph,
App pointer, Worker code, D1, Queue, User Center, APIS, binding, route, secret
or student record. Publish only through the ordinary formal Pages gate from an
exact clean merged SHA. Immediate rollback remains the pre-change Pages
deployment recorded in `PROJECT_STATE.md`; Pages rollback preserves all data.

The expanded blocker repair on 2026-09-01 restored the exact external
study-guide bytes and approved the already-present native source graph without
moving `site/app-content/latest-stable.json`. Three isolated native projections
were byte-identical, and the independent Android importer and release-candidate
contract suites passed. The exact clean blocked candidate also passed importer
validation with 304 immutable objects, the full reader/annotation graph, 379
vocabulary tombstones and 869 learning-manifest items while explicitly keeping
`activationAllowed=false`. The Web release must preserve the existing App
pointer; publishing native objects, moving that pointer or releasing an APK
remains a separate transaction.

Accepted source is GitHub
`main@33c2d3610552a4fa48aeb2effba10f027167ea21` (PR #30 on top of PR
#29). The one-use v2 executor released the exact 1,221-file / 164,442,131-byte
formal artifact, aggregate SHA-256
`06c8b3c3a9d45da64aff0792c966fc1a4ad7354c736581b42d92bc295188e790`,
as Pages deployment `6ddd891e-cbb5-438f-8803-26ed4faf44b5`. Custom and
immutable hosts read back the exact CSS `3f02460f4bd1671c…`, App
`eb610ae422ad7e06…`, marker `77cd8e1d04eea0e7…` and unchanged stable App
pointer `a5ccd441deb7b011…`.

Live Brave acceptance covered both hosts at 1280x800, 390x844 and desktop
reduced-motion. All six cases had zero running portrait animations, zero
settled changed pixels, unchanged portrait geometry, no overflow and no page
errors. Forty root and `/api/learning/health` requests returned 40 HTTP 200
responses and zero 5xx. The first deployment
`859a70fe-9a4d-4222-a0ba-ee3578d7daa2` was never accepted because it revealed
the title feedback loop; it was rolled back before v2. Immediate rollback for
the accepted release is `bb605868-d563-49d8-81db-21113bb8442b` at source
`9cd9daf10ea8ab4427c2962b46ab620f08c5a7fe`. Pages rollback preserves D1,
Queue, User Center and App state.

## 2026-08-28 `/insights` retirement and `/star` v2 design boundary

The personal page at `/insights` is retired because both of its data sources
are obsolete and its signed-in status text can claim cross-device records that
it did not load. The release source deletes the page and both dedicated assets,
removes its entry from the lesson and atlas navigation, and installs these
formal Pages redirects:

```text
/insights      /star   301
/insights.html /star   301
```

`scripts/test_release_site.mjs` is the executable copy contract for
`_redirects`. The generated formal artifact has 1,221 files and aggregate
SHA-256
`a6e79f71a9a6af0c8b05b68a9510ebec21b56b98ac05cf0c5f0b262d1c7a1853`;
its manifest includes `_redirects` and excludes `insights.html`,
`assets/insights.js` and `assets/insights.css`.

`docs/READING_CONSTELLATION_V2.md` is the sole review draft for changing
`/star` to durable-record origins. It maps every proposed lesson, word and
record node to a source D1 primary key, freezes existing layout inputs before
new origins, defines traceable brightness and retains the no-fabrication/A+
boundary. Do not implement its schema, backfill, node classes, three local
submission/status/health fixes or production canary until Suen explicitly
approves the design. Design approval would still not authorize a production
historical backfill.

This release adds no Cloudflare capability, migration, binding, Queue, native
pointer or student-data mutation. Release only the reviewed formal artifact
through the external UC+YW executor. Verify both redirect paths in signed-out
and signed-in real browser sessions, confirm `/star` renders, and read back the
exact Pages deployment. Static rollback restores the recorded predecessor;
D1 is preserved and never dropped or cleared.

Accepted source is GitHub main
`9cd9daf10ea8ab4427c2962b46ab620f08c5a7fe`. The separately reviewed,
one-use executor released the exact 1,221-file `formal-stable` artifact as
Pages deployment `bb605868-d563-49d8-81db-21113bb8442b`. The immutable host,
custom domain and Pages deployment list agree on source `9cd9daf`; the stable
App pointer remains byte-identical at SHA-256
`a5ccd441deb7b0111517c9c1ec597b98e16a6dac789bd32bff3daa96960285a7`.
Both redirect paths returned 301 + `Location: /star` on the custom and
immutable hosts. Fresh anonymous Playwright and an existing authenticated
browser session both reached a visible `/star`; the authenticated session
showed the normal empty constellation, not the login or offline state. The
deleted JS/CSS bytes are absent from the artifact; unknown retired asset paths
currently fall through to an HTML shell rather than serving the old assets.

Post-release custom and immutable learning-health receipts remained healthy.
The remote D1 aggregate was `submissions=0`, `star_nodes=0`,
`submission_words=0`, with `rows_written=0` and `changed_db=false`. No
student-data rollback applies. Immediate static rollback is prior production
deployment `12a0f7db-d4dc-49bd-b12b-84dc64befd3b`; secondary anchor
`52447a91-dd19-4980-a407-f19a752de19a` remains available. Preserve all D1
history during either rollback.

## 2026-08-28 APIS caller-auth release authority

The source includes authenticated POST `/api/learning/ai-readiness` as the
caller-auth acceptance path. It is deliberately not a public model proxy: the
request must be same-origin JSON and carry a valid My session; the Worker asks
APIS one fixed readiness question and discards the model text. It does not
reserve an evaluator slot or write D1, Queue, learning evidence, discussions,
content, or App state. Anonymous and wrong-origin requests fail before the
binding call. Use this path only for bounded release acceptance and retain its
per-caller quota protection after APIS enforcement.

This is a Worker-only Web release. Its formal artifact contains 1,223 files
with aggregate SHA-256
`6f4c2fc1610a00f2b0360a11e71542029f0c1d8d47d129318799caaa3d3e6f0c`;
the stable native pointer remains byte-identical at
`a5ccd441deb7b0111517c9c1ec597b98e16a6dac789bd32bff3daa96960285a7`.
The deliberate App deploy-sync gate remains red because no new App audit
receipt exists, exactly as required by the current Web-only release rule.

The external study-guide source directory is currently empty and its mtime is
2026-08-24, before this transaction. Searches of the canonical local path,
the accepted Drive archive prefix, the full connected Drive by exact filename,
Trash, Spotlight, `/private/tmp`, Downloads, Desktop and Documents found no
original PDF/extraction bytes. Therefore `verify:study-guide-sources` is not a
pass and must not be represented as one. This Worker release changes no
study-guide, catalog, content, native object or stable-pointer byte; restoring
those original bytes is a separate resource-preservation incident.

The accepted live Pages deployment is
`12a0f7db-d4dc-49bd-b12b-84dc64befd3b`, source
`89819f6650955b1d2d0b3a139384402788c799c8`. YW now calls `apis`
only through the production `APIS` service binding and requires the dedicated
server secret `APIS_CALLER_TOKEN`; the caller id is `yw.bdfz.net`. No Origin or
public gateway fallback remains. Missing binding or identity fails before an
APIS request and is mapped through the existing retryable evaluator-unavailable
contract. D1, Queue, User Center, content, and native-App state were unchanged.

Node 24.18.0 evidence includes the focused learning-evidence suite 69/69, the
complete release gate, mobile-atlas 13/13 in the required browser environment,
formal `.release/site` build/check, and the 1,223-file artifact manifest
`03b17d3f15ba206d513ec3d8ab53d814f5809ba9dff60287e24c4d06bd4c227b`.
Custom and immutable-host `/api/learning/health` both returned typed 200.
Immediate Pages rollback is deployment
`52447a91-dd19-4980-a407-f19a752de19a`; the prechange anchor remains
`f190cd2c-3023-40ac-8a88-c9d92c450627`. Ordinary rollback preserves D1
history and the evaluator ledger. The enforce-era verified product-path 200 is
recorded by the shared APIS receipt after registry activation.

## 2026-08-25 accepted release authority

The accepted live authority is Pages deployment
`f190cd2c-3023-40ac-8a88-c9d92c450627` from exact source
`26761feec523847b9f60dcda5b5328843b413c0b`, with app asset pin
`85fa19b1ba2a427d`. Its journal is
`/Users/ylsuen/CF/.yw-pages-release-20260825-academic-year-policy-v1`; acceptance
is bound to the redacted composite receipt under
`/Users/ylsuen/CF/_meta/reports/uc_yw_academic_year_release_20260825/`.

The acceptance covers classical lesson 1474 and non-classical lesson 1569,
two-or-more server-owned turns in both structure and author-question rounds,
refresh restoration, zero `evaluator_retry_exhausted` 429 responses, and a
fresh `2026-2027` formative event accepted by User Center with competency,
normalized value, and an exact source-owned drill-down. Test identities prove
the engineering path but never increment the real-student R3 numerator.

Rollback Pages first to `2471f1e4-884a-4e80-9801-589ebbace476`, then to
`619024c7-a261-405b-a13f-8581a90111ac` if necessary. Preserve D1 history and
the evaluator-call ledger during an ordinary Pages rollback.

## 2026-08-24 evidence academic-year authority and feedback timeout boundary

Every evidence envelope must take `academicYear` from the already validated
`compatibilityContracts.aPlusGate.academicYearPolicy.academicYear`. Never
derive it from `occurredAt`, a calendar boundary or browser input. The same
validation requires the active policy version and exact academic year; absence
or mismatch fails closed before evidence persistence. Commit `7f401d7` applies
this source rule and has focused Node 24.18.0/22.21.1 evidence-contract results
of 69/69 each, but it is not merged or live.

YW's feedback deadline remains 45 seconds. Current APIS v6.7.0 uses 12 seconds
per feedback upstream attempt, two retries, and 250/500ms backoff. The proposed
shared-hub change `20260824-apis-feedback-timeout-30s-v1` may change only the
APIS per-attempt feedback constant after separate approval; it must not be
emulated by raising YW to 60/75 seconds. A 30-second attempt can reduce typical
duplicate calls when upstream succeeds in 12-30 seconds, but increases the
single-key all-timeout bound from about 36.75 to 90.75 seconds. Treat both
effects as canary measurements, not assumptions. No APIS source or runtime was
changed by this documentation update.

The 2026-08-24 exact-prompt paired read-only probe is diagnostic only:
feedback had 0/10 responses within 60 seconds; chat had 5/10 normalized 200s,
four 60-second deadlines and one fetch failure, with every successful chat
response still above 45 seconds. Chat and feedback use separate traffic gates
(concurrency 10 versus 6), so this supports a task-specific APIS cause but does
not isolate the timeout constant or prove that 30 seconds will pass YW. Retain
the 45-second YW gate and require an authorized APIS canary.

## 2026-08-24 evaluator-call budget and release override

This section is the current authority where it conflicts with retained dated
history below. The release change id is
`20260824-yw-evaluator-budget-release-v1`; it is YW-only and makes no APIS,
User Center, Queue, binding, route or native-App change.

Migration `0006_learning_evaluator_call_ledger.sql` adds the append-only
`learning_evaluator_calls` table and two count indexes. Before the remote
migration, an exact D1 Time Travel bookmark was captured and recorded in the
redacted release receipt. Readback after migration proves the new table/indexes
exist with zero rows and the aggregate counts of the five pre-existing learning
tables are unchanged. The bookmark is a D1-incident anchor only: ordinary Pages
rollback must not restore D1 history.

Before every APIS feedback call, YW performs one conditional ledger insert
which enforces both limits:

- 60 calls per authenticated student per ten-minute window;
- 4 calls per `source_event_id` (the server-owned mutation key) per window.

Accounting is deliberately conservative. Success, timeout, upstream 5xx,
invalid JSON, gateway 429 and outcome-unknown calls all remain counted. A call
that never obtains a ledger row is never sent to APIS. Do not add localized
error-string matching such as `"系統繁忙"`, and do not refund or delete a call
row from the request path.

If either limit is full, trusted identity is incomplete, or D1 budget access is
unavailable, fail closed before APIS. Convert the independent learner
reservation to the existing `.002Z` short-cooldown form, preserve the answer
and mutation receipt, return structured 503
`learning_evaluator_budget_exhausted` or
`learning_evaluator_budget_unavailable` with `Retry-After`, and write no
interaction, evaluation or outbox record. A budget failure must never consume
a positive learner slot. Health contract `reading-schema-v6` requires the new
table and both indexes.

The integrated Phase 0 review found no P0 and remains labeled
`non-independent, pending independent confirmation`. Final source `1f19094`
passed the scoped Node 24.18.0／22.21.1 and mobile gates and was deployed as
candidate `c99a3ec8-2673-44bf-a942-631a820599fc`, but live acceptance failed:
lesson 1474 reached vocabulary 12/12 and study-guide 15/19, then the same answer
received four 503s despite 15-second cooldowns. UC also quarantined all 28
canary envelopes as `academic_year_invalid`. The candidate was not accepted;
the executor restored `2471f1e4-884a-4e80-9801-589ebbace476`, while D1 history
and the additive ledger schema were retained. Any retry requires a new change
authority after both failures are resolved. `619024c7` remains the second-level
anchor.

## 2026-08-23 evaluator availability override

Current production serves Pages deployment
`2471f1e4-884a-4e80-9801-589ebbace476` / source
`fa93ca825e9b0d914b4608c971152dcf581ae9ac`, but that deployment remains
`candidate_pending_acceptance` because it does not contain this evaluator
repair. Its immediate rollback is
`619024c7-a261-405b-a13f-8581a90111ac` / source `16b8277`. Do not accept the
pending deployment and do not change either production alias while this source
candidate is under verification.

The active evaluator contract is:

- keep the shared APIS request at `taskType=feedback` and
  `thinkingLevel=medium`; feedback receives a 45-second Worker timeout while
  other APIS task types retain 20 seconds. Both formal-dialogue and study-guide
  browser calls use 55 seconds so the client remains longer than the Worker;
- classify Worker abort, upstream 5xx and invalid upstream JSON as an evaluator-
  owned failure. Release the positive learner slot into a `.002Z` cooldown
  marker with negative slot numbers. The marker lasts 15 seconds, is excluded
  from learner resource/global window capacity, and permits the same mutation
  to reserve a fresh positive slot after expiry;
- return structured `learning_evaluator_unavailable` 503 with
  `Retry-After <= 30`, preserve the browser's exact answer and mutation receipt,
  and write no false interaction, evaluation, outbox or Queue evidence;
- reserve `learning_submission_rate_limited` 429 for real learner
  `window_capacity` only. The historical `evaluator_retry_exhausted` reason,
  its two-evaluator ceiling and its ten-minute wait are superseded and must not
  be restored;
- keep the ordinary `.000Z` lease, `.001Z` abandoned-lease reclaim,
  idempotency, concurrency and server-owned scoring contracts unchanged. A D1
  or final-ledger write failure is not relabelled as an evaluator failure.

The feedback/medium latency gate is 20 bounded samples with p95 below 45
seconds. The current pre-release sample produced 19 valid grounded responses,
one transport `TypeError`, p95 24.401 seconds and max 25.908 seconds. A five-
sample low-thinking comparison produced one invalid response, so latency alone
does not authorize lowering quality. Focused source verification is evidence
63/63 and frontend 27/27. Exact Node 24.18.0 and 22.21.1 each pass 245/245 TAP
tests with zero skip/fail plus every non-TAP gate; both verify the five study-
guide receipts and the 693-file textbook-page subset. The checksum-fixed formal
artifact is 1,223 files / 164,458,961 bytes with projected aggregate
`520aabbb9a462c3b18d491aa1163b37cba0e05b50aceec2c18463b4f692cee55`,
artifact aggregate
`31f5a020549387589336ecd6be29bea5416c166084672b411024c9f00ae94101`
and marker SHA-256
`870ae05d50a41a98cc44355277416d70a0cd7c9987e768c8cf81d65527aee3ae`.
Only the one-pass live learner acceptance remains pending authorization under
`docs/VERIFICATION.md`.

This is a YW leaf-only `no-new-capability` repair. Do not mutate UC, D1 schema
or data directly, Queue, APIS, App/native content, bindings, routes or the
existing executor. The old one-use executor remains exact-bound to `fa93ca8`.
Any repaired deployment requires a separate reviewed one-use YW-Pages-only
executor bound to the merged SHA and exact rollback `619024c7`.

## 2026-08-22 lesson 1474 staged-loop recovery contract

Production remains deployment `619024c7-a261-405b-a13f-8581a90111ac`, source
`16b8277afdf32618043703de4eb9b4098858b888`. PR #20 merged the reviewed repair
as runtime source `ef6272778db1dd3cfed227b47ac4cf17163eba3f`; PR #21 synchronized
the source/production boundary in project documentation. The merged source is not live.
Its first-read, study-guide, same-page checkpoint and formal dialogue changes
are governed by the newest eight-point standard in `docs/VERIFICATION.md`.

Operational invariants:

- a committed classical first-read source is independent of ancillary progress
  synchronization. Render the authoritative next-stage UI first, contain
  storage failures, bound both mutation and readback, and unlock after an
  ambiguous response only on an exact submitted lesson/text-version/digest;
  the bound includes response-body consumption. A stalled body cannot leave
  the UI pending, and an ancillary renderer failure cannot replace annotated
  text that has already rendered successfully;
- `submitting` is memory-only UI state. Persist a retryable `pendingSync`
  receipt with stable mutation ID, answer and reference-reveal time, normalize
  interrupted legacy snapshots on hydrate, and clear the spinner on success,
  structured failure, header/body timeout, storage failure and owner-scope
  transition. Do not send a formal assessment unless the exact retry receipt
  was first persisted;
- an unavailable study-guide evaluator returns the shared structured 503
  learning-evaluator contract before formal evidence, outbox or Queue writes.
  Generic 500 is not an acceptable dependency response;
- vocabulary checkpoint completion requires vocabulary, every active
  study-guide vocabulary/syntax item and every first-read correction. The
  final successful item rerenders progress and the check-stage controls on the
  same page; a refresh is never required for unlock;
- formal structure and author-question interactions are bounded multi-turn
  learning dialogues. History is reconstructed server-side only from the
  authenticated student/resource/interaction evidence ledger: at most four
  prior turns enter the next prompt and at most six return to the browser.
  Client-supplied history is never authority. Mutation replay is idempotent,
  and later lower scores cannot relock an already completed checkpoint. Keep
  author/coach identity consistent in the evaluator prompt, visual dialogue,
  transcript and accessible name; preserve authoritative attempt numbers when
  displaying a six-turn window and announce/focus only the latest feedback;
- when lesson taxonomy has no authoritative author, label and prompt the role
  as a text-reading coach. Never invent or impersonate an author. The 88
  local-practice lessons remain local/self-check, make no APIS/formal-evidence
  call and are outside this formal dialogue contract.
- identity discovery is fail-closed. Do not persist or enqueue reading
  position, font preference, first-read, lesson-open or check-stage mutations
  until the exact owner scope is resolved. Bind every asynchronous callback to
  its identity/lesson generation, discard stale A→B→A work, and never rebind an
  ownerless mutation to the newly discovered account. Bound session lookup,
  owner discovery and every shared-state owner check/mutation to 12 seconds.
  If the identity object is replaced for the same owner, rebind that owner's
  pending reading/font state to the new generation; a different owner must
  still discard it;
- the study-guide catalog and shared-state module are non-blocking startup
  dependencies with bounded body/import timeouts and same-page backoff. A
  failure must expose retry state while leaving core lesson text usable; a
  successful retry rerenders the current lesson without focus/online/reload.

The authenticated production acceptance used only the configured student
environment and ordinary UI writes. It completed lesson 1474 from first read
through 12 vocabulary items, three corrections, 19 active study-guide items,
evaluation and both formal interactions. Retain only aggregate receipts; never
record the account identifier, cookie, session, answer text or raw learner
content.

Final candidate verification passed on exact Node 24.18.0 and 22.21.1:
first-read 30 lessons/102 paragraphs, study-guide frontend 27/27, evidence
62/62, local progress 24/24, learning manifest 11/11 and the shared-state
browser contract. Both complete gates passed mobile trusted-touch 13/13,
Reading 74/74, native projection 22/22 and formal staging 5/5; both runtimes
verified five PDF/extraction receipts. Native-page verification used a
disposable 693-file / 75,196,340-byte subset fetched from the exact tracked
live public URLs and checked against the canonical inventory. The canonical
Drive token returned `invalid_grant`; do not describe this run as a fresh
archive readback. The formal staging contains 1,223 files / 164,456,389 bytes
with projected aggregate
`3eee253710281c30747e7ba6570f8da6cf0ef080836096b5aea8cbf6c336f0f1`
and tracked manifest aggregate
`4c46462b0798048ce69eac8b5c0ba2691d9979af41388d2299e7738a3b172f06`.
Independent final reviews found no remaining P0-P3.

GitHub Actions run `32623520208` passed the exact PR head under Node 24.18.0
and 22.21.1. A clean detached default-main rebuild after the documentation merge reproduced the
same formal marker, projected aggregate and tracked manifest aggregate above.

This is a leaf-only `no-new-capability` correction. It changes no route,
binding, schema, migration, direct D1 state, Queue/APIS/User Center
configuration, learning-manifest membership or native/App pointer. Those
dependencies remain `verified_no_change`.

Release is fail-closed at `.release/site` after source merge. Project policy permits Pages deploy
and rollback only through an independently reviewed external UC+YW executor.
The currently inspected external workflow is explicitly source-only and exits
before credentials, so neither checkout/manual Wrangler upload nor its prior
forensic upload command is release authority. Before production, a separate
review must activate a callable executor and prove rollback to current
deployment `619024c7-a261-405b-a13f-8581a90111ac`. Do not edit project policy,
use raw `site/`, or create an ad-hoc deploy script to bypass this gate.

## 2026-08-22 mobile and staged-learning production authority

Current production is Pages deployment
`619024c7-a261-405b-a13f-8581a90111ac`, branch `main`, exact source
`16b8277afdf32618043703de4eb9b4098858b888`, with atomic URL
`https://619024c7.yuwen-course.pages.dev`. It was built only from the clean
formal `.release/site` staging: 1,223 files, projected aggregate
`223f05a5aa6333ba3e4be61f04aafc00afafac98359d979a3d1c942678d2e724`,
artifact-manifest aggregate
`c744b7ac352c11b5cea45377ce297d69d4a3b142027a768bcb59dbf76bcd98b1`.
PR #18 / GitHub run `32607440011` passed both exact Node authorities before
the detached merged-source rebuild.

Custom and atomic routes read back the exact content-hashed app,
first-read controller and manifest bytes; learning health is HTTP 200 healthy.
Live trusted-touch mobile checks passed 7/7. Authenticated lesson 1727 read an
already-submitted first-read source and exposed both downstream local-practice
stages without a console error; no new learner submission was created.
Anonymous lesson 1693 exercised both local-practice controls with no formal
evaluation request, while formal lesson 1497 remained login-gated. The live
authority remains 189 student lessons = 101 formal + 88 local for both
structure and author-question.

Immediate production rollback is
`6426b70e-d39b-4ba9-898b-0f5e7a1c3859` / source `26f126b`; the older
`581a0180-2085-4960-8cd0-4aee17cb2abd` anchor remains available. Rollback is a
Pages code/static action only: never delete or rewrite D1/outbox/Queue history.
After rollback, rerun the custom/atomic asset hashes, learning health, live
mobile touch suite, lesson 1727 negative and lesson 1497 positive controls.
This release ran no direct D1 command or migration and changed no Queue/APIS/
User Center configuration, route, binding, schema or stable native/App
pointer. Authenticated acceptance retained the existing identity-
reconciliation boundary and created no new learning submission.

## 2026-08-22 mobile and staged-learning repair contract

The current release candidate repairs three coupled UI/authority failures
without changing the published learning-manifest denominator:

- atlas ownership belongs to the width media-query boundary. A viewport-height
  resize may refit the title but must never close an already open compact
  drawer; only entering `(max-width: 1180px)` from a wide viewport may close it;
- a failed first-read submit is ambiguous because the source session can be
  committed before downstream evidence. Read back the authenticated source
  once and unlock only when its lesson ID, `textVersionId` and `textDigest` all
  match and that exact source is already submitted.
  Never convert a downstream evidence failure to success without this source
  readback or a separately designed durable compensation contract;
- `site/data/learning-manifest.json` is the formal interaction authority.
  Its 101 selected-volume lesson interactions retain the existing APIS,
  evidence and A+ behavior. The other 88 student-visible lessons are explicit
  local practice only after identity ownership resolves: no
  `/api/interaction-check` request, no formal score and no D1/Queue/User Center
  write. Any 100% UI completion that depends on local practice remains
  ineligible for the hidden `lessonCompleted` evidence event. A stale
  authenticated client receives HTTP 422
  `learning_resource_not_published` after the existing identity reconciliation
  but before APIS or any formal interaction, evaluation, reservation, outbox or
  Queue write. Expanding those 88 lessons into the formal denominator is a
  separate synchronized learning contract change and is forbidden in this
  repair.

`lesson-1727` is the canonical negative/formative regression: its structure and
author-question controls must remain usable as local practice, and its
deterministic structure prompt must anchor正文 rather than the lesson title,
`《左傳》` source label or the Spring-and-Autumn map caption. `lesson-1497` is
the canonical published positive control and must retain formal evaluation.

This is a `no-new-capability` decision. Existing Pages/Workers Static Assets,
D1, Queue, APIS service access, User Center identity and native-content pointer
are sufficient; the change adds no runtime capability, binding, schema, route,
data class, cost surface or App dependency. Current pre-release production was
re-read on 2026-08-22 as deployment
`6426b70e-d39b-4ba9-898b-0f5e7a1c3859` / source `26f126b`; immediate rollback
is `581a0180-2085-4960-8cd0-4aee17cb2abd` / source `04ca518`. Use the executable
release and live-acceptance gate in `docs/VERIFICATION.md`; chat or screenshots
are not release evidence. This paragraph is the pre-release snapshot; the
production authority and rollback that supersede it are recorded immediately
above. The App deploy-sync gate remains intentionally red
without a new approved App audit receipt. A Web-only release may proceed only
through the existing reviewed path while preserving the stable native pointer
and every referenced native object byte-for-byte; never fabricate an audit
receipt or relabel that App gate as green.

## 2026-08-20 production launch authority

Current production is Pages deployment
`6426b70e-d39b-4ba9-898b-0f5e7a1c3859`, exact source
`26f126bfb38c62b251bbe8815d6ef32c4594bce7`. Immediate static rollback is
`581a0180-2085-4960-8cd0-4aee17cb2abd`, source
`04ca518767b39b75832740007be11b5b902b0a8c`. Production uses the existing D1,
service binding and YW v2 producer unchanged. The v2 main Queue is intentionally
open; its 2026-08-21 readback is `delivery_paused=false`, main backlog zero and
v2 DLQ backlog zero. Emergency rollback pauses only
`bdfz-learning-evidence-yw-v2`; never pause v1 or either DLQ as a substitute.

Authenticated launch acceptance used a normal UI lesson open, not a fabricated
envelope. It advanced source interactions 284 to 285 and central YW evidence
277 to 278. The new row is the exact preactivation canary shape, enters the
`mapped_accepted` branch, persists as durable `accepted`, has non-scoring
eligibility, null numeric values and null scoring policy, and creates no credit
or weekly/A+ change. Five prior `academic_year_invalid` samples remain intact
and are never replayed. This validates transport, not September scoring; the
first real 2026-2027 scoring event is checked read-only after the automatic
2026-09-01 00:00 Asia/Shanghai handoff.

The source receipt reconciler has a 15-minute CAS lease. After that lease
expired, a normal HTTP 200 learning-health request ran the existing drain and
the source outbox read back `central_disposition=accepted` with a receipt
timestamp. Never replace that path with a manual D1 update.

The one-shot read-only Codex heartbeat `yw-9` is active for 2026-09-01 00:05
Asia/Shanghai. It may verify the first genuine scoring event but must report
waiting when no real sample exists; it has no deploy, Queue or data-write
authority.

PR #16 GitHub run `32447617539` passed both exact Node jobs. Returning and fresh
browsers both load 189 lessons from the source-hash entry assets. A direct APIS
probe with the exact YW headers returned 200 in 4,118 ms. If APIS later misses
the 20-second boundary, the UI receives the reviewed retryable 503 instead of
an opaque 502 and no false evidence is written.

## 2026-08-20 Web launch, cache and pre-activation transport contract

- Treat the five local entry assets in `site/index.html` as immutable browser
  resources. Each `?v=` value is the first 16 hex characters of that tracked
  source asset's SHA-256. Run `npm run test:static-asset-cache` after changing
  any of those source bytes. A date, feature label or unchanged query value is
  not cache authority; it can strand returning students on mutually
  incompatible script generations.
- During the exact pre-activation window recorded by
  `YW_PRE_ACTIVATION_TRANSPORT_CANARY`, the server—not the browser—maps a normal
  `lessonOpened` request to `lessonPhase=release_canary`. At expiry it returns
  to an empty lesson-open phase automatically. Do not add a test-only public
  ingest, hand-construct an envelope, trust client occurrence time, or extend
  the window by accepting a browser phase. Acceptance requires a normal
  authenticated lesson open plus source ledger, Queue, UC evidence and source
  terminal-receipt readback; credit/snapshot/grade/F deltas must remain zero.
> **Superseded on 2026-08-23:** the following historical 20-second/two-attempt
> rule is retained only as incident evidence. The evaluator availability
> override at the top of this manual is authoritative.

- APIS evaluation remains bounded to 20 seconds. The first evaluator failure
  may release the existing durable reservation for one same-answer retry and
  must return `learning_evaluator_unavailable`, HTTP 503 and `Retry-After: 15`
  without writing an interaction or outbox row. A second failed evaluator
  attempt continues to return the existing 429 exhaustion result. Never
  fabricate a score or record an unassessed response as evidence to make the
  UI appear successful.
- The pre-change deployment for this transaction was
  `581a0180-2085-4960-8cd0-4aee17cb2abd`, source
  `04ca518767b39b75832740007be11b5b902b0a8c`; it is now the immediate rollback.
  The production authority is the exact live readback in the closeout section
  above; chat output is not an operations authority.

This is `no-new-capability`: it uses the existing Pages Functions, static
assets, D1, service binding and v2 Queue producer only. It changes no schema,
binding, route, Queue configuration, scoring rule or native content pointer.

## 2026-08-20 post-PR-#12 combined authority contract

PR #12 was merged unchanged as
`10177b360077ef1347db531c14ca287757ef2d8f`. PR #14 ordinary-merges that exact
main and must preserve both the PR-#12 assessment/native semantics and the
following server-authority boundaries in one deterministic artifact.

- `site/data/manifest.json` is the lesson identity authority for every mutation.
  Keep `getLessonMeta` / `getLessonData` fallback semantics only for read
  compatibility. Mutation handlers must call the authoritative variants and
  stop a catalog-absent lesson before APIS, D1, outbox or Queue work. A lesson
  ID that merely matches `lesson-*` is not authority. In particular,
  first-read mark, delete, submit and resolve must resolve the exact manifest
  lesson before calling a helper that can mutate D1.
- `/api/reading/submission` accepts the student's exact three words plus an
  optional `sourceEventId`. It must never read a browser-provided `aiScore`,
  `aiVerdict` or `source`. With no source event, the submission remains valid
  but has no score bonus. With a source event, the Worker joins
  `learning_interactions` to `learning_evaluations` and requires the same
  student, lesson, `contextWords` interaction, `a_plus_gate` role,
  `source_ai_assessment` method and normalized three-word set. Any mismatch is
  HTTP 422 and creates no submission.
- `source` is runtime-owned: `synthetic` exists only when the explicit local
  `READING_TEST_SLUG` seam is present; otherwise it is `live`. Never add a
  production binding for `READING_TEST_SLUG`. History responses must project
  this current trusted runtime value and never return the legacy stored column,
  which older browsers could set. Reordering or simplified/traditional
  normalization may dedupe the same three words, but it cannot borrow an
  assessment for a different word set.
- `submissions.ai_score` and `ai_verdict` are compatibility storage, not read
  authority. A dedupe without a matching source event must clear both fields.
  Constellation brightness and the lesson/history projections derive scores
  only from `learning_interactions` joined to `learning_evaluations` with the
  same server-owned role and method predicates, then intersect the normalized
  three-word evidence key with an actual submission key. A valid assessment
  for an unsubmitted word set does not brighten a lesson. Never restore a
  `MAX(submissions.ai_score)` brightness path: pre-hardening browser values
  cannot be distinguished in that column without a migration/data rewrite.
- `/api/lesson-blueprint` accepts only `lessonId` as lesson authority. It must
  load the exact manifest lesson and literary-taxonomy row, derive title, block,
  excerpt, allowlisted normalized mode and genres from those server assets, and
  ignore browser title/block/excerpt/mode/genres. It returns the reviewed
  source-deterministic blueprint with `cache-control: no-store` and performs no
  APIS or runtime-cache operation. Unknown lessons return HTTP 400 and a known
  lesson without its taxonomy authority returns HTTP 503, both with zero APIS
  and cache effect.
- `/api/interaction-check` accepts browser lesson metadata only as untrusted
  compatibility input. The scoring prompt must derive normalized mode, genres,
  author names and the response speaker from the exact
  `site/data/literary-taxonomy.json` row, and title/block/excerpt from the exact
  hydrated manifest lesson. A missing taxonomy row is HTTP 503 before identity,
  APIS, D1, outbox or Queue work. The learning ledger may retain only the
  registry-allowlisted student response and mutation/session fields; it must not
  retain browser title, excerpt, mode, genres or authors.
- The ten authenticated Web mutation routes are `/api/interaction-check`,
  `/api/learning/interactions`, and Reading submission, vocabulary,
  study-guide, first-read mark/delete/submit/resolve/reconcile. Before reading
  any binding or resolving identity, every Web Cookie request must carry exact
  `Origin: https://yw.bdfz.net` plus `application/json`. Native authorization
  remains Origin-independent only for the exact existing header format, still
  requires JSON, and must pass `resolveNativeSession` plus the exact native
  projection before identity reconciliation or any business side effect. A
  syntactically valid but rejected native token is not authorization. The local
  `READING_TEST_SLUG` seam never bypasses the gate.
- `POST /api/discussions/:lessonId` is a retired legacy write surface. It always
  returns HTTP 410 with `discussion_write_retired` and `cache-control:
  no-store`, without parsing the body, reading a credential, or calling GitHub,
  D1 or Queue. The removed UI must not be restored implicitly. GET remains the
  bounded read-only compatibility path; any future student discussion feature
  requires a separate authenticated, privacy-reviewed, rate-bounded design.
- Preserve the hostile gates in `scripts/test_reading_api.mjs` and
  `scripts/test_learning_evidence_contract.mjs`, plus blueprint coverage in
  `scripts/test_lesson_blueprint_quality.mjs`: browser-forged score/verdict/
  source stays null/empty/runtime-owned; legacy scores cannot brighten or appear
  without source evidence; a nonexistent lesson cannot enter submission,
  first-read or semantic ledgers; blueprint absence has zero APIS/cache effect;
  retired discussion POST has zero outbound/data effect; and valid source
  evidence is bound by exact user/lesson/interaction/method SQL predicates.
- Pull-request CI must run the evidence contract, lesson-blueprint quality and
  local-D1 Reading API suites on both exact Node 24.18.0 and 22.21.1. Those
  focused suites do not require the archived 693-page fixture and do not grant
  deployment, D1, Queue or User Center mutation authority.
- The post-PR-#12 combined local receipt is exact Node 24.18.0 and 22.21.1
  complete `precontent:check`, focused 96/96, Reading 74/74, evidence 52/52,
  blueprint 6/6, native-content 22/22 and release-site 5/5 on each runtime,
  plus five PDF/extraction receipts on each. The formal artifact was rebuilt
  after both complete gates and then checked by both runtimes: 1,223 files /
  164,387,142 bytes, projected SHA-256
  `ac6efa919a516c272209a94e0f078373bbfaabdf5c28766dd188cb0b077ec65e`,
  artifact aggregate
  `3fcc42802b5f2478e0cc3ec3ffa720ce7feacff6fe9a14ae17c0dddf32085825`
  and tracked manifest byte SHA-256
  `9ff27ae8abd5b7dcafc503aa493809d2ff4b119cb176bdbf481f9298dda975a6`.
- The 2026-08-20 Cloudflare readback still names production deployment
  `18213286-37d1-4b71-80b6-78e8b986ed3d` at source `a97eba7`. Do not infer that
  this Draft source correction is live. The live carrier/static-contract drift
  and unavailable `/api/learning/health` remain release blockers.
- Before any release, run the 2026-08-20 section of `docs/VERIFICATION.md` on
  exact Node 24.18.0 and 22.21.1. Formal release must stay blocked while
  `check:native-content:deploy-sync` reports that the canonical source graph
  lacks an approved audit receipt. Do not generate or approve that separately
  owned Web/App receipt as part of a server-authority patch.
- Keep PR #14 Draft while its ordinary merge of exact main `10177b3` completes
  GitHub CI and a fresh exact-head P0/P1 review. Neither predecessor green suite
  nor the combined local receipt authorizes ready or merge by itself.
- This is a `no-new-capability`, source-only correction with no schema,
  migration, Queue, binding, new route or configuration change. Roll back source by
  reverting the exact candidate commit and rebuilding/checking
  `docs/baselines/site-artifact-manifest.json`; preserve D1 history. There is no
  production rollback action for this Draft because it performs no deployment.

## 2026-08-15 combined assessment, retry and native formative source draft

- Native reading identity remains owned by the accepted
  `bdfz-native-auth/1` projection. Do not restore the historical
  `bdfz-yw-native-session-rpc-v1` shape or duplicate native identity parsing in
  `site/_worker.js`.
- After `getReadingStudent` has authenticated and reconciled the stable User
  Center user, formative mastery must still preserve the request's credential
  class. Absent or non-native authorization may call Web `resolveSession` and
  `getFormativeMastery` only with the bounded User Center cookie. Exact native
  authorization calls `getNativeFormativeMastery` with that native authority.
  A native request never falls back to the Web RPC, even if a same-user cookie
  is also present.
- `nativeAuthorizationDecision` is shared by `getReadingStudent` and
  `readingFormativeMasteryRpcDecision`. It treats an unrelated Bearer or other
  authorization scheme as non-native, so a valid Web cookie remains usable.
  Any header in the case-insensitive `Bearer ywat_` namespace that fails the
  exact native format is native-looking malformed input: it returns 401 before
  either identity RPC and cannot downgrade through the cookie. If exact native
  and Web credentials resolve to different stable User Center ids, the request
  also remains 401.
- `readingFormativeMasteryRpcDecision` is the single source-side RPC selector.
  Malformed native authorization returns no method and no credential. If the
  selected named-entrypoint method is unavailable, the Worker returns 503 and
  performs no alternative RPC; it must not reinterpret an infrastructure or
  contract gap as an anonymous student result.
- This YW route does not prove that the paired User Center deployment exposes
  `getNativeFormativeMastery`. The Draft remains undeployed until the separately
  owned User Center source defines the exact request/response contract, keeps
  the existing non-scoring projection byte-compatible, and passes native
  expiry, revocation, wrong-client, cross-user, malformed-result and sensitive
  logging tests plus the shared-hub release gate.
- The change adds no Cloudflare capability, binding, migration or data path.
  It does not authorize User Center, D1, Queue, Pages, App or production work.
  Roll back source with a normal revert of the exact YW commit.
- Pull-request CI must retain `scripts/test_reading_identity.mjs` in the exact
  Node 24.18.0/22.21.1 focused matrix alongside the manifest, evidence,
  preview-binding and assessment suites. Route-level tests must retain the
  non-native-Web, malformed-native-401, cross-identity-401 and missing native
  method 503 cases.
- The combined source candidate is verified only by the unified 85/85 focused
  matrix plus both exact-Node complete source gates. Its sole formal artifact
  authority is 1,223 files / 164,378,212 bytes, projected aggregate
  `21485dbc7c0c167925a0f3d56835ee19b379ce413aff23aab4c102b244e1f922`,
  artifact aggregate
  `ae7c907010f3a148f7b68a3bfc5442220091759202acb85ce5a11e04f742f0a2`
  and tracked manifest byte SHA-256
  `48b94d286f50a33f9cb9095e05655f6eba2d4ae712c1adb99f033ac6162339e4`.
  Do not reuse either predecessor PR's artifact receipt.

### Historical production boundary

- `yw.bdfz.net` currently resolves to Pages deployment
  `18213286-37d1-4b71-80b6-78e8b986ed3d`, source
  `a97eba7589ed6afa7df30ba4f37f2241a22d90d0`. Deployment
  `8da16237-ac91-47e1-afe2-7843e2d4c8a4` / source
  `0ff5d5604ceefef92c99c07033f1e900d9edaaed` is the stable rollback, not the
  current production carrier.
- Keep production D1 migrations 0001--0005 and all existing rows intact. Live
  reading remains schema v4/evidence v1; the current producer is the v1 Queue,
  while v2 main/DLQ remain paused with no producer or consumer. Learning health
  remains transport/formative-only and cannot be cited as scoring or A+ proof.
- User Center production remains the v251 rollback. The existing Web cookie
  binding is not native/v2 authority, and neither production nor current UC
  source implements the native mastery method required by this YW candidate.
  Treat every later 2026-08-11 "current production" paragraph as historical.
  Do not deploy from this source draft.

## 2026-08-15 assessment and bounded evaluator-retry contract

> **Superseded on 2026-08-23:** the following historical `.001Z` evaluator-
> exhaustion contract is retained only as incident evidence. Evaluator-owned
> failures now use the top-of-file `.002Z` short-cooldown contract and consume
> no learner slot.

- Keep objective grading source-owned in `site/study-guide-assessment.js` and
  the realistic corpus in `scripts/study-guide-answer-fixtures.json`. A
  single-choice response is accepted only by this precedence: one explicit
  choice on the full response; exactly one answer-lead A--D letter; or exactly
  one deduped A--D letter in the full response. Multiple distinct letters are
  ambiguous. Do not reintroduce `而` as a lead splitter: ordinary phrases such
  as `从文意而言，应选A` and `而A项的解释有误` must remain intact. Preserve the
  explicit known rejection of `A项错误，B项正确`. Circled-source feedback renders
  the source glyphs (`①②④`) even though grading compares numeric identities.
- `learning_submission_slots.created_at` remains the schema-free durable lease.
  A first evaluator-stage failure may exact-CAS the current `.000Z` lease into
  an expired time, allowing one immediate contender to reuse the same event and
  write the once-only `.001Z` reclaim marker. Concurrent release/reclaim races
  must admit one change/evaluator, never a new slot. If the reclaimed evaluator
  fails, expire its timing without removing `.001Z` and return
  `evaluator_retry_exhausted`; every later attempt remains rate-limited. Never
  release for D1, final-ledger, outbox or Queue-recording failures. The bounded
  promise is one YW slot and at most two APIS calls, not zero upstream cost.
- Keep `learning_submission_rate_limited` backward compatible while preserving
  `limitReason=window_capacity|evaluator_retry_exhausted` and the exact positive
  `retryAfterSeconds`. Both browser surfaces must distinguish capacity from
  exhausted evaluator retries; neither may tell a student to loop immediately.
- `/api/learning-check` remains retired, but its request must pass the normal My
  authentication boundary before 410. `/api/chat` is unused and retired with
  410. `/api/lesson-blueprint` must stay source-deterministic and spend zero APIS
  calls for anonymous or authenticated requests. Do not replace this with an IP
  limiter or a per-request mutable global; any future runtime-AI restoration is
  a separate authenticated capability transaction.
- Pull-request CI must retain the manifest, evidence, preview isolation,
  assessment fixture, browser retry and deterministic lesson-blueprint suites
  under exact Node 24.18.0 and 22.21.1. Hostile coverage must include evaluator
  call/parse/normalize failure, immediate retry, ten-way release and reclaim,
  `.001Z` preservation, third-evaluation rejection, and zero-APIS retired routes.
- This is a `no-new-capability` source-only change. Existing Pages, D1, Queue,
  User Center, App and scoring contracts remain unchanged. Rollback is to revert
  the exact candidate commit and regenerate/check the formal artifact manifest;
  there is no production rollback because this task deploys and writes nothing.

### Future GKS Beijing-paper relationship (separately blocked)

The claimed “2026 北京卷语文” JSON remains an unverified YW input and must not
be treated as a YW question bank, answer authority or release input. GKS owns
the upstream evidence. Current canonical GKS `master` is
`c741e66add56d458df37bcf678ba8fec61779645`; its current rolling-five release
is 2022--2026 with 119 items. Draft PR #1 remains an open conflicting historical
branch whose relevant content is already present on canonical master; it is not
the current source or publication authority.

Canonical convergence does not make the GKS release reusable YW authority. A
future YW transaction must independently re-read the then-current GKS source
and live hashes and require a continuous original paper, two independent
sources, per-page/per-question visual evidence and crop SHA-256, independent
Codex answers, dual sign-off and the public release hashes.

After that gate, use a separate PR from the then-current YW `main`. The only
intended first-stage surface is a hash-pinned, link-only overlay rendered in
`site/assets/app.js#renderMatrix()` inside the existing
`site/index.html#transfer-matrix`. A deterministic new mapping may contain only
GKS source pins, `resourceKey`, `resourceVersion`, `questionType`, order, crop
SHA-256, exact GKS deep link, and a manually reviewed YW lesson/competency
association. It must copy neither question text nor answers, use
`credentials: "omit"`, keep `evidenceOwner=gks` and `scoringRole=none`, and
hide on coverage/manifest/version drift. The existing forum-blockquote “本課真題
錨點” is presentation content, not GKS publication proof.

Until that independent transaction is authorized, do not touch
`site/data/manifest.json`, `site/data/lessons/**`,
`site/data/learning-manifest.json`, `site/data/lesson-competency-manifest.json`,
`site/data/study-guide-catalog.json`, vocab/reader-document data,
`site/app-content/**`, `site/app-content/latest-stable.json`, `site/_worker.js`,
preview registries, `wrangler*.toml`, migrations, Pages projects, D1, Queue,
User Center, APIS, nav, Pulse, Companion or either native content repository.
Do not run `build:data` or route exact GKS links through the YW preview proxy.
Those are explicit production/shared-hub NO-GO boundaries, not deferred work
inside this assessment/retry candidate.

## 2026-08-14 dedicated precheck project contract

- The primary `yuwen-course` project must keep all previews on
  `yuwen-reading-db-preview` with no `USER_CENTER_EVIDENCE` service and no
  `LEARNING_EVIDENCE_QUEUE`. Pages preview bindings apply project-wide, not to
  one branch, and the project retains historical preview deployments.
- Only the new Direct Upload project `yuwen-course-foundation-precheck` may use
  `wrangler.precheck.toml`. It binds `USER_CENTER_EVIDENCE` exactly to
  `bdfz-user-center#YuwenEvidenceIdentity` and the preview D1, but contains no
  Queue, production D1, custom domain or production traffic binding.
- Before any deployment, the external executor must read back that the named
  project is newly created with zero deployment history. It may then deploy
  one exact write-disabled artifact, require a single exact deployment and
  verify the source SHA and binding topology. Reusing the primary project or a
  project with prior deployments fails closed.
- Apply preview D1 migration 0005 in its own journaled phase, independently of
  production YW 0005. Require the exact migration hash, sole-new ledger row,
  schema, `quick_check`, foreign-key and aggregate watermark readbacks before
  the precheck may authenticate a test account or reconcile central receipts.
- `npm run test:preview-bindings` and
  `npm run check:precheck-binding-types` are the executable source gates. CI
  runs three binding tests with the existing 41 focused learning-contract
  checks, for 44 tests per exact Node job.
- This source correction creates no Pages project, deployment, migration or
  student-data write by itself. Scoring policy, artifact bytes and App pointer
  remain unchanged.

## 2026-08-13 structured error and idle-recovery closeout

- All generic learning-interaction failures that represent a classical reading
  prerequisite retain a machine-readable `classical_*` code, HTTP 422 status,
  `retryable=false` and `retryAfterSeconds=null`. A timed submission conflict
  retains its exact positive retry interval. `site/assets/learning-evidence.js`
  must pass these fields to the caller; it must not throw away the response as
  a generic network failure.
- Catalog/formative cache skew is a route boundary, not only a helper
  invariant. On the first digest mismatch, invalidate both authorities and
  reload the catalog once. If the submitted digest or item semantic revision
  changed, return `study_guide_catalog_changed`/409 before APIS, reservation,
  learning-ledger, outbox or Queue work. The hostile route test must observe
  the old then new catalog digest and zero prohibited writes.
- Idle recovery uses the existing supported request chain. The exact canonical
  User Center SHA comes from the UC strong-workspace audit pin at review and
  release time; that source runs hourly `scheduled()` growth-source
  maintenance, and its exact YW probe requests
  `https://yw.bdfz.net/api/learning/health`; the YW Pages request context
  attaches `drainEvidenceOutbox(env, 50)` with `ctx.waitUntil`. The drain
  reconciles before retrying and preserves the pending-mapping monotonic CAS.
  Do not add a Pages Cron Trigger.
- These changes do not alter the learning/scoring contract or Web/App content.
  Keep `site/app-content/latest-stable.json` byte SHA-256
  `a5ccd441deb7b0111517c9c1ec597b98e16a6dac789bd32bff3daa96960285a7`.
- Pull requests run `.github/workflows/learning-contract-ci.yml` on exact Node
  24.18.0 and 22.21.1. The workflow has read-only repository permission and
  runs the focused learning-manifest/evidence tests plus a deterministic formal
  Web artifact build/check against the tracked checksum manifest; it must never
  gain a deploy, Cloudflare credential, D1 or Queue step. Run
  `precontent:check` separately on both Node authorities before a release-source
  handoff.

## 2026-08-13 evaluation correctness and retry boundary

- `site/study-guide-assessment.js` is the source-owned objective grader. Choice
  extraction is limited to the answer lead and accepts exact letter or circled
  choices; explanation prose is never searched for extra option letters.
  Punctuation and sentence segmentation use deterministic source comparison.
  Open answers may use APIS only when no deterministic rule applies; their
  normalized result must contain a finite 0--100 score plus all required
  feedback fields. A real zero stays zero and malformed output fails closed.
- `site/data/study-guide-catalog.json` and
  `site/data/lesson-competency-manifest.json` are one release boundary. Before
  a write, the Worker verifies catalog digest and item semantic revision against
  the formative manifest. It may invalidate and reload both caches once; any
  remaining mismatch returns `study_guide_catalog_changed` and does not reserve,
  grade, or write evidence. The current content-addressed snapshot is 241 total
  / 193 active / 48 tombstones, catalog
  `yw-study-guides-eae416d57be24516`, formative
  `yw-formative-65a150df80285f4e`. These counts describe this release only;
  updated questions require a new task-pool digest and complete mapping/readback.
- AI interaction evaluation is not an anonymous practice API. It requires a
  My-authenticated identity, a non-empty client mutation ID, and a durable
  submission reservation created before APIS. The reservation is bound to
  user, resource, payload, window and source event; only the in-process trusted
  object can finalize it. Duplicate evaluation returns an exact remaining
  retry window, not a generic immediate retry instruction. Failed evaluators
  remain bounded by the same eight-per-resource/ten-minute policy. The browser
  retains the mutation ID across failures/in-progress responses and deletes it
  only after an accepted durable receipt; do not generate a new retry ID.
- APIS requests abort after 20 seconds. The legacy `/api/learning-check` route
  is deliberately HTTP 410 because it had no source-ledger/My evidence write;
  do not restore a parallel evaluation endpoint. Existing local anonymous
  records remain preserved but cannot be accepted as new evidence or completion.
- Preview and production use the same exact service-binding identity contract.
  With a session cookie but no working `USER_CENTER_EVIDENCE.resolveSession`,
  evaluation fails 503. No cached identity, public HTTP `/api/me`, browser body
  identity, or native/Web mismatch may authorize a student write.

## 2026-08-12 e310/v2 learning-source contract override

This source-only override supersedes the older frozen-denominator statements
below for a future 2026–27 release; it does not change current production.
User Center remains the identity, immutable-evidence and A+—F scoring core.
YW reports server-verified facts through the existing dedicated Queue and must
never report a grade, weight, points, band or source cap.

- `site/data/learning-manifest.json` and
  `site/data/interaction-definitions.json` jointly define contract
  `yw-aplus-e310-v2`: release `yw-release-f78c3cae78ac3ac3`, 869 mapped
  resources, 768 eligible performance units, 101 non-scoring evaluations and
  the fixed 2026–27 requirement of 692 distinct canonical units.
- The annual policy and task pool are independent. A fully mapped later
  release can create another valid route to a canonical unit, but cannot
  change 692, the A+—F bands, dimension weights, targets or source caps without
  an explicit new academic-year policy version.
- Formal envelopes use the distinct new event schema
  `bdfz-learning-evidence-event-v2` and carry the delivery lineage required by
  the central source contract. Legacy `bdfz-learning-evidence-v1` is emitted
  no longer and remains only in the User Center historical adapter. Delivery identity
  includes source contract/release, canonical unit, resource version and
  source attempt. Annual scoring credit uses user, academic year, policy
  version and canonical unit, so Web/Android retries and revisions do not
  double-count.
- During the paired User Center cutover, the isolated `yw-v2` consumer accepts
  only e310/v2 events for `2026-2027`; the existing `yw-v1` consumer remains
  attached only for legal historical backlog replay. Neither queue may accept
  the other contract or academic year. Old evidence and snapshots are
  immutable; no synthetic migration or completion backfill is permitted.
- Apply `migrations/0005_learning_evidence_central_receipts.sql` before the
  Pages carrier. It adds only central receipt state and one recovery index;
  it does not update or delete an old outbox row. Reading health then reports
  `reading-schema-v5`. A missing migration makes health fail closed.
- The source outbox is the durable recovery authority. Queue `enqueued` is
  transport state only. User Center returns exact per-attempt dispositions;
  `accepted` and `quarantined` settle an attempt, while `pending_mapping`
  stops duplicate Queue delivery but remains polled until it advances to a
  terminal result. The receipt write is an exact compare-and-swap against the
  disposition that was read, and only D1 `changes=1` counts as reconciled;
  stale polling therefore cannot move a terminal row backward. Stale
  unresolved `pending` or `enqueued` v2 attempts are re-emitted with the
  original identity and payload.
- YW is Cloudflare Pages: it can produce Queue messages but cannot own Cron
  Triggers or Queue consumers. Recovery is invoked by normal interactions and
  `/api/learning/health`; User Center's hourly Worker probe supplies the idle
  recovery heartbeat. The UC Worker owns main/DLQ consumption and bounded
  scheduled replay. Do not add a Pages `[triggers]` block.
- `deliveryRecovery` in compound health is aggregate-only and contains no
  student or attempt identity. Unknown releases are durably observed as
  `pending_mapping`; no unimplemented alert is claimed.
- Historical v1 delivery is not recoverable through the v2 source outbox.
  Production cutover therefore remains blocked until the v1 main queue and
  DLQ are empty and every v1 YW outbox identity is reconciled against User
  Center, or an explicit original-key v1 replay path is implemented and
  verified. Queue emptiness alone is insufficient.
- Unknown release/version/mapping is a pending-mapping operational condition,
  never a student zero or F. It may be replayed only through the central
  idempotent helper after the mapping becomes active; it is observed and
  surfaced, not described as alerted unless an alert delivery receipt exists.
- Android consumes the same formal resource inventory and User Center ledger;
  no Android-specific denominator or scoring route exists. This change does
  not alter the App repository or release pointer.

Source verification before any paired release:

```bash
npm run check:learning-manifest
npm run test:learning-manifest
npm run test:evidence-contract
npm run test:formative-mastery
git diff --check
```

The central architecture authority is User Center
`docs/LEARNING_EVIDENCE_AND_SCORING_ARCHITECTURE.md` together with workspace
`runbooks/bdfz_learning_evidence_integration_standard.md` v2. This candidate
uses stable Cloudflare Queues plus D1 and Worker scheduled maintenance.
Workflows, Dynamic Workflows, Pipelines and D1 read replication are not part
of the grade-authoritative hot path.

## 2026-08-12 User Center and native evidence boundary

- Do not equate the 723 active vocabulary questions with formal evidence.
  `site/data/learning-manifest.json` is the item-level authority: the current
  graph contains 382 formal vocabulary resource keys and 341 additional
  student-visible local-practice questions. The browser must keep all 723
  visible, submit only an exact manifest match, fail closed if a formal key is
  absent from the active vocabulary index, and label local practice as not
  part of formal A+ evidence. Changing the 382-item formal subset is a source
  policy change, not an App/UI synchronization fix.
- Keep `recordLearningInteraction` as the only authority for YW correctness,
  attempt number, eligibility, scoring role and resource key. Native clients
  send raw answers only and reuse the same `/api/reading/*` handlers.
- A native request is authorized only by the existing User Center
  `bdfz-native-auth/1` projection for client `yuwen-native-android` with data
  capability. A malformed bearer never falls back to a Web cookie, and two
  simultaneous credentials must identify the same User Center user.
- Compound learning health contains deliberately separate formative and A+
  receipts. The current 2026–27 A+ authority is e310/v2 (869 published, 768
  eligible, fixed requirement 692); the older 1,156-item b530/v1 descriptor is
  historical 2025–26 authority only. Never substitute formative transport or
  a historical descriptor for the resolved annual A+ contract.
- Queue delivery is at-least-once; stable mutation IDs and source event IDs are
  the idempotency authority. `enqueued` is not consumer-delivery proof.
- Historical anonymous interaction responses may still be displayed from local
  state but cannot advance completion or A—F evidence. New evaluation requests
  require authenticated My identity; unknown evidence statuses fail closed.

### Classical Web-to-App content projection

- Native content must consume, never reconstruct, the reviewed Web artifacts
  in `site/data/classical-first-read/`. The source index currently contains 30
  lessons / 102 paragraphs and fixes `offsetUnit=utf16_code_unit`, stable
  paragraph keys, exact text versions and text digests.
- `scripts/build_native_content.mjs` validates that every first-read lesson is
  an active student lesson, that index and asset counts/versions/digests agree,
  and that the combined text equals the ordered paragraphs. It emits one
  `classical-first-read-index` object plus 30 receipt-bound
  `classical-first-read` objects and catalog paths.
- This projection does not alter the learning manifest, formal vocabulary
  denominator, score, eligibility or A+ contract. A dirty or blocked build may
  only write a candidate pointer; moving `latest-stable` still requires clean
  source, a real Pages deployment receipt, a current independent content audit
  and the paired Android import/verification transaction.

## 2026-08-11 Web reading finalization override

This is retained as the 2026-08-11 operational receipt. The 2026-08-15 current
production boundary at the top supersedes its former current-production claim.
Older paired Web/App and 2026-08-09 candidate sections remain historical.

### Historical student flow

- Students can use 189 lesson units. The source manifest retains 191 records,
  including two hidden system records. All 189 student-visible pages use one
  masthead for title, `起始` orientation, portrait and a collapsed owner-scoped
  local-step disclosure. The main reading column no longer reserves a separate
  right rail. The redundant `先找方向` label is absent. New readers default to
  126%, while a stored local or remote reading-size preference remains intact.
  The atlas and progress denominator use the 189 student units; two system
  records remain hidden, and a valid explicit lesson URL wins over anonymous
  remembered history.
- The 30 classical lessons first collect the immutable no-punctuation,
  no-annotation reading. After submission, that reading remains visible,
  followed by source-bound learning tips and the canonical annotated text.
  Inline notes are numeric superscript buttons with `role=note` content, hidden
  initially, typed only once, and collapsed on repeat click or Escape with
  focus restoration. The shared renderer binds all 2,933 references to the
  preceding visible character or word in both classical and modern texts.
- Vocabulary and vocabulary/syntax study-guide interactions require the
  existing non-scoring `readAcknowledged` receipt for `annotated_reading`.
  Client mutation IDs are stable per lesson/text version; the Worker enforces
  the receipt and preserves idempotent replay. Existing vocabulary evidence is
  grandfathered so previously active students are not stranded.
- `site/data/classical-learning-tips.json` deterministically projects 18
  source groups to all 30 classical lessons. `site/lesson-blueprint-rules.js`
  gives all 189 student lessons a unique text-anchored, mode-specific structure
  question and rejects author impersonation or generic rearrangement prompts.

### Resource and preview policy

- `site/data/wechat-archive-map.json` is the reviewed source-to-archive map for
  all nine student-visible WeChat articles. Rendering and preview generation
  must contain `wx.bdfz.net`, never direct `mp.weixin.qq.com` targets.
- `bdfz.yuque.com` is forbidden in student-visible links and preview targets.
  Exact `pkuschool.yuque.com` lesson pages may be proxied; exact Google Sites
  lesson pages are screenshot-first and 17 reviewed BDFZ exact roots load the
  real remote sites directly in card and full-page modes. `xue.bdfz.net` is
  absent from student resources and every preview authority.
- Preview registration is exact-target: arbitrary sibling paths, redirects to
  an unregistered target, active MIME and IP literals fail closed. Current
  registry: 538 targets / 118 redirects / 75 hosts, digest
  `sha256:887931515ae55b93d579a6892b5146ef68466c1e2c3ae5ed0c8022e00f2e84b7`.
- Every rendered iframe/document/image/audio/video preview exposes a full-page
  expand control. Close, Escape and shrink clear the mounted media and restore
  focus. After exact deletion of E01, 16 permanently unavailable resources and
  the confirmed-dead Bilibili item and the empty exact Sichuan gazetteer
  `content_30068` page, the audited set is 351 page resources: 334
  have screenshots, 11 have a verified direct presentation, and 6 are not
  embedded because an external condition remains. The 49 authenticated
  recoveries are 22 `ctext.org` pages and 27 `forum.rdfzer.com` pages; their
  browser credentials, cookies and session state are not stored. The 334
  entries deduplicate to 328 WebP files / 12,795,016 logical bytes;
  `site/data/preview-screenshots.json` SHA-256 is
  `30193e813611eb5e9ec09e2da99f81e5bca50597ed8b16839097eb70458333af`.
  Deleted resources are removed from the Web projection and registries rather
  than retained as blockers; no permanent/remove blocker remains.

### Release, data and rollback

Safe QX hash routes use the exact remote app; all 17 Wikisource targets use
reviewed screenshot-first rendering; five YouTube resources use explicit
click-to-play `youtube-nocookie.com` frames. The lesson chat stays unloaded
until the student selects `進入同讀`, so its remote input cannot focus and
scroll the parent lesson before user action.

Current production is Pages deployment
`18213286-37d1-4b71-80b6-78e8b986ed3d`, clean carrier source
`a97eba7589ed6afa7df30ba4f37f2241a22d90d0`, deployed at
2026-08-11T16:25:28.112875Z. The atomic deployment URL and `yw.bdfz.net` return the
same formal marker SHA-256
`e384299f11f5695cfe118950bf4f486e1d803ba6fca4335816c49e03dac437c8`.
Remote readback confirms D1 migrations 0001--0004, `reading-schema-v4`, and
compound learning health 200. This Web release did not export, migrate or write
D1; it changed no User Center, Queue, App or scoring contract.

Live atomic/custom-domain byte checks match the carrier for the marker, app,
styles, prompt rules, preview registry, screenshot manifest and classical-tip
dataset. Production serves 191 source records / 189 student lessons, registry
538/118/75 and screenshot disposition 351/334/11/6. A read-only 390-pixel
browser smoke confirms numeric note expansion, no horizontal overflow, all five
top links opening safely in new tabs and no `xue.bdfz.net` DOM reference. The
live independent-load sweep passes all 189 lessons and 30/30 aggregate checks.

User direction pauses App/User Center follow-up while the Web content is
settled. Therefore `check:native-content:deploy-sync` is expected to reject the
new Web graph and is not reported as passing. Do not create a replacement App
receipt/schema or move `site/app-content/latest-stable.json`. Build the
production `formal-stable` artifact, verify its marker/checksum and deploy only
from a committed clean tree. Roll back Pages to the stable deployment
`8da16237-ac91-47e1-afe2-7843e2d4c8a4` if live checks fail; preserve D1 and the
unchanged App pointer.

No new Cloudflare capability is adopted. Release tooling is Node `24.18.0`
from `.nvmrc` and lockfile Wrangler `4.100.0`.

## 2026-08-09 self-study-loop candidate override (historical)

This section records the 2026-08-09 source and release disposition. It is
retained as historical production evidence and does not authorize the current
Web release.

### Learning flow and source authority

Classical lessons use three visible stages:

1. `起始 · 無注疏初讀`: an authenticated student marks at least three UTF-16
   ranges in a no-punctuation text, records first guesses and a summary, then
   submits an immutable first-read snapshot.
2. `細讀 · 詞級疏通與知能清算`: textbook punctuation/inline annotations and
   selection lookup unlock; server-owned vocabulary and study-guide assessment
   determine eligibility. A previously wrong vocabulary answer needs the
   source contract's subsequent correct evidence and the browser follows the
   server verdict.
3. `考辨 · 評價與遷移`: the 0--100 `本篇有意思` slider is non-scoring, while
   curated comprehension items use source answers or a visibly labelled,
   non-unique `Codex 參考答案` rubric.

Modern lessons keep the existing three-word initial response and
`字句之改`. Classical lessons do not render the old duplicate `通讀正文` or
`字句之改` stages.

The no-punctuation artifact is generated from the reviewed textbook reader,
not copied blindly from a special study guide. The Qu Yuan special PDF omits
three textbook passages and contains transcription differences; the Su Wu
special PDF includes a later supplement outside the selected textbook excerpt.
The PDFs remain authoritative for learning cards, prompts and supplementary
material, while the textbook reader remains authoritative for the displayed
canonical lesson text and stable offsets. The UI states this distinction.

### Formative identity and scoring isolation

The public aggregation unit is `lessonId + competencyTag`, with four tags:
`first_read_process`, `vocabulary`, `syntax` and `comprehension`. The current
active completion-key set is the denominator; valid completed keys intersect
that set for the numerator. A semantic change to prompt/answer/rubric/tag gets a
new completion key, while an unchanged rename or explicit reviewed alias may
preserve completion. Retired and review-required items remain in history but
leave both numerator and denominator. A zero denominator is `unavailable`, not
0%.

The exact candidate contracts are:

```text
Interaction registry:      yw-interactions-2026-08-09-v2
Formal manifest:           yw-e310d45b1d81e9ad / 869
Formal digest:             sha256:e310d45b1d81e9adf6182bd50ea02842daf69a8981aa29ff03b2da30b0846aca
Formative manifest:        yw-formative-52b574175221646f / 1,021 / 115 lessons
Formative digest:          sha256:52b574175221646f466a1f55c64730195a99e2756c59a6ea83717da8811832c9
Study-guide catalog:       yw-study-guides-f4c48caf4acbabb4 / 241 / 193 active
Study-guide digest:        sha256:f4c48caf4acbabb44e14b6d01011c91cb8b659845cf492cecd43348424aa575d
```

`studyGuideItemCompleted` is `performance + formative +
source_mixed_assessment`; only a server-normalized eligible result at or above
60/100 enters the formative numerator. This projection is non-scoring and must
never activate or change A--F, A+ or a formal coverage receipt.

### Resource location and restore

The five original PDFs and extraction JSON are required external source
material under:

```text
/Users/ylsuen/CF/output/pdf_study_guides_web/
```

Their exact paths, SHA-256 values, byte counts, page counts, extraction paths
and extraction receipts are recorded in:

```text
scripts/study-guide-curation/special-guides.json
scripts/study-guide-curation/selected-compulsory-upper.json
scripts/study-guide-curation/selected-compulsory-middle.json
scripts/study-guide-curation/selected-compulsory-lower.json
```

`npm run verify:study-guide-sources` must read the actual PDF/extraction bytes
and page metadata before a release. The JSON catalog under `site/data/` is
derived and regenerable; the PDFs are not committed. The canonical directory
is `retain_hot`: on 2026-09-01 it was restored as 18 files / 17,307,171 bytes
and verified against every tracked curation receipt.

The accepted encrypted archive authority is bundle group
`output/pdf_study_guides_web/part-001` in these private receipts:

```text
/Users/ylsuen/CF/reports/private/local-files-cloud-first-20260824/cf-historical-archive-v3.private.json
/Users/ylsuen/CF/reports/private/local-files-cloud-first-20260824/cf-historical-archive-v3-state.private.json
```

The encrypted bundle has Drive object ID
`1N-l2NI2HK5v3iXOcMHSgZxJI1_f_93uG`, 13,415,032 ciphertext bytes and SHA-256
`008767930718051a25b7b39da35bda3069f94a6bffb790d5ac4ef3ba884b57cb`.
Restore is deliberately whole-bundle and must target an absent staging root:

```zsh
restore_root=/private/tmp/cf-task-<TASK_ID>/source-restore
test ! -e "$restore_root"
node /Users/ylsuen/CF/scripts/restore_grouped_sensitive_archive.mjs \
  --manifest /Users/ylsuen/CF/reports/private/local-files-cloud-first-20260824/cf-historical-archive-v3.private.json \
  --source-path '/Users/ylsuen/CF/_archive/content/output/pdf_study_guides_web/选必下合集（27届修订版）.pdf' \
  --destination "$restore_root"
diff -qr \
  "$restore_root/Users/ylsuen/CF/_archive/content/output/pdf_study_guides_web" \
  /Users/ylsuen/CF/output/pdf_study_guides_web
YW_STUDY_GUIDE_SOURCE_DIR=/Users/ylsuen/CF/output/pdf_study_guides_web \
  npm run verify:study-guide-sources
```

The restore helper verifies all 18 files and plaintext bytes before success.
Do not delete or replace the retained canonical source merely because the
encrypted archive exists; repeat the full restore/readback gate before any
future disposition change.

Reader media is separately bound by
`site/data/reader-media-receipts.v1.json`: ledger `2026-08-09.1`, 165 objects,
28,066,373 bytes, inventory
`2c7672e88dc8e1bb0ea1e4af84e59ccaf521ded73e774e35c03abd5547f69d03`.

Textbook page images used by native-content and full precontent verification
have a separate durable, path-preserving restore authority. The canonical local
root is:

```text
/Users/ylsuen/textbook_ai_migration/platform/frontend/assets/pages
```

These are non-personal copyrighted build inputs whose archived bytes are the
source authority for verification; the canonical local root is normally absent
and is restored only as a disposable whole-path working copy. The archive and
tracked inventory are retained for rebuild and source rollback; no page-image
fixture belongs in this repository.

The accepted archive receipt is
`/Users/ylsuen/CF/reports/storage_archive_records/2026-08-15-textbook-ai-migration.json`;
the byte authority is the tracked
`/Users/ylsuen/CF/jc-textbook-reader/manifests/page-images.sha256`. The receipt
records 107,108 archived files / 8,571,954,882 bytes, 107,108 checksum matches,
zero differences, the exact 608-directory set and long-term retention. The
verified durable restore is whole-path only; do not invent or document a
selective 693-file restore authority. With the canonical destination absent,
restore and verify it as follows:

```zsh
test ! -e /Users/ylsuen/textbook_ai_migration
/Users/ylsuen/CF/scripts/restore_gdrive_archived_path.sh \
  Users/ylsuen/textbook_ai_migration
rclone check \
  gdrive:Backups/CF-Archive-v1/files/Users/ylsuen/textbook_ai_migration \
  /Users/ylsuen/textbook_ai_migration \
  --checksum --one-way
```

`scripts/build_native_content.mjs` then checks each referenced page against the
tracked SHA-256 inventory before using it. This restore authority was accepted
and read back on 2026-08-15. The 2026-08-20 hardening run used a disposable
693-file subset that matched that inventory; it did not re-read Drive and the
subset is not a retained project resource or release authority.

### Release disposition

This candidate is fail-closed:

- current live `/api/learning/health` is 503 under the old single-manifest
  handshake;
- the clean User Center consumer candidate
  `f1874e5cc2ed39a907f50c2badfb4cfd7aba55f6` is not deployed and is not
  authorized by the installed root release guard;
- production D1 migration 0004 is absent; no production D1 write has occurred;
- teacher/class aggregation is deferred until a versioned, complete and
  session-stable class-authorization source exists;
- the native App repository and `latest-stable` pointer remain unchanged.

Do not deploy the new YW producer, apply migration 0004, claim User Center
sync, or start App import until the User Center consumer has independent review
and release authority. A Web-only preview must carry
`releaseKind=preview-web-only` and exclude `app-content/`.

## 2026-07-30 Web/native shared-content release transaction

The website repository remains the content authority. The independent native
client repository is `/Users/ylsuen/CF/yuwen-native-android`; it must never keep
a hand-edited copy of website content. Both clients consume the same generated,
versioned and content-addressed graph.

Current synchronized source graph:

```text
Books / lessons / posts:       5 / 191 / 1,153
Reader annotations:            2,932 unique / 2,933 references
Reader media:                  165 unique URLs / 167 visible references
Reader media ledger SHA-256:   5487243dd8d14d65dfadc20ed544a999aaa318fc20c291462ea62c69e1eff320
Reader inventory SHA-256:      2c7672e88dc8e1bb0ea1e4af84e59ccaf521ded73e774e35c03abd5547f69d03
Active vocabulary questions:   723 / 77 classical-or-poetry lessons
Eligibility tombstones:        344 / 56 nonclassical lessons
Quality tombstones:            35
Reviewed vocab exceptions:     0
Learning manifest:             yw-7abfb37143d876fd / 901 items
Native semantic digest:        sha256:3e77f0f7ffa5d042a6d06763789858ea89f5194eb4e157e80ddb95f2ac8b5543
Compatible content version:    yw-3e77f0f7ffa5d042a6d06763
Compatible release receipt:    sha256-ab04efc472f2346bccf4f7e7eb77f35ac75456a7a3af98d426b385a74524bb06
Stable pointer SHA-256:        a5ccd441deb7b0111517c9c1ec597b98e16a6dac789bd32bff3daa96960285a7
Manifest SHA-256 / bytes:      a866d2a2b89877a8d511622a3f736481401cb48b0da88fc39c1c50cead7fe1c3 / 110,119
Core SHA-256 / bytes:          6cc5e1205de54012141a779a848939f54bd4be1370f2d81f1c7397ec90cfb823 / 16,517,004
```

The native digest above is approved by the tracked independent audit receipt
after three byte-identical isolated rebuilds. A second three-build audit bound
the exact clean source `fd7a482ac88e6baa0da79d69b2fea88c7b00d195`,
preview deployment `54232d7c-7e6c-4a14-a6b8-d6543efc1134`, publication
time `2026-07-30T06:18:00.123175Z` and disposition
`compatible-and-synced` to the compatible receipt above. The three candidate
trees contained 278 files / 33,143,783 bytes and had the same canonical
inventory aggregate
`7816d7b31aedafd379b13668d58e05099a3c2c458523a3c50c72dd699a9031a8`.
The stable pointer references this exact release. Production publication and
public readback completed as Pages deployment
`20be2885-5494-4b98-a130-af022c1a389b` from source
`e87c697119d7d75d01def58ff781524f73bb3ff9`, with immediate rollback
`ada922c5-62e7-46cc-bcd7-7e97dddcc522`.

The 2026-07-30 custom-domain readback reran
`node scripts/verify_deployed_native_content.mjs https://yw.bdfz.net/` and
verified the exact content version, semantic digest and release receipt above,
all 276 immutable objects, five approved slide PDFs, 70 explicit missing-deck
entries, five representative textbook images and healthy Reading API state.
The synchronized Web release did not apply a D1 migration, mutate D1 data,
enable another Cloudflare paid product, or release a new signed Android binary.

The earlier independent review found two historical immutable App-content
receipts under the old `yw-9897f39b3236f2e351415ebc` release that preserve a
malformed AI Studio state payload. The approved digest above does not approve
those historical bytes. The formal release tree now parses JSON string values
for privacy review, includes only the one release referenced by the reviewed
stable pointer, and excludes every historical release object.

`build_release_site.mjs` now has two explicit, non-interchangeable artifact
kinds:

- formal `formal-stable`: requires `latest-stable.json`, reproduces its release
  receipt, verifies the pointer, manifest and every object by exact path, bytes
  and SHA-256, then includes only that pointer and that one immutable release;
- non-production `preview-web-only`: excludes the entire `app-content/` tree so
  the reviewed Web source can obtain a Pages preview deployment UUID before a
  new stable native release exists.

Every JSON file is parsed and every decoded string is checked with the shared
URL sanitizer and privacy patterns. If an immutable native JSON string would
need sanitization, formal staging fails instead of changing its bytes. The
`yw-release-site-v2` marker records the artifact kind, exact native allowlist
and receipt, and excluded historical prefixes; staging verification recomputes
the artifact aggregate and rejects any candidate or historical native path.

```zsh
# Web-only, non-production preview artifact
npm run prepare:preview-artifact

# Formal production artifact
npm run build:release-site
npm run check:release-site
```

Never deploy a `preview-web-only` marker to the production branch. Formal
`release:check` still requires native deploy synchronization and
`formal-stable`; the preview mode does not relax or move `latest-stable`.
The current formal artifact passed with 852 files, 278 exact App-content paths,
zero candidate paths, zero historical release paths and aggregate
`c79cad29e7ca32f2fc11391f7c3e8029f7d1c279eef5857efbfdbef90f9740f1`.

The previously documented `sha256-041b…` blocked receipt was a provenance
error: no corresponding pointer or release tree exists. It is forbidden as a
release, import or rollback anchor.

Vocabulary eligibility is sourced only from
`site/data/vocab-eligibility.json`. Nonclassical lessons do not fetch or show a
vocabulary stage. Existing D1/User Center attempts and evaluation history are
append-only and remain untouched even when a source item becomes tombstoned.

Reader annotation labels are canonicalized by first occurrence. Web and App
must never render source reuse labels such as `[3:1]` or BBCode color tokens.
The main text projection contains only the primary text and its annotations;
supplementary posts, resource links and images render only in the separate
materials section. Anonymous Web users get the existing User Center login
route with `returnTo`; this project must not add a local account flow.

The release transaction is fail-closed:

1. commit and deploy the reviewed Web source while the old App
   `latest-stable` pointer remains unchanged;
2. generate the App payload from that exact clean Git revision and record the
   Web deployment ID, schema, stable IDs and semantic digest;
3. publish and publicly read back immutable content objects first;
4. record exactly one App disposition:
   `compatible-and-synced`, `compatible-no-client-release`, or `blocked`;
5. move `latest-stable` last only when all Web/App tests and receipts pass.

Unknown schema, mismatched hashes, dirty generated output, missing media
receipts, an unreviewed audit receipt, or an incomplete App disposition blocks
the pointer move. The clean-source, deployment, publication, public-readback
and `compatible-and-synced` gates were satisfied for the exact production
release recorded above. Every future change must satisfy them again; a prior
receipt never waives a current gate. A Web content release may be compatible
without a new APK, but it may never omit the App disposition.

## 2026-07-28 completion eligibility and anti-farming (historical release)

Production deployment `33725793-42fa-437e-ab6d-bc712549e633` keeps every
authenticated YW attempt in the source-owned ledger and makes the Worker the
only authority for scoring eligibility. AI performance is eligible only when
the server result has `score >= 60` and correctness `passed`; vocabulary is
eligible only when the source-owned verdict is `mastered`. Evaluation remains
`self_report + scoringRole=none`.

Failed and learning attempts are still synchronized to User Center as
`ineligible` process evidence. They therefore remain visible for audit without
entering the Student Growth denominator. The browser cannot submit score,
correctness, attempt count, resource version, scoring role or eligibility.

The Worker accepts at most eight scoring submissions per authenticated
user/resource in a ten-minute window; the ninth returns `429`. An exact
client-mutation replay returns the stored evaluation without another APIS or
vocabulary write. Reusing that mutation id with another resource returns `409`.
These checks are source-side and require no D1 schema change.

Release acceptance:

```text
Production:             33725793-42fa-437e-ab6d-bc712549e633
Immediate rollback:     8c3cb13e-a954-4f79-a342-f072b0a950b4
Source contract:        8 / 8
Local Pages + D1 path:  37 / 37
Learning manifest:      8 / 8
Artifact files:         850
Artifact aggregate:     acb2daaadc5cfe358f6ccbc94798a68be5812ab31519f867c02f75be93fca491
```

No migration, student-row rewrite, synthetic attempt or completion backfill
was performed. Roll back the Pages artifact only; preserve the additive D1
tables and all later student history.

## 2026-07-26 learning-evidence source adapter (historical)

YW is the first source under the cross-site contract:

```text
/Users/ylsuen/CF/runbooks/bdfz_learning_evidence_integration_standard.md
/Users/ylsuen/CF/runbooks/student_growth_system_v3_2_0.md
```

Source-owned components:

- migration `0003_learning_evidence_loop_v1.sql`;
- raw ledger `learning_interactions`;
- evaluation table `learning_evaluations`;
- reliable outbox `evidence_outbox`;
- event registry `site/data/interaction-definitions.json`;
- named identity binding `USER_CENTER_EVIDENCE` →
  `bdfz-user-center#YuwenEvidenceIdentity`;
- dedicated producer `LEARNING_EVIDENCE_QUEUE` →
  `bdfz-learning-evidence-yw-v2`.

The browser may submit a lesson/resource key, interaction key, selected option
or raw input and client mutation id. It may not submit User Center ID, trusted
score, correctness, attempt number, manifest/registry version, scoring role or
A+ eligibility. Raw answers stay in YW D1; User Center receives only the
privacy-minimized projection. Future YW events must be registered on both sides
and unknown events fail closed.

The `evaluation` interaction is a `self_report` with `scoringRole=none`.
It remains visible in the process dossier but cannot add a dimension score or
satisfy an A+ gate. `npm run test:evidence-contract` constructs the real YW
envelope, sends it through a Queue-producer mock, and validates it with the
current User Center consumer registry from the sibling canonical source.

Cloudflare Queue producer success proves only that a message was enqueued. The
source outbox therefore records `enqueued`, not `delivered`; historical
`delivered` rows are preserved and are not rewritten. The current one-way Queue
has no consumer receipt channel. Consumer policy rejection remains visible in
User Center's sanitized `learning_evidence_rejected` log, so a future
per-message receipt requires a separately versioned receipt Queue or RPC
contract on both systems.

## 1. Scope and ownership

`yuwen-course` is a leaf project. It owns its Pages frontend, Pages Worker, generated lesson/taxonomy/vocabulary data, and D1 `yuwen-reading-db`. It consumes shared services but does not own their contracts.

Source and targets:

| Item | Canonical value |
|---|---|
| Local source | `/Users/ylsuen/CF/yuwen-course` |
| Git remote / branch | `https://github.com/ieduer/yuwen-course.git` / `main` |
| Pages project / host | `yuwen-course` / `https://yw.bdfz.net/` |
| Artifact | `site/` |
| Worker | `site/_worker.js` |
| D1 | `yuwen-reading-db` / `READING_DB` |
| Preview D1 | `yuwen-reading-db-preview` / `READING_DB` (`39ed36d9-b3f3-40fd-933a-9a68a4066302`) |
| User Center key | `yw` |
| Data class | `student_owned` |
| Verification | `docs/VERIFICATION.md` |

Do not modify or deploy `bdfz-user-center`, `apis`, `bdfz-nav`, `img`, `qunxian`, `jc-textbook-reader`, `chat`, `pulse`, or `bdfz-companion` as an implicit part of a YW release. A shared dependency held by another agent remains read-only.

## 2. Architecture and data ownership

```text
Browser / Companion legacy WebView
  -> Pages static artifact (site/)
  -> Pages Worker (site/_worker.js)
       -> D1 yuwen-reading-db: reading submissions and vocab attempts
       -> my.bdfz.net named RPC: immutable user ID with source key fixed to yw
       -> source-specific Queue: privacy-minimized process-evidence projection
       -> apis.bdfz.net: AI dialogue and authoring gateway
       -> GitHub Issues: read-only legacy lesson discussion lookup (POST retired)

Static/UI dependencies
  -> qx.bdfz.net: author portraits and figure dossiers
  -> jc.bdfz.net and img.rdfzer.com: textbook pages and source verification
  -> chat.bdfz.net: embedded public class chat
  -> nav.bdfz.net and img.bdfz.net: shared navigation and favicon/assets

Operational consumers
  <- my.bdfz.net: legacy progress readback + trusted process dossier/A+ gate
  <- pulse.bdfz.net: host coverage and availability reporting
  <- bdfz-companion: trusted WebView entry

Native YW App (independent repository)
  -> immutable content objects generated from this repository
  -> latest-stable pointer moved only after Web/App contract verification
  -> native offline store + idempotent User Center outbox
```

Non-regenerable data: D1 reading submissions, version history, vocabulary attempts, and student-linked evidence. Generated lesson JSON, taxonomy, vocabulary banks, and static assets are reproducible only when their source inputs and scripts are preserved.

Pages preview is deliberately data-isolated. Top-level `wrangler.toml` binds
only `yuwen-reading-db-preview`; `env.production` alone binds the production
D1, `bdfz-user-center#YuwenEvidenceIdentity`, and
`bdfz-learning-evidence-yw-v2`. Primary-project preview therefore cannot
authenticate or emit student evidence and must return 401/503 on those routes.
The separately governed `wrangler.precheck.toml` is valid only for the fresh
`yuwen-course-foundation-precheck` Direct Upload project described above.
On 2026-08-09 all 12 preview deployments created before this split were
superseded and deleted.
Ten deleted hash hosts return 404. Two deleted hosts whose Cloudflare edge
routes continued serving the old Worker are isolated by exact-host Access app
`5d768360-2dd8-458d-a743-182c9ced3b22` and deny policy
`eaa5cef6-e21f-4182-b9ce-15d000136fee`; the application does not cover new
previews or `yw.bdfz.net`. Remove that quarantine only after two privacy-bounded
probe rounds at least 60 seconds apart show no old Worker on every resolved
edge address.

## 3. Dependency map and contract probes

| Dependency | Contract used by YW | Safe probe | Release impact |
|---|---|---|---|
| `my.bdfz.net` | `site-auth.js`, `bdfz_uc_session`, `/api/me`, central progress/events | `GET /site-auth.js`; anonymous session/API boundary; authenticated canary only when task-authorized | Session/evidence changes require fleet and Companion regression |
| `apis.bdfz.net` | HTTPS gateway; `data.answer`; project/task/thinking headers | Existing YW AI contract test with allowed Origin | Gateway contract change is hub-level; YW must not patch it locally |
| `nav.bdfz.net` | shared navigation | `GET /sites.json` and widget asset | Widget schema changes fan out fleet-wide |
| `img.bdfz.net` | favicon/shared assets | `HEAD /20250503004.webp` | Never overwrite shared keys |
| `qx.bdfz.net` | `/img/figures/<id>.webp`, figure deep links | image HTTP/MIME/dimensions and representative deep link | Portrait ID/crop changes must be audited on every affected lesson |
| `jc.bdfz.net` / `img.rdfzer.com` | textbook viewer and source pages | referenced page/image sample | Source pages are verification aids, not author portraits |
| `chat.bdfz.net` | embedded public lobby | root/iframe reachability | Do not create a separate auth policy from YW |
| `pulse.bdfz.net` | host operational coverage | `/api/meta`, `/api/range` host record | YW deploy is incomplete if coverage silently disappears |
| `bdfz-companion` | trusted WebView entry | source allowlist check; real device only for session/API contract changes | Leaf-only content/UI changes normally need URL smoke, not an App rebuild |

Same-source clone family: none. YW shares concepts and assets with `jc-atlas`, QX, and reader sites, but is not a copy-templated member whose source should be bulk synchronized.

## 4. Configuration and secrets

Production bindings and variable names are listed in the README. Values stay in Cloudflare or `/Users/ylsuen/.secrets.env`; never print them into reports or artifacts.

Forbidden configuration:

- any leaf `GEMINI_API_KEY`, `GOOGLE_API_KEY`, `OPENAI_API_KEY`, or new project key pool;
- production `READING_TEST_SLUG`;
- browser-visible session, GitHub, CText, or API credentials;
- D1 schema changes without a migration and pre-change export.

## 5. Unified release workflow

### 5.1 Ownership and preflight

```zsh
cd /Users/ylsuen/CF/yuwen-course
pwd
git status --short --branch
git remote -v
git rev-parse HEAD
git ls-remote --heads origin main

set -a
source /Users/ylsuen/.secrets.env
set +a
./node_modules/.bin/wrangler whoami
./node_modules/.bin/wrangler pages deployment list \
  --project-name yuwen-course --environment production --json
```

Record the active Pages deployment and confirm no overlapping agent owns the repo, Pages project, D1, or a touched shared dependency.

### 5.2 Backup

- Copy every task-owned dirty file to `output/backups/<TASK_ID>/` and record SHA-256.
- For a substantial Worker, migration, or student-data change, export D1 with restrictive permissions:

```zsh
umask 077
./node_modules/.bin/wrangler d1 export yuwen-reading-db --remote \
  --output "backups/yuwen-reading-$(date -u +%Y%m%dT%H%M%SZ).sql"
```

Do not inspect or commit raw student rows. Static-only releases may record `no D1 write` instead of exporting when the verified artifact cannot mutate schema/data.

### 5.3 Local gates

```zsh
npm ci
PATH=/Users/ylsuen/.nvm/versions/node/v24.18.0/bin:$PATH npm run precontent:check
YW_STUDY_GUIDE_SOURCE_DIR=/Users/ylsuen/CF/output/pdf_study_guides_web \
  PATH=/Users/ylsuen/.nvm/versions/node/v24.18.0/bin:/opt/homebrew/bin:$PATH \
  npm run verify:study-guide-sources
PATH=/Users/ylsuen/.nvm/versions/node/v24.18.0/bin:$PATH npm run qa:web-polish
git diff --check
```

The current Web-only release deliberately does not run `release:check`: that
paired command includes the paused App synchronization gate. It must remain
fail-closed until App follow-up resumes; do not rewrite it as a Web pass.

Run a staged secret scan before commit or push. Generated cache, `output/`, `.claude/`, Playwright profiles, local D1 state, backups, and secrets are not source artifacts.
`site/data/cache/` is also excluded from formal release staging. Clean external
checkouts therefore verify every shipped index without hydrating that ignored
developer-only cache; a local cache, when present, receives the additional
removed-lesson regression check.

Reader media maintenance is deliberately explicit and never hidden inside an
ordinary build:

```zsh
node scripts/build_reader_documents.mjs \
  --stage-media-inventory <EMPTY_STAGING_DIRECTORY>
node scripts/collect_reader_media_receipts.mjs \
  --reader-documents-dir <EMPTY_STAGING_DIRECTORY>
npm run build:reader-documents
npm run verify:reader-media
npm run test:reader-media
```

The first command only creates a non-canonical inventory stage and records
`networkUsed:false`. The collector is the sole networked step. Review the
receipt/anomaly diff before rebuilding canonical documents. Ordinary
`build:reader-documents`, `precontent:check`, and release builds must not fetch
the network.

### 5.4 Preview

Deploy the exact checksum-fixed preview-kind `.release/site` artifact to a
non-production branch. Never deploy the raw `site/` source tree. The preview
branch must differ from `main`, and post-deploy readback must prove the
production canonical deployment ID did not move.

Verify on the preview URL:

- manifest/taxonomy/vocabulary counts and removed-record absence;
- all 191 reader documents, annotation projection and resource-link policy;
- all visible images joined to the reviewed media receipt ledger by exact URL,
  bytes, SHA-256, MIME and dimensions;
- 723 active vocabulary questions only in 77 classical/poetry lessons, 344
  eligibility tombstones, 35 retained quality tombstones, zero exceptions and
  absence of every tombstoned ID from the active set;
- Web/App schema, stable-ID, semantic-digest and fixture equality;
- reading health plus anonymous `401` boundaries;
- APIS, QX portrait, textbook-page, User Center SDK, and Pulse contracts;
- desktop and 390 px mobile layout, accessibility, navigation, loading/error states, dark mode, animation, and console/network cleanliness;
- vocabulary wrong/retry, same-lesson automatic next, final-question stop,
  lesson-switch race cancellation and persistence;
- canonical continuous annotations with no BBCode/raw reuse labels; main text,
  supplementary materials and resource/image actions remain separate;
- anonymous login CTA routes through `my.bdfz.net/?returnTo=...`;
- D1 write/read canary only when explicitly authorized and isolated.

### 5.5 Production

For the current foundation release, keep the App pointer disposition explicit.
From a fully committed tree with empty `git status --porcelain`, build and check
the `formal-stable` `.release/site` tree and its artifact manifest. This
checkout must stop there: `package.json` has no production deploy or rollback
entrypoint. The separately reviewed external UC+YW executor is the only path
that may consume that exact staged artifact and mutate Pages, D1, Queues or
traffic. Do not deploy raw `site/` or a `preview-web-only` marker.

The foundation artifact must preserve the current production and Android
pointer byte-for-byte: SHA-256
`a5ccd441deb7b0111517c9c1ec597b98e16a6dac789bd32bff3daa96960285a7`,
content version `yw-3e77f0f7ffa5d042a6d06763`. The executor reads it before
and after the Pages transaction. The prior `yw-82a4...` candidate receipt is
stale relative to current native inputs and is not a release authority. Do not
move the pointer until a later clean native-content build, public immutable
object readback, App staged/active checks and physical-device acceptance pass.

The paired Web/App procedure below applies only when App follow-up resumes:
publish immutable content objects before moving the App pointer, then hand the
exact checksum-fixed Web artifact to the external executor for deployment.

```zsh
PATH=/Users/ylsuen/.nvm/versions/node/v24.18.0/bin:$PATH npm run build:release-site
PATH=/Users/ylsuen/.nvm/versions/node/v24.18.0/bin:$PATH npm run check:release-site
PATH=/Users/ylsuen/.nvm/versions/node/v24.18.0/bin:$PATH npm run build:artifact-manifest
PATH=/Users/ylsuen/.nvm/versions/node/v24.18.0/bin:$PATH npm run check:artifact-manifest
```

Record Git commit/tag, staged-file set, artifact checksum manifest, Pages deployment ID/URL, D1 migration/export state, previous verified deployment, and exact live verification result. The displayed Pages commit hash is not accepted as source proof for a direct upload.

Native APK release is a separate gate. The same byte-identical signed artifact
must pass upgrade and persistence acceptance on one selected registered phone:
Phone A `c5467d2b` or Phone B `6393cccf`, as specified in
`/Users/ylsuen/CF/runbooks/yw_native_app_operations.md`. On that same phone,
run the reversible expanded-layout gate and record App-observed
`AdaptiveWidth.Expanded`, `maxWidth >= 840dp`, effective smallest width,
explicit 200% font, portrait and landscape, then restore and read back the
exact size, density, rotation, font, proxy and keep-awake baseline item by
item. The second phone is supplemental, a separate physical tablet is not a
current blocker, and emulators or device clouds cannot replace the selected
phone.

## 6. Monitoring and post-deploy validation

Immediately verify root, immutable assets, manifest, taxonomy, vocabulary index, reading health, anonymous boundaries, all upstream probes, and the critical browser flow. Confirm YW remains present in Pulse `/api/meta` and `/api/range` with its reviewed monitoring source.

Review error/status evidence after 10 minutes, then at 1 hour and 24 hours. Do not equate request count with unique users. Never include raw cookies, student submissions, answers, or session identifiers in evidence.

## 7. Rollback and recovery

Pages rollback is one of:

1. promote the recorded previous verified deployment in Cloudflare Dashboard and confirm the custom-domain alias moved;
2. redeploy the checksum-verified previous artifact;
3. revert the release commit and rebuild/redeploy through the same gates.

Never delete the failed deployment as rollback evidence. Never use `git reset --hard`, broad checkout, `git clean`, or DROP TABLE. Static rollback does not roll back D1; preserve newer D1 rows unless an independently approved, row-scoped recovery plan exists.

After rollback, rerun `docs/VERIFICATION.md` health, contract, dependency, browser, and data-integrity gates.

## 8. Troubleshooting

| Symptom | First checks | Likely boundary |
|---|---|---|
| Live differs from GitHub | compare live asset SHA-256 with `site/`; inspect Pages deployment and direct-upload ownership | unreproducible artifact/source drift |
| `9109` from Wrangler | reload canonical secrets without printing; run `wrangler whoami` and read-only list | local Cloudflare authentication |
| Root works but lesson is missing | manifest block + flat list, lesson JSON, taxonomy, search/recommendation indexes, cache index | generated-data consistency |
| Web and App show different lesson content | compare clean source revision, App disposition, reader/native semantic digests and `latest-stable` object | pointer moved before joint verification or stale generated copy |
| Reader image is missing in App | exact URL lookup in `reader-media-receipts.v1.json`, receipt anomaly ledger, bytes/SHA/MIME/dimensions | media receipt absent or URL changed without recollection |
| Removed vocabulary question reappears | disposition source-item SHA, tombstone ID, active index and generated lesson file | generator bypassed reviewed dispositions or reused a tombstoned ID |
| Reading APIs return `503` | binding readback, D1 health/schema/migrations; verify production lacks test seam | Pages/D1 config |
| Anonymous data leak | stop release; verify server-side User Center session check and `401` tests | auth boundary |
| AI errors | YW request headers/Origin, `data.answer`, allowed APIS health test | shared APIS contract; do not add a leaf key |
| Portrait wrong/cropped | taxonomy author/representative ID, QX provenance, image dimensions, `object-position`, 390 px screenshot | content/asset mapping |
| Pulse missing YW | registry source and live `/api/meta`/`/api/range` | monitoring coverage, not product registration |

## 9. Documentation closeout

Every material release updates:

- `docs/VERIFICATION.md` counts, last verifier/date, current deployment, rollback anchor;
- this manual when architecture, config, dependencies, deploy or recovery changes;
- `/Users/ylsuen/CF/reports/cloudflare_business_audit_2026-05-23.md` and its association index when ownership/resource relationships change;
- `/Users/ylsuen/CF/reports/agent_action_log.jsonl` with change, verify, and closeout rows.
- A bounded pre-activation transport canary is the only exception to the
  scoring-year admission rule. It uses the normal authenticated interactions
  route and real server time, accepts only `lessonOpened` with
  `lessonPhase=release_canary`, `trace / none / non_scoring` and null numeric
  results, and is valid only from `2026-08-11T16:00:00.000Z` through
  `2026-08-31T15:59:59.999Z`. It must produce zero credit, score-snapshot and F
  deltas. Never accept client-provided occurrence time or academic year, and
  never extend or replay this window after Beijing 2026-09-01 00:00.

## 2026-09-29 mobile question readability candidate

Study-guide headings retain source newlines (including the 11 multiline prompts),
with wrapping and 44px mobile lookup/submit/retry targets. Only styles and the
stylesheet cache key change. Lesson1476 remains「壹是」as printed on textbook
page46. No question, assessment, student-data, API or native-content change.
Use the existing compatible-no-client-release transaction and retain the accepted
App pointer/objects byte-for-byte. Baseline Pages6a3d5d0c/sourcee79fdd5;
release evidence and rollback: workspace
`reports/operations/yw-text-mobile-20260929/REPORT.md`. Candidate until live acceptance.

The existing Web polish fixture now includes the canonical text version and digest,
so the current source-authority check can validate its synthetic submitted state.

## Offline full-language calibration inspection (2026-10-17 local candidate)

`scripts/dialogue_calibration_import.mjs inspect READBACKS_JSON EXECUTION_PINS_JSON EXACT_NEW_REPORT_JSON`
reads the existing isolated runtime readbacks and an exact copy of the reviewed execution pins.
Execution pins use the existing sourceCommit, artifactSha256, activationDigest, apisVersion,
ownerRef, priorReceiptSetDigest, readyAt, hardExpiry and stored budget fields; they are comparison
inputs, not a new authorization mechanism. Obtain them from the real approved publisher and
execution evidence. Local hashes cannot establish the authenticity of that evidence.

The command requires all235 distinct cases, verifies raw receipt hashes and source/prompt pins,
reconciles stored usage/cost against the fixed budget, reruns the original verdict checks, and
checks all189 sources. Output includes a deterministic proposed diff for all78 language items
and their resulting curriculum versions/digests. Raw replies are never printed to shell logs;
the original private readbacks remain required for semantic review. Output is created once,
never overwrites an existing file, and does not change source data or grant permission.

Every case still needs the original author-fidelity and teaching-quality review by suen or an
explicitly designated reviewer. Apply only the subsequently reviewed exact source diff through
the existing workflow. The `stage` action requires an additional SEMANTIC_REVIEWS_JSON input and creates a new directory outside the
source repository: private `scripts/dialogue-calibration-overlay.json`, changed curriculum
files, and the complete version-adjusted index. The report remains source evidence; stage and build now require235 individually accepted review notes, bound to each exact receipt and readback. Missing, duplicate, pending, rejected or mismatched reviews stop before accepted curriculum is materialized. Each review records source grounding, independent learner evidence, author fidelity and teaching quality. The reviewer is suen or an explicitly designated reviewer with the actual human designation reference. A filled field cannot authenticate that provenance; the existing exact-source approval must verify it. No current real report or accepted data is supplied by
this implementation. Never copy synthetic test output into a release source.

After real case review and exact-source approval, copy the reviewed staged set together in
the ordinary source workflow. `build_dialogue_curriculum.mjs` reads that optional private
report and reproduces only the pinned status/version changes plus the catalog version.
Absence preserves the ordinary189 output; drift, missing cases, changed receipts, unsupported
fields or mismatched source digests fail before generated data is written. The report is
excluded from public release output. It is source data, not an authorization or activation
schema. Original scoring, source material and item versions are unchanged.

Run the focused tests serially with `YW_OVERLAY_TEST_ROOT` pointing to an existing empty
owned scratch directory registered in the task manifest. The staged-build test temporarily
applies synthetic data only in the owned candidate, checks generation and the real release
build, then restores every file and removes its exact stage/build in `finally`. Do not run
other source writers or readers concurrently with this test. The test confirms that the
compiled private235-case packet is identical to the frozen source packet.
Keep consumed packets and their prompt/source pins immutable; final overlay source and artifact
must be bound separately. Do not regenerate a consumed packet to match new accepted statuses.

## Renewed E2E and registered isolated publisher candidate (2026-10-17)

Local source only; no registration, activation, provider call or production release is implied.
Use `scripts/dialogue_e2e_renewal.mjs plan REVIEWED_REPORT` after the reviewed overlay is
in the exact source. It reconstitutes and checks all189 immutable bases, accepts only the
reviewed status/version changes and binds the three original authored fixtures to those
versions without changing their answers. `execute REVIEWED_REPORT EXACT_CONFIG ARTIFACT_MANIFEST`
requires the real existing activation readback, original calibration pins and final
source/artifact/deployment evidence. It rereads all235 receipts before the ordinary route.
The fixed new operation permits120 logical calls /360 provider attempts total; the original
six-hour window and cost reservation persist. HTTP ceiling6500 includes all driver traffic,
with durable intent records before sends. No uncertain mutation is automatically retried.
Existing journal, source history or earlier operation consumption cannot be reset. The old
`dialogue_e2e.mjs execute` always stops; its historical journal is read-only.

`publish_dialogue_isolated.mjs --execute-once EXACT_RECEIPT` is the local implementation
candidate for the existing managed_manual staged channel, schema_version1. It requires a
new exact reviewed receipt and its registered publisher digest; current consumed/expired
channels remain terminal. The canonical registry is not changed during preparation.
Only existing yuwen-course-dialogue-acceptance / yw-acceptance.bdfz.net / isolated D1
c45988a6-9094-4306-bcce-98704b3989e3 and owner553 are supported. No resource creation,
production D1, queue or APIS write is possible through its transport allowlist.

The receipt follows existing fields source_commit/source_ref, target, base_deployment,
base_config_digest, artifact_root/artifact_files, tests and preview evidence. Its isolated
payload binds exact configuration, packed_worker_path/sha256, APIS accepted source/version,
settings/deployments/cron digests and ownership evidence, formal baseline, and the exact
reviewed calibration_overlay path/hash when final source differs from calibration source.
No new authorization schema or identity was introduced. Source/remote/artifact/config
checks and the existing registry lock surround consumption and the only deployment POST.
Bounded API requests are160, input400MiB, response32MiB, fifteen minutes and zero retries;
these are proposed maximums requiring inclusion in the unified approval. Registry receipt
lease is at most one hour. Exact pending handles get at most three status reads; a failed
or uncertain write ends the invocation. The result remains isolated acceptance pending,
never formal accepted. Production uses its unchanged registered publisher and real gates.

Artifact helpers `inventory` and `packWorker` prepare exact immutable bytes locally.
Every Worker module stays under the reserved directory and outside the asset upload map;
packing includes exact activation metadata, headers, redirects and routes. Configuration,
source, APIS accepted baseline and cron are reread before deployment and afterward. Any
new APIS accepted maintenance source supersedes older baselines; remote APIS work remains
Claude-owned. Do not remove its cron, ledger classes, migration or forward records.

Synthetic test receipts/review notes and packing configurations are never release evidence.
True case review, same-account history, source-to-central-to-My, applicable native disposition,
exact final platform compile/execute and public Status readback remain release gates. The
accepted compile/execute substitution replaces unavailable compressed bytes; no reupload
just to obtain compressed-size telemetry. The full transaction is in the current linked
TRANSACTION.md; it is not approved by this source commit.

<!-- merged from accepted formal 1f345fbd (paired maintenance); candidate text above remains current -->
## 2026-10-17 PDT — Approved YW caller-pair maintenance candidate (not deployed)

Owner approved the minimal paired-unlock transaction; APIS remains Claude-owned.
This source starts from the accepted textbook baseline175f8ae, not the189-dialogue
candidate. `YW_RELEASE_READ_ONLY=true` rejects new unsafe methods and the
side-effect GET routes `/api/learning/health` and `/api/preview` before dependency
access. Ordinary reading remains available; already admitted requests are not
cancelled. Keep the flag absent/false outside the approved maintenance window.

Before enabling it, prepare the exact release and rollback, disable the existing
scheduler's `YW_BACKGROUND_EVALUATION_ENABLED` through its registered control,
and establish the bounded quiescence evidence from the approved transaction.
The machine execution route is blocked before nonce consumption or a provider
call. Do not mistake a zero pending backlog for proof that every in-flight
foreground request has finished, or invoke the outbox-draining health route to
obtain quiescence evidence. If that proof is unavailable, do not switch secrets.

The temporary `GET /api/internal/caller-identity` check requires maintenance,
`YW_DIALOGUE_ACCEPTANCE_USER_ID=553`, a valid expiry no more than10minutes ahead,
`X-YW-Caller-Check:1`, the normal same-origin session, and fresh User Center RPC
identity553. It does not use the ordinary identity cache, reconcile a student,
read/write YW D1, or call a model. It sends exactly one identity request through
APIS Service Binding using the server-only caller. The response is bounded to
2048bytes/5seconds, sanitized and private/no-store; any mismatch is terminal,
with no automatic retry. The check is unavailable outside that window.

Claude owns the single new digest candidate and APIS promotion. Codex installs
the same approved securely-held value in formalproduction and isolatedprod/preview
only after both sides are READY. Never roll APIS back to the old digest after
formalYW receives the new secret. For an application rollback, rebind the new
accepted secret to the latest pre-switch accepted artifact/config and verify;
preserve forward D1/Queue/central/history. Do not assume Pages rollback preserves
the correct secret. Restore the scheduler only after pairing and admission are
verified. No config flags, secret, scheduler or live resource changed in this
local candidate. Exact transaction/evidence:
`/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/TRANSACTION.md`.

## 2026-10-20 — 本帳戶全部對話紀錄匯出（候選，未發布）

`GET /api/dialogue/v1?lessonId=…&sessions=1` 現在分頁：每頁最多 100 篇（`limit` 可小於 100），回傳 `total`、`pageSize` 與 `older:{updatedAt,id}` 鍵集游標（`before`、`beforeId` 須成對），不再截斷在 400 篇。`GET …&exportAll=1`（每頁最多 5 篇，同一游標）逐篇回傳：session 與課程／來源版本（`curriculumVersion`、`policyVersion`、`revision`）、每一回合的角色（`speaker`：student／author-simulation）、時間、模型、狀態與 `confirmed`、正式作答原件（`formal`）、原判準評閱（`submissions`、`assessments`），並標記未確認回合、串流中斷的部分回覆（`partialReply`，label `incomplete_unconfirmed_stream`）、未送出草稿（`unsentDrafts`）與超過 `lessonLifetime×2` 回合的 `incomplete:'transcript_requires_review'`。兩個端點只回傳登入帳戶自己的 session（`scope:'own-sessions-only'`，`ownerRef` 供前端核對帳戶切換）。前端「資料與紀錄 → 我的全部對話」新增「匯出本帳戶全部對話紀錄」，逐頁讀回後由 `site/assets/dialogue-export.js` 合併成 `yw-dialogue-account-export-v1` JSON 下載，`incompleteSessions` 列出含未確認內容的篇目；清單讀取改為跟隨游標。測試：`scripts/test_dialogue_account_export.mjs`、`scripts/test_dialogue_export_merge.mjs`，並通過 `test_static_asset_cache_authority`、`test_dialogue_frontend`、`test_dialogue_pilot`。發布須另行登記 Pages 交易（來源分支 `claude/yw-account-export-20261020`）。
