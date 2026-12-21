> 現況 2026-12-21 08:09:49 UTC · 語文課 Web 正式來源 f003a37a6d3fef467edcaacca0a84dd98b1fd8d0，Pages 4cffe517-212f-49fc-9ec7-53b14addce52。保留對話首頁、原課文、三語選單及原生內容，修復目錄滑動停滯。使用 BASE_URL=https://yw.bdfz.net npm run test:mobile-atlas，測試明確走 ?view=legacy。正式 16/16，手機 390×844 和 iPad 1024×768 模擬均滑到末篇並另驗點選篇目，七入口三語通過。未用實體裝置。回退 9403712e-a456-45ea-aa48-a248151bab41，保留所有資料。下方舊版本為歷史。[驗收](/Users/ylsuen/CF/reports/operations/language-followup-1221/REPORT.md) · [公告](https://status.bdfz.net/?update=20261221-yw-atlas-scroll&revision=1#updates)

> 2026-12-20 05:32 UTC · 語文課 Pages r50 d24f3ae / 6dedad12，按完整輪次保留最多六組歷史，示範登入四輪通過。回退 Pages d492dd1a。資料庫、排程、App 和模型配置未變。 [驗收紀錄](/Users/ylsuen/CF/_meta/reports/operations/dialog-check-20261220/REPORT.md)。下方同項舊狀態留作歷史。

> Current YW 2026-11-20 (**D1 migration 0014 accepted**, database only: source `4a6b613` on `main` (one additive partial index and its tests); no Pages or scheduler release, Pages stays r49 `d492dd1a`, scheduler stays `222dca64`; effective 01:54:25Z; rollback is `DROP INDEX IF EXISTS idx_evidence_outbox_reconcile_due` plus deleting its `d1_migrations` row, no data change; Status `20261120-yw-database-index-maintenance`; owner 2026-11-20 「Apply now」, with the pre-write Time Travel bookmark as the restore anchor by owner decision instead of an export, because an export blocks the live database). `idx_evidence_outbox_reconcile_due` serves the unchanged receipt-reconciliation statement: an idle pass reads 2 rows instead of 6,159, and the database went from 6,174 to 17 rows read a minute; minute alarm, cron watchdog and health RPC are unchanged. Not yet observed: the first new evidence row after the change. Registry data target `yw-reading-db-data` now lists 0001-0014. Report `/Users/ylsuen/CF/_meta/reports/operations/yw-outbox-reconcile-index-20261120/`. The scheduler source `f06c022a` is still not in `main`: reconcile it before any scheduler release.

> Current YW 2026-11-18 (**r49 accepted**, server side only: source `488d057` (code `1af5b39` + artifact manifest + one test), Pages deployment `d492dd1a`, effective 09:16:29Z; rollback to r48 `9a318d31`; Status `20261118-yw-dialogue-fallback`; owner 2026-11-18 「後備模型不要使用gemini-3.6-flash檢索最新Gemini內適合的模型，我加入一個付費api到cloudflare作為兜底」「同意付費 Gemini 兜底用 gemini-4-hydrogen、每月上限 US$10」). Dialogue policy v8 (`yw-claude-primary-paid-gemini-20261118-v8`): fallback model `gemini-4-hydrogen`, a fallback attempt priced at US$1.50 / US$7.50 per million tokens; a dispatch asks the gateway for Claude and one fallback attempt, so a failed Claude attempt is answered by the fallback in the same call (the gateway serves it from the paid Gemini key first, then from the free pool); a learner retry re-dispatches with up to two of the attempts left. Everything else as r48 (no end date, the open pool). No OpenAI tier in the dialogue stream. Not yet observed: a real signed-in turn under v8. Report: `/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-r49-20261118/REPORT.md`.

> Current YW 2026-11-18 (**r48 accepted**, server side only: source `d95642e` (code `ba245c4` + artifact manifest), Pages deployment `9a318d31`, effective 05:28:49Z; rollback to r47 `12d13252`; Status `20261118-yw-dialogue-no-expiry`; owner 2026-11-18 「不要設置額度結束期和對話到期，我會續，兩個額度都是$200每月」). Dialogue policy v7 (`yw-claude-primary-open-pool-20261118-v7`): `validUntil: null` (no price expiry); shared pool `claude-promo-yw-20261021` open (`endsAt: null`, declared US$105 plus US$150 at every UTC month start from 2026-12-01, no pace line, same id and start); fallback model `gemini-3.6-flash` (3.8 is no longer served). The gateway (apis-egress-20261118, 04:49Z) sends Claude requests from its own servers in the western United States, so the refusals since early November are gone. Open: a real signed-in turn under v7 not yet observed; Claude -> OpenAI -> Gemini inside one dialogue call is the next release (one Claude attempt per dispatch for now). Report: `/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-r48-20261118/REPORT.md`.

> Current YW 2026-11-14 (**r47 accepted**: source `890a64e`, Pages deployment `12d13252`, effective 04:42:45Z; rollback to r46 `0073c9c2`; Status `20261114-yw-junior-text`; owner request 2026-11-13). `/junior` shows each entry's text from the sun PDF text layer (`data/junior-reading/`, `scripts/build_junior_reading.py`) above sun's page images (viewer, page PDF, whole-book PDF), notes as senior-style toggles; `/api/junior/dialogue` uses the senior dialogue's sign-in and AI budget, saves turns under `junior:<entry>` and writes no learning evidence (not in My). Removed notices: 「教材原書閱讀，取自 sun.bdfz.net；不計入 My。」 and the `/junior` source block. Open: a real signed-in junior AI turn is not yet observed.

> Current YW 2026-11-14 (**r46 accepted**, server-side prompt only: source `1bca7da`, Pages deployment `0073c9c2`, effective 02:54:19Z; rollback to r45 `a1a3a5a5`; Status `20261114-yw-dialogue-policy`; owner 「Yes, update it」). Dialogue policy v24 drops 「介面已標示這是依作者作品的教學重構」 (the r45 page no longer shows that label); the persona still answers honestly when asked. Artifact differs from r45 only in `_worker.js/dialogue-policy.js`. Report: `/Users/ylsuen/CF/_meta/reports/operations/yw-policy-r46-20261114/REPORT.md`.

> Current YW 2026-11-13 (**r45 accepted**, Web-only: source `44d431b`, Pages deployment `a1a3a5a5`, effective 2026-11-14T02:16:14Z; rollback to r44 `9a9cdb73` by Pages rollback, file hashes in the r44 receipt; Status `20261113-yw-junior-sun`; owner request 2026-11-13). The persona notice 「作者回應依其作品與教材注釋重構，是教學對話，不是作者本人」 is removed from every lesson heading and opening note. New `/junior`: the six sun.bdfz.net 統編 初中語文 volumes (295 contents entries), every page image/PDF from sun; `data/junior-textbook-pages.v1.json` keeps titles and page numbers only; no sign-in, no yw API, not in My, the learning manifest or the App graph. App pointer `yw-46504685` unchanged; the App still addresses senior textbook pages on the legacy img.rdfzer.com set (separate signed App content transaction). Report: `/Users/ylsuen/CF/_meta/reports/operations/yw-junior-sun-20261113/REPORT.md`.

> Current YW 2026-11-04 (**r44 accepted**, App content only: source `2017437`, Pages deployment `9a9cdb73`, effective 07:56:33Z; rollback to r43 `568999e1` (artifact copy `/private/tmp/cf-task-yw-native-app-release-20261104/r43-artifact/site`, digest `be41d33f`); Status `20261104-yw-android-app-189`; owner 「直接發布app到r2即可」「折衷 A」「准，重簽 r44」). `app-content/latest-stable.json` moved from the 2026-07-30 graph `yw-3e77f0f7` to the answer-free App graph `yw-46504685` (r43 content; study-guide answers withheld; 10 corrected vocab keys registered as answer exceptions). Web pages unchanged. App: project `yuwen-native-android` code 6 on img.bdfz.net. Report: `/Users/ylsuen/CF/_meta/reports/operations/yw-native-app-release-20261104/REPORT.md`.

> Current YW 2026-11-04 (**r43 accepted**: source `a307f20`, Pages deployment `568999e1`, effective 06:18:56Z; rollback to r42 `73ebf3f0` (artifact `/private/tmp/cf-task-yw-bankfix-20261104/r42-artifact/site`, digest `590dcab9`); Status `20261104-yw-reader-bold-cleanup`; owner 「修」「准，重簽 r43」). The leaked forum bold marker `**` is removed from 8 lessons' reading text at the reader-document source; every reader document is re-bound to the re-collected media ledger; dialogue pins, the lesson-1498/1711-p1 calibration projection and the 1462 image transcription re-bound with proofs. Learning manifest, User Center and App pointer unchanged.

> Current YW 2026-11-04 (**r42 accepted**: source `c3eab77`, Pages deployment `73ebf3f0`, effective 05:34:55Z; rollback to r41 `972b6381` (artifact rebuilt from `a2d5179`, digest `a1da6a0e`); Status `20261104-yw-question-redesign`; owner 「還沒做的一併做完」「准，重簽 r42」). lesson-1722-p2:v05 (「忧伤以终老」中「以」) redesigned as formal revision batch v2, release `yw-release-83caa75b6f61afb7` (User Center registered first, `f6847c65`); APIS 403 STREAM_NOT_ADMITTED is now `gateway_stream_not_admitted`. App content pointer still 2026-07-30 (installed code-3 Apps require 191 lessons; see `_meta/reports/operations/bank-fix-yw-20261104/APP-CONTENT-PUSH-FINDINGS.md`).

> Current YW 2026-11-04 (**r41 accepted**: source `a2d5179`, Pages deployment `972b6381`, effective 04:08:35Z; rollback to r40 `307566bf`; Status `20261104-yw-vocab-corrections`; owner 「全部核查並解決」「A：發新正式版本」「准，重簽」). 180 vocabulary questions corrected (bank-qa-openai-20261104, reviewed one by one; 10 answer keys) as the append-only formal revision release `yw-release-6ceed2f673344492` (e310 / 5bcdbb stay prior releases; A+ 768/692 unchanged); the User Center registered it first (Worker `c47d1088`, 03:07Z) and admits both identities. Dialogue: sessions frozen before the revision grade against the question they showed and record the prior identity; new sessions treat prior-version evidence as the same canonical unit. Native content audit receipt re-signed to `adaa1a93…`; App content pointer still 2026-07-30 (separate promotion pending owner go). Report `_meta/reports/operations/bank-fix-yw-20261104/REPORT.md`.

> Current YW 2026-11-01 (**r40 accepted**: source `6b8c235`, Pages deployment `307566bf`, effective 05:44Z, accepted 06:31Z; rollback to r39 `05965908`; Status `20261101-yw-study-guide-dialogue`; owner 「做，其他我沒想到但可以優化的一併部署」 on `_meta/reports/operations/yw-study-guide-dialogue-20261031/DESIGN.md`): classical study-guide items (193 in 16 lessons) are read paragraph by paragraph in the dialogue (paragraph guide v2, 通篇 stage) and answered before their answer is shown; `studyGuideAnswers` are recorded by the unchanged original study-guide source (answer key first, otherwise the author's grade under the original rubric lines); an answer written after its reference was shown is not credited in dialogue; `formalStillOpen`, an omitted `assessments` field taken as none, and refused rubric items that say what they need. Every classical lesson can now reach 100 through the dialogue alone. Report `_meta/reports/operations/yw-study-guide-dialogue-20261031/REPORT.md`.

> Current YW 2026-11-01 (**r39 accepted**: source `b379402`, Pages deployment `05965908`, effective 05:00Z; rollback to r38 `c4f6ed41`; Status `20261101-yw-self-rating-correction`; owner 「學生 8改正」): student 8's forced self-rating 100 on lesson-1458 is followed by their last plainly given rating 83 as a new attempt when they next open the lesson; the earlier record stays, named superseded. The five r38 replays are unchanged and also wait for each student's next open.

> Current YW 2026-11-01 (**r38 accepted**: source `0d937fb`, Pages deployment `c4f6ed41`, effective 04:31Z; rollback to r37 `81522fe8`; Status `20261101-yw-self-rating-and-reading-records`; analysis and owner decision 「連補記一起做」 in `_meta/reports/operations/yw-dialogue-scoring-20261031/`): plainly given self-ratings (N／100, 60吧; reason numbers ignored) and reading statements (通讀完, followed by an invitation) are recorded; a refused first-read action no longer discards the reply; score questions reach lessonScore and policy v22 states the reading/self-rating points; attribution notices fold traditional/simplified script; five owner-approved retained parts (63, 61, 41 on lesson-1458; 37 on lesson-1461; 9 on lesson-1462) are recorded once when the student next opens the lesson. Open: classical study-guide items are still never asked in dialogue (classical lessons cap near 81).

> Current YW 2026-10-24 (**r37 accepted**: source `22972af`, Pages deployment `81522fe8`, effective 03:05Z; rollback to r36 `83772795`; Status `20261024-yw-claude-first-self-study` covers r36 and r37; the first 尚友 conclusion was saved through Claude on the test account): a Claude-written 尚友 conclusion is accepted when only its format slips (unverifiable earlier-record ids dropped, first verifiable evidence kept, prose clipped); quotes and evidence rules unchanged.

> Current YW 2026-10-24 (**r36 accepted**: source `8b18d87`, Pages deployment `83772795`; rollback to r35 `d94fdbf8`; owner direction 2026-10-24 "調整為免費池只做Claude完全耗盡後的備用，該結語就給……不要設置任何教師審閱等環節"): one Claude attempt per dispatch (the free pool only when the gateway skips Claude), the 尚友 conclusion without the free-pool-only schema, POLICY v21 with no review outcome, holds and unsettled reviews as optional practice, earlier completions count for 尚友, no teacher wording on the page. Report `_meta/reports/operations/yw-self-study-20261024/REPORT.md`.

> Current YW 2026-10-24 (**r35 accepted**: source `29fd0b6`, Pages deployment `d94fdbf8`, effective 02:14:37Z; rollback to r34 `7fd7e5c9`; Status `20261024-yw-student-side-dialogue`; owner direction 2026-10-24 "從學生視角思考如何提升對話學習體驗，核驗也要確保效度"): POLICY v20 (foreign authors speak Chinese; no bookkeeping talk; first-read marks one per turn), reviews recorded before policy v19 without a calibration hold reopen as unfinished work (`reopenedFromReview`; a fresh word attempt; v19+ reviews keep their meaning), first-read progress on the page, a plain no-reply note, `CLAUDE_JSON_INVALID` retryable, per-turn `output_shape`. Evidence rules, answer keys, credit and configuration unchanged. Report `_meta/reports/operations/yw-student-experience-20261024/REPORT.md`.

> Current YW 2026-10-24 (**r34 accepted**: source `09f3665`, Pages deployment `7fd7e5c9`, effective 01:02:47Z; rollback to r33 `a6f8589f`; Status `20261024-yw-incomplete-answers-keep-going`; owner decision 2026-10-24): an answer that is right so far but incomplete is `needs_practice` with a follow-up (POLICY v19), and `review` is only for uncertain or calibration cases. The word under remediation keeps its original item on offer, so the follow-up option choice is recorded and the word confirmed. Evidence `_meta/reports/operations/yw-resilience-20261023/`.

> Current YW 2026-10-23 (**r33 accepted**: source `3a96eb0`, Pages deployment `a6f8589f`, effective 17:02:46Z; rollback to r32 `643f4fff`; Status `20261023-yw-evidence-quotes-and-word-flow` covers r32 and r33. Open owner decision: the author labels incomplete vocabulary answers `review`, which parks the word for teacher review): a word confirmed by its correct original choice settles its open dialogue question (state `mastered`, `settledBy: original_answer`), so the paragraph guide's next word gets its own question; before, a refused or absent dialogue assessment next to a correct original choice left every later answer bound to the confirmed word (found on the test account in the r32 acceptance; no real student affected). Evidence `_meta/reports/operations/yw-resilience-20261023/`.

> Current YW 2026-10-23 (**r32 accepted**: source `5087b7a`, Pages deployment `643f4fff`, effective 16:43:34Z; rollback to r31 `d829c588`): evidence whose student or passage quote differs from the text only in punctuation or spacing is kept, storing the exact span of the text (`site/dialogue-quote.js`, `yw-quote-span-v1`); paragraphs are named by their opening words (POLICY v18, `focus.opening`). Evidence `_meta/reports/operations/yw-resilience-20261023/`.

> Current YW 2026-10-23 (**r31 accepted**: source `7d18a38`, Pages deployment `d829c588`, effective 16:08:31Z, accepted 16:16:39Z; rollback to r30 `0913aa58` plus `YW_DIALOGUE_BUDGET_JSON` back to v5; Status `20261023-yw-wiser-steadier-dialogue`): author voice as teacher and friend (POLICY v17), cached prompt (APIS c210da8), 6,144-token replies (budget v6), one automatic retry, rejected parts retained privately for later owner-approved correction. Evidence `_meta/reports/operations/yw-resilience-20261023/`.

> Current YW 2026-10-23 (**r30 accepted**: source `b3c2b3e`, Pages deployment `0913aa58`, effective 15:06:16Z, accepted about 15:12Z; rollback to r29 `3249541b`; Status `20261023-yw-classical-paragraph-reading`): classical close reading goes paragraph by paragraph (text-ordered words; the author confirms each word at once in the author's own voice; the page shows an achievement card and paragraph progress). The first-read gate is explained instead of refused grading; the vocabulary track earns per confirmed word (`legacy-track-weights-v2`, full weight unchanged). POLICY v16. Release and acceptance status: `_meta/reports/operations/yw-classical-paragraphs-20261023/`.

> Current YW 2026-10-21 (r16, branch `claude/yw-self-rating-lineage-r16-20261021` on the accepted r15 `7474a56`): the 篇目評價 self-rating of a formal-manifest lesson now carries that manifest item's own release lineage, so the User Center accepts it again (the two quarantines of the test account were a producer lineage mismatch; hub unchanged, self-rating stays non-scoring). Release and acceptance evidence: `_meta/reports/operations/apis-yw-takeover-20261019/releases-20261021/YW-SELF-RATING-LINEAGE-20261021.md`.

> Candidate local YW 2026-10-20 (r6, branch `claude/yw-r6-complete-20261020`): stream timeout 65 s, reconciliation 90 s, root served as 200, budget policy v3 (4,096 tokens / 104,960 µ$ reserve) on the r5 execution contract; not released; depends on gateway candidate `6db8fe5`. Live production remains r3 `3de0bfd` / `59bb64cf` (r5 rolled back 11:18Z).

> Current local YW 2026-10-19: bounded ledger/session prerequisite implemented before registration;32focused checks pass, no runtime delta fromc7c16bf. Exact finite proposal remains unapproved; no new external allowance. Full189 and formal go/no-go remain open. [Proposal](/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/state-aware-proposal-01a152aa/README.md). Prior entries are historical.

> Current local YW 2026-10-19: future-only verified source metadata projection implemented;160focused checks pass, historical and unfinished work preserved. Live transaction remains terminal/rolled back; no new execution authority. Current published pins cannot stand in for a preserved session pin. Full189 incomplete. [Exact local evidence](/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/session-source-projection-01a152aa/REPORT.md). Prior entries below are historical.

## Current 2026-10-19T03:49:55.140405+00:00 — required language prerequisites locally covered; formal NO-GO

All189 checked:9 required language calibrations are projected from21 prior accepted cases;69 supplemental source-evidence items retain their deferred disposition.107 focused tests and16 recovered-receipt tampering checks pass. Historical learner data and selected mode pins remain unchanged. No live calls or release; full189 real complete-mode/cache/central/My/compatibility/formal/Status remain incomplete. [Current manual](/private/tmp/cf-task-yw-full-release-01a14cdd/source/docs/MAINTENANCE_MANUAL.md); [exact source, build and next step](/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/remaining-calibration-01a15214/REPORT.md).

## Historical 2026-10-19T03:39:44.464135+00:00 — calibrated future evidence with frozen history; local only

Exact-source supplementary calibration now reaches new and existing sessions without rewriting curriculum snapshots, old questions, drafts, results or scores.105 focused tests pass. New sampled plan v4 pins the effective runtime projection. Full189 remains incomplete; real model/complete-mode/cache/central/My/compatibility and formal publication remain NO-GO. No live calls or changed budgets. [Current manual](/private/tmp/cf-task-yw-full-release-01a14cdd/source/docs/MAINTENANCE_MANUAL.md); [source/build/continuation evidence](/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/calibration-projection-01a15214/REPORT.md).

## Historical 2026-10-19T03:30:03.934735+00:00 — historical prerequisite verified locally; formal NO-GO

Six prior real cases for three poetry1498 language items pass exact-source offline verification and17 focused tests. The result is an unapplied proposal: current-prompt provider quality, version-safe session propagation, complete-mode/central/My/cache/compatibility/formal acceptance remain open. No live calls or publication; counters and terminal rollback remain unchanged. Full189 and representative-sampling amendment persist. [Current operations summary](/private/tmp/cf-task-yw-full-release-01a14cdd/source/docs/MAINTENANCE_MANUAL.md) and [exact evidence/next step](/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/historical-calibration-01a15214/REPORT.md).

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

Current 2026-10-19T00:37:45.515897+00:00: acceptance authority corrected: docs/dialogue/GO-NO-GO.md no longer imposes historical24/28/207/all189 execution quotas. Full189 scope verified as88+101;188text plus existing owner-approved non-scoring1572 exemption. Current UI/curricula byte-identical to browser-reviewed785b9a9; scoped prior evidence retained, no browser/test rerun.28 requirement dispositions now link current source/runtime/build and remaining real-mode/cache/central/formal gaps: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/acceptance-map-01a1517a/REQUIREMENTS.json. This is documentation-only; counters, budgets, source data and production unchanged. No new live authority; full goal incomplete. Earlier inactive sample candidate and finite proposal remain unapproved; exact source will be rebound after this docs checkpoint.

Historical previous local checkpoint; successor is above:
Historical 2026-10-19T00:30:13.718069+00:00: default-OFF sampled-mode admission is implemented locally for poetry1498/classical1578/modern1717-p2. Exact owner/host/DB/APIS/source/artifact/material pins and fresh approval/window are required; operation-wide single-attempt finite reservation preserves the entire prior ledger, including unknown costs, and stops after any failed/unaccounted result. Independent forward23/rollback13 publisher branches preserve old validators, formal/APIS baseline and secrets; bound source proof is mandatory.112 runtime checks and45 publisher-related checks pass across scoped runs; corrected fixture failures remain in evidence. Full offline artifact6f1c96bf (1482 files) and actual acceptance entrypoint compilation pass. No registry mutation, network/model/business request, push or deployment. Counters stay shared84/87(A1three),publisher548/550,cumulative32,unknown504000micros,paid0. APIS recovery remains unverified; real mode/cache, source-central-My and formal/Status acceptance remain gaps. Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-admission-01a1517a/REPORT.md. First-compaction checkpoint in owner01a1517a; finite isolated execution proposal is now prepared at /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-execution-proposal-01a1517a/README.md. Proposed120single-attempt turns/315business/44infrastructure requests,60minutes with final20reserved for rollback; UNAPPROVED/UNBOUND. No fresh allowance or YW-path recovery evidence. Runtime artifacts removed, closeout PASS. Before any live execution the persisted per-request journal must be bound to new human authority and real ledger/baseline; no runner has been activated. Proposal checkpoint 2026-10-19T00:33:57.533402+00:00. Detailed goal plus sampling amendment remain controlling.

Historical prior state; successor is the current summary above:
Historical 2026-10-19T00:11:54.526770+00:00: serial owner01a1517a. Local sample plan now selects poetry1498/classical1578/modern1717-p2; replaces guide-free Quanxue with Lanting and its8active objective-bound guide items, preserving three samples and all189 product scope. Coverage detects absent/inactive/review-only/unmapped guide paths; inventory coverage is not acceptance.34focused local checks pass; runtime unchanged, no new build/browser/network/push/deploy. Original45tests/build evidence remains scoped. Concrete remaining local step: default-OFF independent sampled-mode admission and same-publisher exact configuration branch; old admission still requires fixed28 and old lesson set, while isolated host cannot establish central/My writes. No old gate bypass or ledger reset. shared84/87(A1three),publisher548/550,cumulative32,unknown504000micros unchanged; no fresh live allowance. Report: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-coverage-01a1517a/REPORT.md. Detailed goal plus sampling amendment active; formal/central/Status remain unaccepted.

Historical prior state; successor is the current summary above:
Historical 2026-10-19T00:03:58.150278+00:00: deterministic study-guide grading now answers the current learner question in continuous conversation through one existing-budget model reply. Original answer-key assessment remains authoritative; every model field except reply is discarded. Non-conversation direct-key grading remains zero-model. Failure saves the question without fabricating a source assessment; idempotent resends do not call again. Missing budget rejects dispatch.45 focused local checks pass and59-input in-memory Worker compilation passes; no provider/cache/browser/central acceptance is inferred. No external requests, push or deploy. Earlier model-grading follow-up fix remains included. All189 implementation remains; a few representative lessons must prove the complete mode. Latest real diagnostic503 and original400UNKNOWN remain unresolved; shared84/87(A1three),publisher548/550,cumulative32,unknown504000micros unchanged. No live model allowance remains. Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-guide-followup-01a15131/REPORT.md. Current chat reached second compaction: fresh_task_required after this atomic closeout; next work is serial continuation with detailed goal plus newest sampling amendment.

Historical prior state; current successor is the summary above:
Historical 2026-10-18T23:55:29.558139+00:00: continuous original model-grading now receives the new student question/preferences as reply-only context while preserving prior verified answer payload and original grading. Original and new quoted passage cues select actual source/annotations; context records turnId/hash/chars. Removed conflicting explicit AI-simulation announcement from author-voice prompt without inventing identity/biography. Reproduction1red confirmed the missing question;41focused checks now pass including actual local backend score83/input/idempotency preservation. Worker59-input in-memory compilation passes; no release artifact/live acceptance inferred. No model/external/push/deploy. Model grading remains one call; deterministic study-guide follow-up behavior is still a separate gap. Context over22000chars fails closed rather than trimming material/current question. All189 implementation with few representative complete-mode samples remains goal; latestreal503 and original400UNKNOWN, shared84/publisher548/cumulative32/unknown504000 unchanged. Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-formal-followup-01a15131/REPORT.md.

Historical prior state:
Historical 2026-10-18T23:47Z: user now prioritizes the complete continuous learning mode through a few representative samples; all189 implementation remains. New local scripts/dialogue_mode_sample.mjs prepares same-student conversation:true requests and exact source-pinned samples 春江花月夜/勸學/荷塘月色. Old field-by-field E2E cannot establish this new mode and remains historical.29related tests pass (five new, three actual backend/in-memory DB checks), proving source-context records, no field/evaluation mutation for preference turns and idempotent sends. Local provider stubs only; no real model/browser/central acceptance inferred. Plan grants no execution authority. Real latestdiagnostic503, original400causeUNKNOWN; shared84/87(A1three),publisher548/550,cumulative32,unknown504000micros unchanged; isolated restored, formal/APIS unchanged. Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/mode-sample-01a15131/REPORT.md. Detailed goal plus newest few-sample amendment remain controlling. Formal release still requires concrete go/no-go confirmation.

Historical prior state (runtime evidence retained):
Historical 2026-10-18T23:40:32Z: approved one-shot cause diagnostic at source27d699d/artifactde89c610 deployed only to isolated host and returned HTTP503 UNAVAILABLE, one completed provider attempt, no output/usage. POST/GET terminal receiptf40da9c9 agrees. Controlled rollback restored62e990f3/sourcef7e5e241 and original config; diagnostic setting removed, formal YW/APIS preserved. Both receipts consumed. shared84/87(A1three retained), publisher548/550, cumulative32provider, unknown504000micros,paid0; historical22accepted8failed unchanged. Originalcase23 cause UNKNOWN. Owned runtime1482files230400619bytes removed, closeout passed. Detailed user goal retained; newer user amendment requires a few representative lessons to run the complete mode, not fixed28/all189 exhaustive acceptance. All189 implementation and data/scoring preservation remain; formal publication still needs concrete go/no-go. Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/case23-recovery/schema/synthetic-cause-live-01a15131/REPORT.md. Goal: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/case23-recovery/schema/synthetic-cause-live-01a15131/GOAL-CURRENT.md plus newer GOAL-AMENDMENT.md. No remaining model authority; continue independent local mode preparation.

Historical prior summaries (superseded by current state above):
Historical 2026-10-18T23:19:54.743443+00:00: b1a4bf7 default-OFF separate synthetic cause diagnostic implemented;24focused tests and full artifact de89c610 pass locally, unpushed/unregistered. Ordinary schema/validators/requests unchanged. Originalcase23 cause UNKNOWN; Full189 incomplete. New1provider/3business and guarded release proposal pending (shared87 withA1three,publisher550,unknown+84000micros). No model/business/CF/push/deploy this turn. Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/case23-recovery/schema/synthetic-detail-fix-01a15131/REPORT.md

Historical prior summaries:
Current 2026-10-18T22:53:32.892398+00:00: approved2public Google document reads attempted once in2021ms; tool result truncated before schema-contract sections and second document. Contract verification incomplete; originalcase23 cause UNKNOWN. Additional same-document reads proposed, unapproved. Model/business/CF0; runtime/counters/receipts unchanged; Full189 incomplete. Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/case23-recovery/schema/official-contract-01a15131/REPORT.md

Historical local-analysis summary; findings retained:
Current 2026-10-18T22:50:48.487218+00:00: local schema/APIS contract analysis complete; exact transport verified and loss of distinct error reasons proved using3local stubs, external/model/business/CF0. Originalcase23 cause UNKNOWN; Full189 incomplete. Original22accepted8failed, cumulative31, unknown420000micros, shared77/80(A1three), publisher514/516 unchanged. Two official-document reads proposed but unapproved; minimal-schema payload data only, no runtime/push/deploy authority. Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/case23-recovery/schema/local-contract-01a15131/REPORT.md

Historical prior execution summary (runtime evidence remains valid; not refreshed):
Current 2026-10-18T22:36:44.548174+00:00: approved single synthetic diagnostic completed once with terminal HTTP400/INVALID_ARGUMENT and exact POST/GET receipt; original isolated62e990f3/f7e5e241 restored and diagnostic setting removed, formal/APIS preserved. shared77/80 (A1three intact), publisher514/516, business3/3, provider1/1; cumulative31 logical/provider, historical22accepted8failed unchanged, unknown420000micros. No retry or paid model. Both release receipts consumed, diagnostic window closed. Full189 and accepted public Status remain unfinished. Source/runtime6c0d1c5 was pushed; this summary is documentation only. Evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/case23-recovery/schema/single-diagnostic-live-01a150ee/REPORT.md.

Historical 2026-10-18T22:17:00.018667+00:00: local single synthetic diagnostic (default OFF) 9/9 and callable controlled rollback/forward registration 8/8 verified. Original expired batch/case23 immutable; cumulative counters unchanged. No push, model, external API, live registration or deployment. Precise unapproved delta shared cap80/publisher516 with existing A1 reserve preserved; offline source/artifact bindings and remaining approval/live gates: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/case23-recovery/schema/single-diagnostic-01a150ee/REPORT.md. Sole owner01a150ee. Prior entries are history.

Historical 2026-10-18T21:48:53.673259+00:00: local inert diagnostic publisher guard32/32; prior diagnostic10/10 reused. No source admission/expiry/schema or cumulative budget changes. Inert candidate keeps predecessor config expired and identical, changes only dialogue-source.js artifact, rejects missing assets, and allows one deployment with complete preservation reads in22requests. Channel unregistered; external authority0. Offline source/artifact/receipt/rollback evidence and precise remaining gates: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/case23-recovery/schema/inert-guard-01a150ee/REPORT.md. Sole owner01a150ee.

Historical 2026-10-18 21:35 UTC: acceptance-only HTTP400 diagnostic whitelist patch verified locally, uncommitted and unreleased, on borrowed f7e5e241 source. Focused regressions10/10 pass after3 expected red failures; no build or80/175 rerun. No external calls, push or deployment. Case23 attempt3 remains terminal/root cause unknown;16UTC window expired,30 logical/provider,22 accepted8 failed, unknown US$0.336, shared70 and publisher480 unchanged. Full189/external acceptance/formal release/Status remain unfinished. Sole local owner01a150ee; exact diff/tests/continuation: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/case23-recovery/schema/diagnostic-patch-01a150ee/REPORT.md. See current maintenance section; earlier entries are history.

Historical2026-10-18T14:58Z: directly approved same-window expiry16UTC now narrowly bound to originalstart/seven recovery pins;2boundary tests pass.119E2E and all historical counts/caps preserved. New source/artifact/config/receipt pending; no new model or deployment.15UTC drafts are historical. Full189 remains unfinished.

Historical2026-10-18T14:52Z: local exact seven-pin schema recovery reduces E2E contingency120to119 in admission/SQL/driver, keeping154 logical and394 provider caps; prior chains120 retained. New APIS48cdd90/9f0d3759 pins received; actual YW SSE route excludesClaude. Provider semantic/schema acceptance and new receipt pending. Cutoff15:00 unchanged; no new model or deployment; full189 remains unfinished. See current maintenance section and schema/reallocation119-01a14f72 evidence.

Historical2026-10-18T14:31Z: local generic conclusion-schema candidate, not deployed. Original validator and fixtures unchanged; exact case23 attempt2 failure retained.188 source-bearing lessons supported, approved1572 exception unchanged. New single-attempt pin inactive; APIS rebaseline and execution approval still required. See docs/MAINTENANCE_MANUAL.md current section. Earlier entries are history.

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

> Current local candidate: exact case2 attempt4 pin is INACTIVE and UNAPPROVED; no new send/deploy. Existing activation cannot admit it. Original deadline, all receipts/unknown252000 and case1 success preserved. Full189 still blocked.

> Current 2026-10-18: local diagnostic reader correlation repair only; 11 focused checks pass. Runtime remains f58ac141/eace9a43, case2 attempt3 terminal TIMEOUT; no new model/deploy, unknown252000micros and original13:14:55.135UTC cutoff. All189 goal remains incomplete; current canonical evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/case2-quotation-repair/REPORT.md. Earlier entries are history.

<!-- yw-p2r5-01a14507 -->

當前 2026-10-18T02:31:37.503163+00:00：五本189篇新對話goal仍未正式上線。本輪沿5c0c1e7只適配正式APIS：APIS服務POST /api/yw/dialogue-stream、既有caller憑證、Gemini3.8免費池；移除模型cookie、APIS_ACCEPTANCE和版本覆寫，保留逐attempt/SSE/取消/超時/unknown停止語義。YW_FORMAL_APIS_VERSION只作已接受版本出處，不覆寫路由。共享APIS未修改/部署。最新已讀正式接受source0951b225、version d5ce63de，後續zw/mx路由工作不構成YW等待條件，外部執行前仍核對當時accepted版本。候選189篇、235案例包、28代表案、三篇E2E、歷史/評分及先前88項證據沿用；207延後不阻擋。221項差異測試全部通過（220首輪加1項指定scratch重驗），另29項關鍵覆驗與1項真本機打包測試通過，正式/隔離重新建置完成。詳 /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/formal-apis-01a149ff/REPORT.md、SOURCE-IDENTITY.json；唯一批准包仍../owner-gate-01a149ff/TRANSACTION.md。模型有效免費池費率0，US$32.592為保守預留提案而非帳單或批准，388attempt/6h未批准且窗口未開始。隔離caller secret provisioning、正式精確限制配置/同目標讀回、Cloudflare可用配額/費用邊界仍需完成；既有config本機打包已核對D1/services/Queue/plain vars，不能代替provider驗收。沒有模型或provider寫入；真28案、三篇E2E、source→central→My、native處置、189正式發布/Status仍未完成。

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

## 2026-10-17 PDT — Local active-exchange repair

Long-source context now preserves the latest author question with the student's
answer (context layout v4). 26 targeted checks pass; the 10 historical failed cases
were rerun unchanged: 8 pass, 2 public-packet equality gaps remain. Frozen packets,
old authority and student data are unchanged; no batch restarted or model called.
Packaging-only parent091e25a retains its exact55module provider binding; this new
policy module is local-only and needs later provider/model acceptance. Size remains
unverified and all other full189 gates/waivers remain.

## 2026-10-17 PDT — local ESM build candidate

Normal release build now emits the same 55 Worker module bytes as the accepted isolated
JSON→ESM compile diagnostic, with all 1,417 public/control files unchanged. Build,
staging verification and 15 focused tests pass. Source is preserved in the
esm-build-integration-01a148fd evidence bundle; no push or production release.
Provider compressed bytes remain UNVERIFIED. Full189, model207/3E2E, source-central/My,
native/device/accessibility, formal approval/Status and all existing waivers remain.
No APIS or model operation; no expired batch reopened. Earlier entries below are
historical for this packaging boundary.

## 2026-10-16 PDT — Offline private assessment packaging reduction

Offline package reduction implemented; 24,732,816 uncompressed Worker bytes, 324 exact private responses, no runtime/model/config changes. Provider acceptance and compressed size remain unverified; 10 historical calibration assertions reproduce unchanged on the original baseline. Current evidence: /Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/P3-size-offline-01a147a3/REPORT.md.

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

## 2026-10-14 PDT — candidate sync preparation

Added explicit local-only candidate sync verification for the full189 graph. Source/content authority, all object receipts and Android validation remain required; stable191 and formal publication are unchanged. Model calls remain disabled. This preparation does not mark full189 complete.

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

## Historical execution — 2026-10-13T06:07:00Z

All189 remain in scope. Isolated a574847/9ee0199e is live; formal production unchanged. Seven calibration cases touched,0 semantic passes; one real Hetang scored turn saved but unconfirmed. Google503/model cooldown blocks paid acceptance; user direction requested, no replay. Unreleased69-item non-gating, per-lesson limits135/137, status-only save templates and three grammar-source corrections pass335 tests perNode22/24. Full dialogues, central receipt/reload and remaining browser/device acceptance are incomplete.

Exact evidence, constraints, authority extension, cleanup and next actions: [maintenance manual](docs/MAINTENANCE_MANUAL.md) and /Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a132c3/CHECKPOINT-ALL-LESSONS.md. Older sections below are historical.

## Current all-lesson candidate and authority — 2026-10-13T04:13:40.301264+00:00

The unexecuted amendment4 packet now uses the existing deterministic release projection, with raw source provenance retained. All28 source/prompt pins match; exactly six1498 source pins changed, no prompt/rubric/question changed. Packet035b8a62d1a66095352adca4deb44da38011460246a5dee6aaf0ec7690086c80;99 focused tests pass perNode22.21.1/24.18.0. Prior packet and all7 paid receipts remain immutable.

All189 lessons are the delivery scope; three representative lessons remain validation samples. Full189 generated curriculum now maps1633 source items and1697 formative units, with193 active study-guide items. Original869formal/1021formative objects, historical grades/completion/drafts and annual A+768baseline/692threshold remain preserved. New88compulsory lessons add676 formally scored/displayed units plus88 non-scoring selfreports; every new unit is excluded from the existing A+gate. Effective policy yw-formal-scope-20261013-v2 begins2026-10-13T02:03:44.252Z for newanswers only. Exact descriptors are in FORMAL-SCOPE-CANDIDATE.json, not this prose. UC compatible consumer and authenticated central acceptance remain candidate work.

Lesson1572 is ownerapproved supplemental pass with zero fabricated score; source missing正文 remains recorded. All67classical/traditionalpoetry lessons have source-linked vocabulary/functionword/grammar area presence, not an exhaustivelexicalinventory or semanticpass. Of69new supplements,52 carryXCentryIDs/pages and17 authoredgrammar analyses now contain14 source-context-reviewed and3 pendingverification items; separate five representative grammar items are source-context-reviewed. All22 remain authored teaching analysis, never dictionary authority; all nine representative real-model language calibrations are pending. Modelcalibration remains separate from source verification.

Conversation now hides source-owned bookkeeping in the materialdrawer; grades and correction controls remain on demand. Original source records are retained. Node22/24 curriculum16 and E2Edriver17 checks pass; source scope164 perversion passed independently. Frontend32 and partial-retry backend83 checks passed. Final dialogue328, native23 and release-site7 checks pass on Node22.21.1/24.18.0. Broader integration completed with two mobile touch-scroll failures reproduced on635299 baseline; not passed. The predecessor ee2cc4e exact CI38343620947 passed both pinned Nodeversions. Its source-projection correction passes99 focused checks perversion; the corrected source requires a new artifact/CI and real acceptance. Historical-local-answer edit defect was found in independent review and repaired with actual input-event→Send/reload tests29 perNodeversion. Local synthetic desktop/390x844 checks and actual exported-file readback passed, separately from real model evidence.

Amendment3 expired2026-10-13T02:13:38.293Z and is closed withoutreplay. Three newattempts involved2uniquecases,0passed,22unrun; cumulative7attempts,known10267+unknownreserved420000microUSD,588000reserved. Realfirsttoken6055ms missed5000target. User subsequently authorized alltaskcosts and directcontinuouswork, superseding pendingcostapproval and serialhandoff instructions only. Newamendment4 and separate120call fullE2E remain finite/sourcepinned, may execute aftercandidatechecks; nooldledgerreset. Exactauthority COST-EXECUTION-AUTHORITY.json and closedwindow CALIBRATION-WINDOW-3-CLOSEOUT.json.

Currentisolatedlive source635299bd8f4d1a85bffe583ba5e34f8180307e8e / Pages7ca300f6-7744-4ed6-90de-4615af0825f4. FormalYW175f8ae/Pagesb6f5ac67 remains unchanged. APIS exact02569 candidate fcf90a5e-6e2e-4e7f-be3d-b59670e6d488 is attached at0%, accepted53dbb568 remains100%; deployment06e12644-749d-4470-bcb3-802848c15fde passed source/bundle/config readback at2026-10-13T04:02:35.318Z. Actual provider retry/accounting remains unverified. Newall189/score-only/streamretry source is not yet deployed. Formalproduction remains subject to actualgo/no-go evidence; do not infer acceptance from tests orcostauthority.

Requiredremainingacceptance: fullreal semantic/persona/difficultycases; complete3dialogues with尚友; same-model sequentialmax3retry andpartialcontinuation/accounting; actualUCsource→consumer→reload; secondrealaccountisolation; real-dialogue export (local synthetic actual file already verified); nativephoneIME; paid120vsdocumentedlongremediationpaths; accessibility; all78 supplemental language items across54 lessons real calibration (28initialcases cover9representativeitems,69remaining need individual acceptance); reversibleexactrelease andpublicStatus afteracceptance. Rootownsresourcecloseout; allchildren FINAL-only and exactdispositions recorded.

Native compatibility remains independently blocked: canonical importer rejects current first-read wire format and189reader graph; reviewed development-only importer/runtime patches are being prepared. Stable191 pointer remains unchanged, no App activation or APK release is claimed. This does not stop isolated Web acceptance. Normal authenticated browser dialogue route is usable; no session credential file was created.

Canonical current evidence: /Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a132c3/REPORT.md. All conflicting dated sections below are historical.

## Historical objective and checkpoint — 2026-10-13T01:44Z

Deliver all189 lessons through continuous dialogue, internally preserving every original requirement/score/history. Three representative lessons do not bound delivery. Local all-lesson curriculum, seamless source-evaluator bridge and frontend implementation are under independent review; formal publication is not authorized by the finite isolated model approval.

Owner explicitly passes supplementary lesson1572; exactnon-scoring exemption retains source uncertainty and historicalgrades. Other lessons must complete source-grounded verification. Fullclassical coverage, integratedbrowser checks and realsemantic acceptance remain open. Isolatedlive635299/7ca300f6; partialstream attempt3 stoppedpaidcalls after7cumulative, without ledgerreset. Current finitewindow deadline02:13:38.293Z; no fallback/hedge or quotareset.

Current authority/evidence: /Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a132c3/REPORT.md; OWNER-EXEMPTION-1572.json; MODEL-STOP-03.json. All preceding conflicting states below are history.

## Historical finite continuation implementation — 2026-10-13T01:04:56.532337+00:00

Suen confirmed amendment3 at2026-10-13T00:54:51Z; authority is `continuation-01a13217/AUTHORIZATION-3.json`. Four immutable old calls remain:4678microUSD known plus252000 unknown reserved. New distinct namespace allows26 new attempts for24 unchanged fixed cases and at most2 recoveries,30 cumulative and2520000microUSD cumulative reservation. First new intent starts60minutes; hard expiry remains2026-10-13T12:00Z. The clock started2026-10-13T01:13:38.293Z and expires02:13:38.293Z; it never resets. Formal publication still needs independent suen go/no-go.

The executor now reconciles all four historical receipts, enforces the cumulative budget atomically, and blocks further paid work on unresolved provider outcomes. Confirmed503 recovery requires same-target receipt-pinned provider/broker/no-output evidence,2minute then4minute/provider cooldown and at most2 recoveries; third consecutive503 stops paid execution. Semantic recovery needs a recorded diagnosis/correction and permits at most one percase. Generic503 never proves broker completion. The existing APIS response does not carry that confirmation, so an operator joins the same-request readback using the bounded diagnostic allowance, pins it in the existing calibration contract, tests and publishes the exact isolated source before recovery. No shared APIS change, new authority schema, fallback, hedge or ledger reset.

Three consumed packets are preserved byte-for-byte. Fixed case/source/prompt digest remains4fb2ac792516d95c00022ad08bda42063e8606bec4989b3d46bc6b86c6a67317 and strict evidence validation is unchanged.156 focused checks pass under Node22.21.1 and24.19.0. Isolated0af3328/Pages72bd02fe is deployed. First fixed case returned real stream/5589microUSD but exposed a question/rubric mismatch; second returned confirmed provider503 with broker completion/no output and retained84000 reservation. Same-owner readback matched; exact receipt-pinned recovery is prepared, not yet executed. All old rows remain, cumulative6 attempts,10267known+336000unknownmicroUSD. Full twelve-part target and accepted Web/record/restore evidence remain in the predecessor TARGET-STATUS.md. [Current continuation evidence](/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a132c3/REPORT.md). Earlier conflicting current statements below are history.

## Historical Web acceptance reassessment — 2026-10-13T00:42:57.951660+00:00

The Android APK physical-phone gate was misapplied to this Web task. Actual own-account review-marker save/duplicate/reload now passes with exactly one event and zero model calls. Real ownerRef mismatch409 preserves the original event; this is not a second-account test. Mobile reduced-viewport Chinese draft/Tab/Enter checks pass; native mobile IME is unverified. Normal/weak-network n=3 live rendering evidence is recorded without claiming a production speedup.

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

The isolated artifact now reuses APIS through a named private service binding and existing My session; the production Pages caller secret no longer needs to be recovered. Production YW and its credential remain unchanged. Twelve local YW isolation tests and the real workerd APIS transport scenario pass; live deployment/calibration have not begun. Revised exact sources and binding require release review; original expiry/budgets and final suen go/no-go remain. See [docs/dialogue/ISOLATED-ACCEPTANCE.md](docs/dialogue/ISOLATED-ACCEPTANCE.md). Earlier secret-recovery requirements are historical.

## Historical restricted acceptance preparation — 2026-10-12T12:07Z

Suen approved preparation of a separate, expiring, owner-restricted My acceptance entry. The source now checks the designated numeric identity before D1 access, uses only a new synthetic DB, exposes only dialogue APIs/assets, omits central Queue/history, and pins APIS only in the separate acceptance context. Ordinary previews, production configuration, historical data and App content remain unchanged. Owner confirmed the designated account is non-student; successful one-attempt login and exact identity mapping are recorded privately in task evidence. No deployment, remote migration, provider call or learner-capacity change occurred.

117 focused checks pass per pinned Node22/24, including actual upload binding metadata; original Reading API74 passes. See [implementation and first-deployment boundary](docs/dialogue/ISOLATED-ACCEPTANCE.md). First deployment still requires suen's exact source/host/account/artifact review; real calibration remains0/24 and final production go/no-go is separate. The accepted backup/restore and terminal source inventory must not be replayed. Earlier checkpoints below are historical where superseded by this entry.

## Historical source-inventory checkpoint — 2026-10-12T11:42Z

The complete conservative APIS source-reference inventory is now reconciled:116 Workers,42 Pages dispositions,108 aliases/source roots (not108 products), and2,868 unchanged local reference hashes. The existing shared-hub receipt validates. APIS live module SHA81cd964 matches accepted111fa29/version53dbb568 at100%; YW remains the newer textbook release175f8ae/Pagesb6f5ac67. No runtime, data, flag, model call or deployment changed. Exact evidence and finite request ledgers: [/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a12fd6/FANOUT.md](/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a12fd6/FANOUT.md).

Real acceptance remains open. Ordinary YW previews intentionally lack production identity/evidence bindings, and Web mutations require the exact YW Origin. APIS exports Durable Objects, so ordinary Version URLs are unavailable; an explicit0% version override would require the existing governed deployment transaction. A narrow owner decision is pending before preparing any new authenticated preview exception. Do not forge Origin, enable ordinary-preview identity, reset provider quotas or infer release acceptance. The24-case budget remains0used; the accepted backup/restore must not be repeated. Prior checks and runtime artifacts remain unchanged.

Earlier checkpoint sections below are historical where superseded by this entry.

## Historical dialogue candidate — 2026-10-12T11:07:15.466196+00:00

Nine language items, review continuation and anti-copy guards are implemented;99 focused checks per pinned Node and Reading API74 pass. The24-case real-model calibration is prepared but unexecuted. Student-usable production capacity remains unchanged because source/semantic, APIS fanout and real acceptance gates remain open. See [current candidate](docs/dialogue/PILOT.md) and its CALIBRATION reference. The serial goal remains active. Source review now accepts six existing XC images for 于/何/但; semantic calibration remains pending. Explicitly approved encrypted backup and native isolated D1 restore now pass; full28-table/39,540-row typed/schema/sequence comparison and local additive migration preservation pass. See [data preservation](docs/dialogue/DATA-PRESERVATION.md).

## Historical dialogue candidate — 2026-10-12T10:01:56+00:00

Grounded 尚友 conclusion/readiness gates and stale-remediation fix implemented in the disabled candidate.91 focused checks per pinned Node,74 Reading API checks, formal artifact1252/2b636abe and synthetic save/reload/UI pass. Real teaching calibration and all live restore/release gates remain open; production capacity has not increased. See [current candidate](docs/dialogue/PILOT.md). Second compaction requires one fresh serial continuation; exact source and cleanup in the central HANDOFF.

## Historical dialogue candidate — 2026-10-12T09:40:33.995177+00:00

All12 poem formal bridges remain implemented and exact-head CI562fc18 passed. Poem text is now separated from preserved source commentary/preview labels;81 focused dialogue checks per pinned Node and formal artifact pass. Feature off; no production capacity increase. Teaching conclusion/calibration and real restore/release acceptance remain open. See [the current candidate contract](docs/dialogue/PILOT.md).

## Historical dialogue candidate — 2026-10-12T07:56:32Z

Serial owner codex-01a12ee3. Candidate historical bridging now accepts the original evaluator's passed outcome, preserves non-scoring self-reports and original course completion, retains versioned first-read marks/tombstones, and reads owner-scoped browser/shared history on demand. Append-only correction notes preserve original turns and assessments, with owner isolation, idempotency and export. New dialogue is optional for an already-completed original course. No grade changes or cross-student grants.

58 focused checks pass on Node22 and24; original Reading API74 passes. Synthetic browser saved and reloaded original plus correction. Real shared HTTP/account, model calibration, source-evaluator bridge, backup/restore and release acceptance remain open. Production unchanged; feature disabled and accepted self-study capacity has not increased. Evidence: `/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a12ee3/REPORT.md`. Prior candidate sections are historical; this section supersedes their history/correction/source-reference status.


Source vocabulary type, options, answer and difficulty are retained in dialogue variants, including the pronunciation of 暴. Two dictionary original pages are visually verified; two Beijing examination newspaper question references are text-verified and explicitly distinguished from original papers/official marking. Four textbook/dictionary-grounded language examples are teaching references only, awaiting calibration and not new mastery gates. Source-reference rendering passed a synthetic browser check with no console errors. The dialogue UI now reuses the original first-read source/controller: unpunctuated text,3 marks,12-character summary, exact version/offset checks, annotated-read acknowledgement and original-guess-preserving correction. Owner-fenced transport does not delete local legacy records or automatically reconcile. Ambiguous submit recovers through one same-owner source read. Unresolved original marks block final readiness; vocabulary precedes later discussion. Original controller checks pass30 lessons/102 paragraphs; browser confirms save/unlock/reload/correction/acknowledgement with synthetic data. Full formal/guide evaluator bridge remains unimplemented.

## Historical dialogue candidate — 2026-10-12T06:47:49+00:00

Owner codex-01a12ea0; change `20261012-apis-yw-stream`. Local true-stream/persistence/budget and owner-only My admission are implemented; permanent retention is user-approved. Full-history evidence references and session-stable randomized vocabulary order now pass focused checks and a200-turn synthetic browser readback. Feature remains disabled. Production still serves source `175f8ae42dc5fd58f1b697a76567e79c954d9f7f`; no migration or paid provider request occurred. Accepted self-study capacity has not increased.

See [the current candidate contract](docs/dialogue/PILOT.md) for exact behavior, validation and remaining historical/teaching/live acceptance gates; source evidence is in `/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/continuation-01a12ea0/`. Earlier candidate statements below are historical and superseded by that linked current section.


## Textbook plates candidate — 2026-10-11

## 2026-10-12T04:16:33+00:00 — Conversation pilot candidate; production unchanged

The conversation-led three-lesson redesign is a disabled, unaccepted candidate on
`codex/yw-dialogue-pilot-20261012`, based on `175f8ae42dc5fd58f1b697a76567e79c954d9f7f`.
No production migration, student write, paid AI call or deployment occurred. Existing
accepted self-study capacity did not increase. 56 focused local checks pass; live
backup/restore, historical completion equivalence, teacher/privacy policy, real AI
quality/streaming/cost and hard-interruption recovery remain unresolved.

Candidate design/inventory: [dialogue pilot](docs/dialogue/PILOT.md).
Review and exact blockers: [go/no-go](docs/dialogue/GO-NO-GO.md).
Central evidence: `/Users/ylsuen/CF/reports/operations/yw-dialogue-20261012/REPORT.md`.
This entry supersedes earlier dialogue design notes for the current candidate only;
it does not supersede the accepted release authority or historical evidence below.


Branch `claude/pdf-page-images-20261011` on accepted source `7bfe60c`: the "原圖" dialog reads current-edition PDF pages from sun.bdfz.net through `site/data/textbook-pages.v1.json` (catalog release `20261011T015939Z-24b58ca8`; 198 lesson files, 742 legacy page references: exact page-map rows first, then 41 lesson-level overrides proven from the PDF text layer, which replace inherited wrong page ranges and never drop a page without naming the lesson that owns it; 3 lessons absent from the current edition show no page; 2 lessons keep exact rows pending a human check). Leaf-only: scoring inputs, manifests, Worker, D1 schema and App content are byte-identical to `7bfe60c`. Local candidate only; not pushed, previewed or deployed. Production acceptance, the owner's signed-in write/readback and public Status remain pending the registered release transaction. See the 2026-10-11 section of the maintenance manual.

## Historical dictionary candidate — 2026-10-08T15:11:00Z

Owner Codex01a11bd0. Shared dictionary dock prepared and locally checked; full-source launch authorized, suen reviews after publication. VPS shared module and this host's formal release remain pending. Preserve all prior accepted learning/content/poll/data features and the existing rollback baseline. See the new dictionary section in the operations handbook.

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

## 2026-09-26 — invalid-reply retry and blocked-job reconciliation (released, accepted)

Pages 141bd3e / 6037b165 (rollback edbb05d2) and scheduler 141bd3e / 37b94ddc (rollback 4db3adc4). The blocked lesson-1488 job completed on the first scheduler tick; open jobs 0, alert recovered. Uncertain jobs still need manual review. See docs/MAINTENANCE_MANUAL.md.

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

# 2026-09-25 — detailed-learning recorder candidate (not deployed)

Serial owner `01a0dab3-b5ff-76d2-9cec-da4420a3f1b5` prepared an isolated candidate
from6049d87. It adds an authenticated, owner-scoped read bridge for immutable
evaluation events and resumes their exact full-content `record_only` delivery
through the accepted UC browser recorder. Existing evaluation, v2 score outbox,
background/alerts live true, secrets, D1, content and App pointer are unchanged.
See `docs/LEARNING_RECORDER_BRIDGE.md` for coverage, recovery and limitations.

The source/release window is transferred to this serial workflow. The original
repair task retains natural pending-completion/APIS usage acceptance only.
Observed Pagesf8808e83/source6049 remains pending that prerequisite; this candidate
has not been uploaded, deployed or accepted. Earlier unshipped/disabled comments
below are historical and are superseded by the workspace window handoff dated
2026-09-25T21:21:23Z. Candidate tests are synthetic and confer no new production
model, grading or notification authority.
# 2026-09-26 — production evaluation binding repair (not deployed)

The authorized dedicated-account exercise on Pages f8808e83 returned a normal
AI result through the legacy path, without a durable evaluation job. Project
metadata reported the durable flag true, but the release's actual Wrangler
bundle omitted it because wrangler.toml did not declare the production variable.
The user explicitly authorized this minimal repair to replace that failed
acceptance prerequisite before the separate PR64 recorder release.

Declare the existing durable flag as production string true. Real multipart
bundle tests verify the flag, production database/APIS, and preview isolation.
Runtime JavaScript, HMAC/nonce/CAS, quotas, Worker flags, D1 schema, lesson/App
content and secrets are unchanged. Local tests are not production acceptance;
a fresh exact controlled deployment and complete synthetic pending/background/
full-record/frontend chain remain required. Preserve all forward D1 records.
Evidence: /Users/ylsuen/CF/reports/operations/learning-records-validity-20260925/YW_EIGHTH_BINDING_DIAGNOSIS.md.

## 2026-09-25 20:33 UTC — additive migration compatibility correction

PR62 signed pending runtime is merged at 1c5a32d but Pages remains accepted PR59 ffa3689 / ff11ac3d. A disabled scheduler was created and exact bytes read back. The private D1 backup restored correctly; remote0009 was atomically rejected with incomplete input, and readback confirms only0001–0008, no new schema objects and no Pages machine settings. Correct only the two trigger predicates from unparenthesized CASE/END to equivalent trigger WHEN conditions (Cloudflare workers-sdk#4727). Retain every lease and immutable-event abort. Local source/recovery/workerd tests pass with fixture models. The consumed transaction cannot replay; a new exact reconciliation/backup/config transaction and source-matched Pages gate are required. No accepted pending/background claim. Evidence: /Users/ylsuen/CF/reports/operations/yw-http503-20260925/review-20260925/migration-failure-readback.json.

## 2026-09-25 signed background evaluation candidate (PR62, not published)

The owner approved an independent 32-byte HMAC machine credential held only by Pages and the scheduler. Existing Pages APIS credentials stay unchanged. The scheduler has no APIS or Queue binding; it claims D1 jobs and sends only opaque job id/lease epoch to the fixed Pages machine endpoint. Timestamp freshness, nonce uniqueness, snapshot owner/resource checks and D1 epoch-start CAS fence replay and duplicate provider starts. Unauthorized calls uniformly return 404. Redirects and malformed/oversized receipts become unknown outcomes without model retry.

Local contract/recovery/replay tests: 120 passed. Native workerd foreground/scheduler/D1 and named health RPC passed; models are local fixtures. Full precontent checks passed across the original run, Chrome touch check and remainder run. Brave synthetic touch gestures failed on unchanged UI; Chrome passed the same assertions. No production mutation or new real model validation occurred. Paired Worker-disabled/bootstrap, backed-up additive 0009, Pages configuration and guarded publication, Pulse natural schedule, then background activation and natural record readback remain required. Baseline remains ffa368975cba988b0427a86046a27efe986a6859 / ff11ac3d-2cd1-4aca-beb0-c2dc3e0cfd06.

YW ownership stays in task 01a0d84f-8f1c-7673-af8b-327318976041 until accepted; then hand to recorder task 01a0d9ec-8876-72f1-bc40-870add9fde19. The actual existing Pulse cron is every 15 minutes, not the instruction's assumed 5 minutes; preserve existing scheduling and report the difference. Evidence: workspace reports/operations/yw-http503-20260925/review-20260925/.

## 2026-09-25 recorder-aligned source facts — candidate only

The recorder successor confirmed the private append-only source plan and `yw:` event IDs. Candidate0009 now stores immutable source events for answer.submit, evaluation.pending, per-call ai.request/failure/retry, assistant.reply, evaluation.blocked/result and completion.sync.*. Full content is inline with canonical SHA-256 and UTF-8 byte counts; no mutable content references, UC scope or recorder transport are fabricated. Original input and submit event are atomic; requests persist before APIS I/O; the irreplaceable full reply/raw success body persists before its recoverable event projection; result/grade/outbox commit atomically under the existing epoch fence. Unknown model/version/provider counts remain explicit. Legacy Queue behavior outside durable jobs is preserved.

179 focused tests (including98 source-contract cases), a real dual-workerd/D1 synthetic lifecycle, full precontent, formal1229-file build and scheduler dry build pass after this event addition. Formal aggregate SHA-256:44f009425535435743b147062713bc4a6228d90a690b3a026a7727a58af50d6e. These are local candidate checks, not production or real-user acceptance. The exact UC65be121 validator fixture is pinned in scripts/fixtures/uc-learning-operation-journal-65be121.js. YW ownership stays here until pending publication is accepted, then transfers explicitly to01a0d936-c738-7c80-b218-24af851e0cc7 for the authorized backend bridge. APIS caller execution architecture and independent Pulse ownership remain unresolved; no production migration/config/release or new model validation occurred.

## 2026-09-25 durable evaluation candidate — not published

Candidate base is accepted PR59 runtime ffa368975cba988b0427a86046a27efe986a6859 (Pages ff11ac3d), including the retired PR60 pin; documentation from main02951cdd is preserved. Production blocker: the existing YW APIS caller secret is unreadable and absent from the approved local store; direct provisioning to the new Worker is not yet possible. No credential rotation is authorized by the observation-only APIS scope. A signed Pages execution bridge is designed for owner choice, not implemented. New submissions can durably retain original input and every AI reply/model revision, return owner-scoped202 pending, and complete through a separately gated YW scheduler. Both activation flags default off; no production migration, background Worker, config change or student data write has occurred. Historical31retryable submissions are not automatically enrolled.

Tests: existing full precontent passes;91 source contract tests and49 assessment/frontend tests pass, plus real dual-workerd/D1 foreground→scheduler→status readback with local providers only. Final precontent, formal artifact, additive migration backup/restore, new target registration/secret provisioning, paired publisher and authenticated natural readback remain release gates. No new model verification budget is requested. Pulse integration uses its existing PlatformErrorAlerts RPC without changing Pulse runtime or notification semantics; bindings/activation remain gated. Detailed evidence: reports/operations/yw-http503-20260925/review-20260925 in the CF workspace.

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

The lingering status is an atlas CSS selector collision; captured evaluation
retries also lost event identity across ten-minute rate windows. Generic
pending resume incorrectly rejected study-guide captures with 400. All three
paths are repaired; local browser and SQLite HTTP/source regressions pass. Exact source/My
comparison confirms 1449/1449 recent events with no loss. The 41 older pending
evaluations retain their original submissions for authenticated retry.
[Cause and validation](docs/SESSION_EVIDENCE_REPAIR_20260920.md). Release and
production acceptance remain separate in the linked operations report.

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
[Cause and verification](docs/SCROLL_AUTH_REPAIR_20260920.md).

## 2026-09-18 — Lunyu citation display released and accepted

Pages `ec81bef8-4c28-47c4-8093-378be3666b31`, runtime source
`d08bc39ffc4ce4a9c60ecd7096d3392be30cef00`, is accepted. Twelve chapter citations
now appear on separate smaller lines. Actual desktop/mobile and ordinary reload
checks pass, with exact controller/stylesheet hashes and zero reading API writes.
The backend, lesson text/versions, saved mark offsets and native App content are
unchanged. Immediate rollback is `43b6e706-bfc0-4f5c-a11b-d956e2955d0e`; preserve
all forward data. [Implementation and verification](docs/FIRST_READ_CITATIONS_20260918.md).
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

# Project State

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

## 2026-09-07 preview lifecycle candidate — not released

Owner: codex-yw-preview-candidate. Local candidate branch
`codex/yw-preview-lifecycle-20260907`, based on current GitHub main
`984294096954892993467f02cab2b307724d5fa3`. Pages GET at 05:35/05:42 UTC
still reports `e0ffb33c-5604-449f-9ace-b34bb2f7b94f`; no production changes.
The preview lifecycle/diagnostic candidate and focused tests are complete.
Timeout and byte-cap constants are held pending evidence; full release gates,
real browser acceptance and callable external executor remain unverified.
Candidate source is retain_hot in the existing object store through review on
2026-09-08; disposable worktree will be removed after verified local commit.
Next task: review candidate and the measurement/release holds, not deploy.
See the maintenance manual's 2026-09-07 section for recovery/verification,
prospective rollback anchor and preserved dependencies; exact commit and test
results live in `/Users/ylsuen/CF/reports/operations/yw_preview_candidate_20260907.md`.

## 2026-09-03 Phase 2 Web-only release gate

- The bounded `compatible-no-client-release` mode is now explicit and receipt
  bound. It runs only after the formal artifact exists and requires the exact
  clean pushed `origin/main` SHA, artifact file/byte/digest identity, and
  unchanged stable App pointer plus immutable App-content tree hashes.
- The default native deploy-sync path remains fail-closed and unchanged; there
  is no environment-variable override, native object publication, or App
  pointer movement.
- The same frozen `.release/site` must pass an isolated non-`main` preview
  artifact smoke before direct upload to `main`; preview is not a production
  canary or rollback authority. Final deployment IDs and the seven production
  acceptance results are recorded in shared-hub receipt
  `2026-09-02-user-center-yw-progress-resilience-v2.json`.
- Code rollback restores the receipt-recorded pre-mutation Pages deployment and
  preserves D1, pending rows, Queue/DLQ, central evidence and the App pointer.

## 2026-09-02 pending-evaluation replay candidate

- Retryable captured submissions are no longer page-lifetime blocked after a
  failed automatic replay. Network, focus, visible-page and persisted-BFCache
  recovery reuse the original mutation ID; one pass cannot submit the same
  local and server row twice. A restored login may retry the same receipt;
  terminal contract and mutation-conflict outcomes remain blocked for that
  page.
- The user-facing 503 now states the durable truth: the answer is preserved,
  but has not yet been evaluated or counted. It never claims that a captured
  answer was not recorded.
- Exact Node 24.18.0 verification passes the complete precontent sequence,
  including 29/29 study-guide frontend cases, 72/72 evidence-contract cases,
  74/74 local Worker integration checks, 16/16 mobile browser checks and the
  13/13 plus browser shared-state contract. The formal artifact contains 1,221
  files / 164,453,537 bytes at aggregate SHA-256
  `dfa64b4d179904e83c1ff2c6506e1a83e5fa5f0c8eab764e1b392c6cb78d70bc`.
  Real authenticated offline/reload/reconnect acceptance remains a release
  gate. Production stays on Pages
  `9ec50748-5e2f-4c8f-a2b3-a759b439f61d`; no D1, Queue, APIS, User Center,
  binding, route, secret or model policy changed.

## 2026-09-02 APIS caller repair and resumable evaluation accepted release

- GitHub PR #32 merged as
  `17c24f50b7baef71f0a48dd21cbcf76bfc453069`. The exact merged SHA built the
  1,221-file formal artifact at aggregate SHA-256
  `bf5055013f8311ae8ff2b9aeae89c2965a1101f3ec3e22d79119ac693c49d581`
  and is live as Pages deployment `9ec50748-5e2f-4c8f-a2b3-a759b439f61d`.
- Migration `0007_learning_pending_submissions.sql` is applied to
  `yuwen-reading-db`. It stores an authenticated, normalized submission before
  the APIS evaluator call, with `captured`, `retryable`, and `completed`
  states. Public pending-list responses expose only mutation ID, lesson,
  interaction, status and update time; raw answers, identity and session data
  never enter the response or structured logs.
- The browser preserves the original `clientMutationId` in local pending state,
  automatically retries after identity hydration, and can resume a server-
  captured submission from another tab by sending only that mutation ID. A
  successful evidence transaction marks the pending row completed in the same
  D1 batch as the interaction, evaluation and outbox receipt.
- Exact Node 24.18.0 passed the 71/71 evidence contract, 24/24 local-progress
  contract, static-cache and formal artifact checks. GitHub run `33682405726`
  passed the complete focused contract on Node 24.18.0 and 22.21.1. The full
  precontent gate also passed; the retained stable App pointer differs from the
  current audited native graph, so this Web-only release remains
  `compatible-no-client-release` and does not move or publish native content.
- APIS/YW credential rotation was verified first against APIS version
  `3742f239-31c5-4330-b385-fe666ce334e0` at 0% and then promoted in deployment
  `9b94a01c-4a44-42c5-a706-5baab1479777`. Production `/caller-identity` and
  the authenticated zero-write `/api/learning/ai-readiness` both returned 200
  with verified caller identity; APIS remains log-only, quota remains off and
  CORS remains wildcard with valid 27/27 digest-policy parity.
- Real authenticated Brave acceptance submitted one formal `structure`
  interaction and reloaded 0.9 seconds later. Server readback shows exactly one
  completed captured row, one interaction, one eligible/passed evaluation, one
  evaluator call, one admission slot and one centrally accepted outbox row for
  the original mutation ID. No raw answer, student identity, cookie, session or
  caller credential was written to task evidence.
- Post-release learning health is healthy with zero transport-pending rows.
  Pulse reports `yw`, `zone_host_analytics`, `tracked`, 3,335 requests and zero
  errors for 2026-09-02. `CAPABILITY_FIT=no-new-capability`: the release adds
  one table and two authenticated routes inside existing Pages/D1/APIS/Queue
  architecture and adopts no new Cloudflare product or maturity risk.
- Immediate code rollback is Pages deployment
  `6ddd891e-cbb5-438f-8803-26ed4faf44b5`; preserve migration 0007 and all D1,
  Queue and User Center history. Credential rollback must never split the APIS
  digest from the YW secret: because prior secret plaintext is intentionally
  unreadable, recovery is a fresh paired rotation with a 0% APIS identity gate,
  not promotion of old APIS version `660723ce-af45-496a-8690-59ba506426f7`
  alone.

## 2026-09-01 cross-browser jitter repair accepted release

- Production `bb605868-d563-49d8-81db-21113bb8442b` and GitHub
  `main@481736ab88e7a6ef2f57e878c83142449172ea2f` serve byte-identical
  `assets/styles.css`. At an otherwise stable 1280x800 viewport, two frames
  120 ms apart changed 1,635 pixels only inside the 314x314 lesson-portrait
  ring. Pausing `portrait-orbit` reduced the same comparison to zero changed
  pixels; the page geometry, viewport and scroll position remained stable.
- The ring is rotationally symmetric, so its 28-second infinite rotation adds
  no information. Safari and some Chromium compositors resample its thin
  circles on fractional pixels, rendering that paint-only motion as persistent
  shimmer or jitter. The leaf-only candidate removes the animation and unused
  keyframes while preserving the ring, portraits, layout and all interactions.
- `scripts/test_release_site.mjs` now blocks any animation from being restored
  on this decoration. Real-browser acceptance must prove zero running
  `portrait-orbit` animations and byte-stable settled frames in Chrome and
  Brave at desktop and 390px mobile widths; reduced-motion must remain stable.
- Candidate readback passed in Chrome 152 and Brave 152 at 1280x800, 390x844
  and desktop reduced-motion: every settled comparison had zero changed pixels,
  zero running `portrait-orbit` animations and no horizontal overflow. The
  release-site and static-cache suites pass on Node 24.19.0 and 22.21.1; the
  content projection check covers all 398 JSON inputs.
- A later formal mobile-atlas rerun was blocked before page execution by two
  consecutive macOS application-registration aborts, first in Brave and then
  in the controlled Chrome-for-Testing alternative. Per the browser runbook,
  no further browser was launched in this task. This is a launcher-layer
  blocker, not a failed product assertion; the formal 13-case suite remains
  unaccepted until it can run normally.
- `CAPABILITY_FIT=no-new-capability`: Pages, Worker, bindings, D1, Queue, User
  Center, APIS, Pulse and native/App content remain unchanged. Production is
  unchanged. At candidate creation, exact Node 24.18.0, approved canonical-
  source audit, selected study-guide source bytes, the formal mobile-atlas
  rerun and suen go/no-go were release-blocking.
- suen supplied `GO` on 2026-09-01 for this exact Web-only repair, resolving the
  independent-review decision but not waiving executable release gates. The
  release preflight restored official Node 24.18.0 and verified its published
  SHA-256. Formal mobile-atlas then reproduced the same pre-page-execution
  macOS `_RegisterApplication` / `TransformProcessType` `SIGABRT`; the selected
  study-guide source-byte check and canonical native-content audit check also
  failed closed. No Cloudflare mutation ran. Production therefore remains
  `bb605868-d563-49d8-81db-21113bb8442b`; the three non-review blockers must be
  resolved in their owning workflows before a new exact-SHA release attempt.
- Suen then authorized the bounded blocker repair with `擴大`. Brave
  `152.1.94.117` had 823 identical empty `com.apple.FinderInfo` attributes in
  its signed bundle. They were backed up exactly, removed transactionally, and
  the bundle then passed strict deep code-signing and LaunchServices lookup.
  The macOS LaunchServices + loopback-CDP test path now closes the real browser
  process rather than merely disconnecting Playwright. Mobile atlas passed
  13/13; shared-state passed 13/13 plus its browser contract; no task profile,
  process or new Brave crash receipt remained.
- The accepted encrypted archive restored the external study-guide authority
  exactly: 18 files / 17,307,171 bytes. Staging and canonical paths are
  byte-identical; all five PDF/extraction receipts and the 241-item catalog
  pass. These bytes are now `retain_hot` and the exact encrypted restore
  authority is recorded in the maintenance manual.
- Three isolated native-content builds were byte-identical at semantic digest
  `sha256:2d6d3d7b4a5cf14e61ee15b9819e7b5b76fe5a60be5a1c851fbeba266b9f8293`,
  305 objects and 17,017,937 core bytes. The current receipt now includes the
  existing 30 classical first-read lessons / 102 paragraphs and passes with no
  audit issue. The Android importer suite passed 14/14 and the release-candidate
  verifier passed 46/46. The independent App importer then validated the exact
  clean-source blocked candidate: 304 immutable objects, 189 reader documents,
  2,932 annotations, 2,933 annotation references, 379 vocabulary tombstones and
  869 learning-manifest items, with `activationAllowed=false`. This Web-only
  task does not move `latest-stable` or publish an App.
- Live acceptance of the first CSS-only deployment exposed a second independent
  loop: `ResizeObserver` watched the title container while `fitLessonTitle()`
  removed and re-applied the live title font size on every callback. On the
  affected immutable-host reduced-motion case, the portrait region alternated
  between y=167.5 and y=194.578125. That first deployment
  `859a70fe-9a4d-4222-a0ba-ee3578d7daa2` was never accepted and was rolled
  back to `bb605868-d563-49d8-81db-21113bb8442b`.
- PR #30 makes title fitting idempotent for unchanged title text, available
  width and breakpoint, while retaining one forced refit after fonts settle.
  `scripts/test_mobile_atlas.mjs` now observes desktop, reduced-motion and
  mobile title style/portrait geometry for two seconds and blocks any reset or
  movement. Exact Node 24.18.0 precontent passed, the browser suite passed
  16/16, and hosted Node 24.18.0 plus 22.21.1 runners passed.
- GitHub `main@33c2d3610552a4fa48aeb2effba10f027167ea21` is live as
  Pages deployment `6ddd891e-cbb5-438f-8803-26ed4faf44b5`. The formal artifact
  contains 1,221 files / 164,442,131 bytes at aggregate SHA-256
  `06c8b3c3a9d45da64aff0792c966fc1a4ad7354c736581b42d92bc295188e790`.
  Custom and immutable hosts have exact CSS, App, marker and stable-App-pointer
  bytes. Six settled Brave cases (two hosts x desktop/mobile/reduced-motion)
  each had zero changed pixels, zero running portrait animations, stable
  geometry and no overflow; 40 root/learning-health requests returned 40 HTTP
  200 responses and zero 5xx. The release journal is terminal `accepted`.
- Immediate rollback is Pages `bb605868-d563-49d8-81db-21113bb8442b` at
  source `9cd9daf10ea8ab4427c2962b46ab620f08c5a7fe`. Preserve D1, Queue,
  User Center and App state. No production data write, native pointer move,
  binding, route, secret or runtime capability change occurred.

## 2026-08-28 personal-page decision release

- `/insights` is retired rather than repaired. The candidate deletes
  `site/insights.html`, `site/assets/insights.js` and
  `site/assets/insights.css`, removes every current navigation/QA reference,
  and adds permanent `/insights` and `/insights.html` redirects to `/star`.
  `scripts/test_release_site.mjs` proves `_redirects` is copied into the formal
  release artifact. The regenerated artifact contains 1,221 files with SHA-256
  `a6e79f71a9a6af0c8b05b68a9510ebec21b56b98ac05cf0c5f0b262d1c7a1853`
  and contains none of the three retired files.
- `docs/READING_CONSTELLATION_V2.md` is design-only. It proposes exact
  source-row provenance, stable layout anchors and a fourth `record` node
  class. It does not authorize or implement a D1 migration, backfill,
  `/star` code change, local-context submission fix, retry/status change or
  health-contract change. Those remain blocked pending station-owner review.
- This is a `no-new-capability` change: it retains Pages, Assets, the existing
  Pages redirect mechanism and all current bindings. No D1, Queue, User
  Center, APIS, App/native pointer, registration or student record changes are
  part of the candidate.
- GitHub main is `9cd9daf10ea8ab4427c2962b46ab620f08c5a7fe`. The
  exact-SHA external executor released Pages deployment
  `bb605868-d563-49d8-81db-21113bb8442b`; the immutable host and deployment
  list both read back source `9cd9daf`. Immediate rollback is the prior
  production deployment `12a0f7db-d4dc-49bd-b12b-84dc64befd3b`; the earlier
  secondary anchor is `52447a91-dd19-4980-a407-f19a752de19a`.
- Custom and immutable hosts return 301 + `Location: /star` for both retired
  URLs and 200 for `/star`. Fresh anonymous Playwright and an existing
  authenticated browser session both reached visible `/star`; the authenticated
  session showed the ordinary empty constellation rather than the login or
  offline state. The two retired asset paths no longer serve their JS/CSS
  bytes; the current catch-all returns an HTML shell for unknown asset paths.
- Post-release remote D1 aggregation remained `submissions=0`, `star_nodes=0`,
  `submission_words=0`, with `rows_written=0` and `changed_db=false`.
  Custom and immutable `/api/learning/health` remained healthy. No D1, Queue,
  User Center, APIS, App/native pointer, binding, secret or route changed.

## 2026-08-28 APIS caller-auth release

- The current source adds authenticated POST
  `/api/learning/ai-readiness` as the bounded no-business-write product probe
  for caller-auth acceptance. It requires an exact Web origin and a valid My
  session, resolves identity through the existing User Center binding, calls
  APIS once with a fixed readiness prompt, returns no model text, and performs
  no D1, Queue, learning-evidence, content, discussion, or App write. Anonymous
  and wrong-origin requests fail before APIS.
- The Worker-only release gate keeps the stable native pointer byte-identical
  at SHA-256 `a5ccd441deb7b0111517c9c1ec597b98e16a6dac789bd32bff3daa96960285a7`.
  Node 24.18.0 passed evidence 70/70, native-content 22/22,
  release-site 5/5, Reading 74/74, mobile-atlas 13/13, the remaining
  precontent suites, and the formal 1,223-file artifact manifest
  `6f4c2fc1610a00f2b0360a11e71542029f0c1d8d47d129318799caaa3d3e6f0c`.
  The deliberate App deploy-sync gate remains red because this Web carrier
  has no new App audit receipt; do not relabel it green.
- The separately required study-guide source directory has been empty since
  2026-08-24. Exact local, Drive archive-path, full Drive filename, Trash,
  Spotlight and bounded local-path searches found no original PDF/extraction
  bytes. `verify:study-guide-sources` therefore remains unavailable and must
  not be reported as passing. This release changes no study-guide, catalog,
  content, native object or stable pointer byte; source recovery is a distinct
  resource-preservation incident.
- Current Pages deployment is `12a0f7db-d4dc-49bd-b12b-84dc64befd3b`, exact
  source `89819f6650955b1d2d0b3a139384402788c799c8`.
- Production evaluator calls are binding-only and require the dedicated
  `APIS_CALLER_TOKEN` for caller `yw.bdfz.net`; there is no public fallback.
- Focused evidence tests passed 69/69, mobile-atlas passed 13/13, and the formal
  1,223-file release artifact/manifest passed. Live custom and immutable health
  returned typed 200. No D1, Queue, User Center, content, or App state changed.
- Immediate rollback is Pages deployment
  `52447a91-dd19-4980-a407-f19a752de19a`; prechange anchor
  `f190cd2c-3023-40ac-8a88-c9d92c450627`; preserve D1 history.
- Remaining APIS gate: release this bounded route through the normal Pages
  gate, invoke it once from the signed-in YW product origin, and record the
  APIS request ID and verified caller identity. A provider timeout or typed 503
  proves the identity gate pre-enforce; the post-enforce acceptance still
  requires 200.

## 2026-08-25 accepted interaction and evaluation closure

- Current accepted Pages deployment is
  `f190cd2c-3023-40ac-8a88-c9d92c450627`, exact source
  `26761feec523847b9f60dcda5b5328843b413c0b`, serving
  `assets/app.js?v=85fa19b1ba2a427d`. The acceptance journal is
  `/Users/ylsuen/CF/.yw-pages-release-20260825-academic-year-policy-v1`.
- The same immutable candidate has browser proof for lesson 1474 and lesson
  1569. Lesson 1474 completed vocabulary 12/12, study guide 19/19, structure
  six turns and author-question four turns; lesson 1569 completed two turns in
  each multi-turn round. Refresh restored server-owned context, and the run had
  zero `evaluator_retry_exhausted` 429 responses.
- A fresh post-UC-release formative event used policy year `2026-2027` and was
  accepted by User Center with a competency facet and non-empty normalized
  value. Its `sourceUrl` and `sourcePayloadRef` resolved to exactly one YW
  source-owned interaction. Environment/test identity remains excluded from
  the real-student R3 numerator; this is engineering-chain proof, not a claim
  of real-classroom adoption.
- Immediate Pages rollback is
  `2471f1e4-884a-4e80-9801-589ebbace476`; second anchor is
  `619024c7-a261-405b-a13f-8581a90111ac`. User Center rollback is Worker
  `13b16c9a-b878-42d8-99a3-dabd073ae1e0`. Ordinary rollback must preserve D1
  history and the additive evaluator ledger.

## 2026-08-24 academic-year policy fix and APIS timeout proposal (not live)

- YW evidence envelopes previously derived `academicYear` from `occurredAt`.
  During August this produced `2025-2026`, while the already validated active
  compatibility policy requires `2026-2027`; UC therefore quarantined all 28
  canary envelopes as `academic_year_invalid`.
- Commit `7f401d71a8d03cde03602784246c01573d4c312a` on remote branch
  `codex/yw-academic-year-evaluator-json-20260824` removes the date fallback.
  Every envelope now uses the academic year from the same fully validated
  compatibility policy that supplies the contract version; missing or
  mismatched policy fails closed. Node 24.18.0 and 22.21.1 focused evidence-
  contract suites each pass 69/69. The commit is pushed but has no PR, merge or
  deployment, so production remains unchanged.
- Current APIS v6.7.0 source applies a 12-second timeout to each feedback
  upstream attempt, with two retries and 250/500ms backoff. A one-constant
  shared-hub proposal (`20260824-apis-feedback-timeout-30s-v1`) has been
  prepared to raise only that per-attempt value to 30 seconds; it is not
  implemented or authorized for release. The exact 36-consumer fan-out remains
  blocked pending review.
- The paired exact-prompt medium-thinking probe produced feedback 0/10 success
  with ten 60-second client deadlines. Chat produced 5/10 normalized HTTP 200,
  four deadlines and one 25.894-second fetch failure; its successful p50 was
  51.751 seconds and all five successes exceeded YW's 45-second deadline. This
  supports a feedback task-specific timeout/admission cause, but separate gates
  (chat concurrency 10, feedback 6) prevent attributing the difference solely
  to 12 seconds. It is proposal evidence, not a passed canary.
- YW's `APIS_FEEDBACK_TIMEOUT_MS=45_000` is unchanged and must not be raised to
  60/75 seconds to hide gateway retry amplification. Any future APIS canary
  must measure both the expected reduction in duplicate attempts and the worse
  90.75-second single-key all-timeout bound introduced by a 30-second attempt.

## 2026-08-24 evaluator-call budget release failed acceptance and rolled back

- The operator authorized one bounded YW-only release transaction under change
  id `20260824-yw-evaluator-budget-release-v1`. APIS admission work is backlog
  and is not part of this change. The implementation uses conservative
  accounting: every feedback call actually sent to APIS consumes one immutable
  evaluator-call row, including success, timeout, upstream 5xx, invalid JSON,
  gateway 429 and outcome-unknown cases. No localized error-string heuristic is
  used.
- Additive migration `0006_learning_evaluator_call_ledger.sql` creates
  `learning_evaluator_calls` plus student-window and mutation-window indexes.
  The limits are 60 calls per authenticated student per ten-minute window and
  4 per `source_event_id` per window. Capacity or ledger unavailability fails
  closed before APIS, releases the learner reservation into the existing short
  cooldown, preserves the answer/mutation receipt, returns structured 503 plus
  `Retry-After`, and writes no interaction, evaluation or outbox record.
- The complete learner-reservation plus evaluator-budget state machine has been
  reviewed against the five Phase 0 questions. No P0 was found; the review
  remains `non-independent, pending independent confirmation`. The final
  pre-release source passed its exact merged-SHA gates; the subsequent focused
  academic-year regression now passes 69/69 on both required Node versions.
  Neither result authorizes another release.
- A pre-migration D1 Time Travel bookmark was captured at
  `2026-08-24T12:21:39Z`, then migration 0006 was applied remotely. Readback
  proves the new table and both indexes exist with zero call rows, while the
  existing students/interactions/evaluations/outbox/submission-slot aggregate
  counts are unchanged. The restore command is held in the redacted release
  receipt; it may be used only under a separately controlled D1 incident, never
  as part of an ordinary Pages rollback.
- Final merged source `1f19094` passed the operator-approved Pages-only dual-Node
  gates and was deployed as candidate
  `c99a3ec8-2673-44bf-a942-631a820599fc`. The one authorized env-student run
  restored the existing authenticated first-read state, completed vocabulary
  12/12 and reached study-guide 15/19. The next item then returned four 503s on
  the same preserved answer after the required 15-second cooldowns. No 429
  `evaluator_retry_exhausted` occurred, but the required recovery did not occur,
  so lesson 1569 and both lessons' multi-turn checks were not reached.
- The candidate was not accepted. The one-use executor rolled Pages back to
  `2471f1e4-884a-4e80-9801-589ebbace476` / source `fa93ca8`; custom and atomic
  HTML again pin `assets/app.js?v=3fb3009cc5200181`. Journal terminal state is
  `rolled_back`. Ordinary Pages rollback did not restore or rewrite D1 history.
- SELECT-only readback shows the canary created 21 evaluator-call rows across
  16 mutations, 12 A+ vocabulary events and 15 formative study-guide events;
  all 27 scoring events have non-null normalized values in YW. UC nevertheless
  admitted none: the post-rollback health reconcile marked all 28 YW outbox
  rows centrally quarantined, and UC recorded all 28 as
  `academic_year_invalid`, so no competency/normalized/drillable UC evaluation
  was proven. The redacted receipt is
  `/Users/ylsuen/CF/_meta/reports/yw_evaluator_budget_release_20260824/acceptance_and_rollback_receipt.json`.
- This release is closed as failed and rolled back. Any retry needs a new exact
  candidate, a fresh one-use release authority and explicit resolution of both
  the persistent evaluator-unavailable path and the academic-year admission
  mismatch; the additive D1 ledger schema and append-only canary evidence remain.

## 2026-08-24 reliability-first goal recalibration (documentation-only draft)

- The active objective is no longer content or lesson-coverage expansion. The
  16/67 ancient-text and 0/67 complement-bucket measurements remain background
  only. The review draft now uses three outcome measures: R1 existing-
  interaction reliability split by `mode=classical` versus all other modes,
  R2 server-owned multi-turn correctness on both sides, and R3 real-student
  scoring events that become normalized, competency-faceted, source-drillable
  User Center evaluations. No lesson content, manifest membership or runtime
  contract changed in this pass.
- Fresh SELECT-only YW and UC aggregation excludes the configured environment
  student and five test accounts through five current UC identity mappings plus
  the direct YW account keys. Real students currently have **zero**
  `a_plus_gate`/`formative` source events and **zero** qualifying UC
  evaluations. The 48 historical v1 rows are exactly 20 `lessonOpened`, 19
  `noteOpened`, 6 `readAcknowledged`, 2 `initialReadingSubmitted` and 1
  `chatOpened`; all five interaction kinds are `scoringRole=none`, and all 48
  normalized values are null. The two initial-reading rows have a competency
  facet but still are not qualifying evaluations.
- The same 48 source events already exist in UC. Their missing central
  disposition is a legacy-v1 orphan-receipt/accounting P1 because current retry
  and reconcile selectors are v2-only. It is not a Queue outage and cannot
  create an R3 numerator: receipt closure must never retroactively score these
  trace events or blindly replay them.
- Forty current-formal non-ancient, non-activity lessons publish both
  `structure` and `authorQuestion`. Frontend and Worker source inspection shows
  that these interactions share `/api/interaction-check`, APIS feedback,
  reservation/cooldown, the student/resource/interaction conversation ledger,
  evaluation, outbox and error mapping with classical lessons. Mode changes the
  text-analysis technique and author/coach prompt semantics, not the state or
  transport path. Classical locking applies only to `mode=classical`; the 40
  other lessons are open but have no formal two-turn production acceptance.
- Poetry remains vocabulary-eligible while outside the classical prerequisite
  chain. The operator has instructed this task to preserve the current
  interaction model, so non-blocking poetry is a regression contract here, not
  a code change. A future prerequisite change would need separate design and
  authorization.
- Source tests prove two route turns for both `structure` and `authorQuestion`
  on classical lesson 1474, and one non-classical author-question route turn on
  lesson 1488. They do not prove a non-classical two-turn live flow, refresh
  recovery or UC drilldown. The pending post-release plan therefore uses
  current-formal lessons 1474 and 1569 and requires two turns of both
  interactions on each side. Lesson 1569 is deliberately `modern-prose`:
  production source `fa93ca8` already normalizes that mode to `argument`, so
  its canary must record whether the feedback applies argumentative technique
  to lyric prose. This is a pre-existing R2 quality issue, not a regression in
  commit `7256098` and not part of its release change id.
- Commit `7256098` removed the old implicit evaluator-call ceiling while
  preventing evaluator outages from consuming learner capacity. The follow-up
  ledger described in the current section closes that unbounded-call exposure.
  The operator withdrew the earlier admission-fairness requirement: gateway
  rejection is conservatively counted like every other sent call, so typed APIS
  disposition is not a dependency. Admission smoothing remains backlog. The
  runtime `.002Z` DELETE and the additive evaluator ledger are both governed D1
  changes and were reviewed together with `MAX(slot_no)+1`, negative rowid
  allocation, idempotent replay and the two independent table lifecycles.
- APIS feedback admission is an independent R1 capacity risk. A read-only live
  export at 2026-08-24T11:37:00Z confirms APIS v6.7.0 deployment
  `f87fd4a2-e34b-452c-a8dc-bba7edd63d18`, immutable version
  `21adf19d-4eb6-478f-bad1-7ea73b486b7a`, and current feedback limits of
  80/minute and concurrency 6. The gate key is project plus task type plus path,
  so all YW feedback shares one gate. The existing bounded wait remains limited
  to OCR for `mx.bdfz.net` and `moxie-functions`; YW feedback is rejected
  immediately at saturation. At the measured 10.194-second success p50,
  concurrency 6 implies an optimistic
  35.3 calls/minute ceiling: about 28.9 minutes for 1,020 calls, 32.3 minutes
  for 30 complete 38-call flows, or 34.0 minutes at the 40-call retry envelope.
  This is a current-value capacity estimate, not a class-scale SLO. The live
  source still has `REQUEST_TIMEOUT_MS_BY_TASK.feedback=12000`; that is a
  per-upstream-attempt control in the multi-key path, so 19-28 second end-to-end
  successes do not prove the field stale.
- Live v6.7.0 exposes `concurrency_limit` internally but returns only a generic
  external 429 with no typed code or `Retry-After`; actual upstream key-pool
  failures can also return 429. The current YW release therefore does not try
  to distinguish them: every sent call consumes budget. Independent APIS change
  `20260824-apis-yw-feedback-admission-v1` is backlog, not a dependency or part
  of this release. No APIS change is authorized, and YW string matching of
  `"系統繁忙"` remains forbidden.
- R3 excludes environment and test identities, so a successful canary cannot
  increase its numerator. Engineering remains responsible for proving source
  persistence, UC projection and source drilldown with a test identity; only
  after all three work does a continued zero real-student numerator primarily
  become a classroom-usage question.
- The branch retains evaluator source commit `7256098` and records the R1/R2/R3
  ledger, interaction matrix, selected-option safety design, Time Travel
  command templates and dual-mode acceptance plan as documentation-only work.
  Production remains deployment `2471f1e4-884a-4e80-9801-589ebbace476`, source
  `fa93ca8`, with rollback
  `619024c7-a261-405b-a13f-8581a90111ac`. No accept, executor, merge, deploy,
  journal, APIS, UC, Queue, D1 write, bookmark, restore or student E2E action was
  performed.

## 2026-08-23 evaluator timeout and failure-attribution repair candidate

- The currently served Pages deployment is
  `2471f1e4-884a-4e80-9801-589ebbace476`, source
  `fa93ca825e9b0d914b4608c971152dcf581ae9ac`, with atomic URL
  `https://2471f1e4.yuwen-course.pages.dev`. Both the custom and atomic HTML
  currently pin `assets/app.js?v=3fb3009cc5200181`. This deployment is still
  `candidate_pending_acceptance`; do not accept it or describe it as the
  evaluator repair. The immediate rollback remains
  `619024c7-a261-405b-a13f-8581a90111ac` / source `16b8277`.
- Production timing reproduced the missing failure chain. The same open-answer
  feedback prompt took 40.0 seconds (operator timeout), 27.5, 28.3 and 19.8
  seconds, while the Worker aborted every APIS call at 20 seconds and the
  browser aborted at 25 seconds. The release path then attributed the upstream
  failure to the learner: a second failure returned
  `evaluator_retry_exhausted` with the remainder of the ten-minute learner
  window (observed 478 seconds). That server-owned failure stranded the study-
  guide stage and therefore kept downstream structure and author-question
  controls locked.
- This candidate gives `taskType=feedback` a separate 45-second Worker budget
  and a 55-second browser budget while retaining `thinkingLevel=medium`.
  Evaluator timeout, upstream 5xx and invalid upstream JSON now move the exact
  mutation into a 15-second evaluator-owned cooldown marker that is excluded
  from learner resource/global capacity. The same answer can retry after that
  short cooldown. The response remains structured
  `learning_evaluator_unavailable` 503 and cannot write false interaction,
  evaluation, outbox or Queue evidence. Only genuine learner window capacity
  returns `learning_submission_rate_limited`; the former
  `evaluator_retry_exhausted` contract is retired.
- Focused verification passes evidence 63/63, study-guide frontend 27/27,
  Worker/source syntax and `git diff --check`. Exact Node 24.18.0 and 22.21.1
  complete gates each pass 245/245 TAP tests with zero skip and zero fail, plus
  the non-TAP first-read, annotation, mobile-touch, source and staging checks.
  Both runtimes verify all five study-guide PDF/extraction receipts and the
  same 693-file / 75,196,340-byte textbook-page subset against the tracked
  inventory. A bounded 20-request
  feedback/medium probe produced 19 valid grounded responses and one transport
  `TypeError`; successful-response p95 was 24.401 seconds and the maximum was
  25.908 seconds, below the 45-second Worker budget. Five low-thinking samples
  included one invalid response, so `medium` remains the quality authority.
  The checksum-fixed formal artifact passes both runtimes: 1,223 files /
  164,458,961 bytes, projected aggregate
  `520aabbb9a462c3b18d491aa1163b37cba0e05b50aceec2c18463b4f692cee55`,
  artifact aggregate
  `31f5a020549387589336ecd6be29bea5416c166084672b411024c9f00ae94101`
  and marker SHA-256
  `870ae05d50a41a98cc44355277416d70a0cd7c9987e768c8cf81d65527aee3ae`.
  Authenticated production acceptance remains pending deployment authorization
  and is not a completed claim.
- The repair preserves the already-reviewed same-page first-read/checkpoint
  rerendering and server-derived multi-turn formal dialogue. It changes no
  route, binding, schema, migration, direct D1 data, Queue, APIS, User Center,
  App/native pointer or shared-hub configuration: this remains a leaf-only
  `no-new-capability` change with those dependencies `verified_no_change`.
- The existing external executor is frozen to source `fa93ca8` and must not be
  edited or reused for a different SHA. After merge and exact-main artifact
  verification, production may change only through a new, separately reviewed,
  one-use YW-Pages-only executor bound to the exact merged SHA and rollback
  `619024c7`; direct checkout upload remains forbidden.

## 2026-08-22 lesson 1474 staged-loop recovery source closeout

- PR #20 merged the reviewed runtime source as
  `ef6272778db1dd3cfed227b47ac4cf17163eba3f`; its exact-head Actions run
  `32623520208` passed Node 24.18.0 in 1m12s and Node 22.21.1 in 1m16s.
  PR #21 synchronized this source/production boundary in project documentation.
  Production is unchanged at
  Pages deployment `619024c7-a261-405b-a13f-8581a90111ac`, source
  `16b8277afdf32618043703de4eb9b4098858b888`; the merged repair has not been
  represented as live.
- Classical first-read had a post-commit UI ordering boundary: host storage or
  ancillary progress synchronization could throw before the annotated-text
  action rendered, so reload appeared to repair an already committed source.
  Critical rendering now precedes ancillary synchronization, storage failures
  are contained, ancillary renderer failures cannot replace an already visible
  annotated text, POST and authoritative state readback are bounded through
  response-body consumption, and an
  exact submitted lesson/text-version/digest readback unlocks in place without
  converting an uncommitted or mismatched attempt to success.
- Study-guide answers persisted the transient `submitting` flag. A killed tab,
  owner-scope transition or request that never returned could therefore restore
  a permanent `正在進行來源端評閱…` state. Stored snapshots now normalize an
  interrupted submit to a retryable `pendingSync` receipt while preserving its
  mutation ID, answer and reference-reveal time. The browser request is bounded,
  including a response body that never finishes; all exit paths clear the
  spinner, and an unavailable evaluator returns the
  existing structured 503 contract without writing false interaction,
  evaluation, outbox or Queue evidence.
- Completing the last active study-guide item already recomputes the vocabulary
  checkpoint. With the stale submit repaired, the same page now rerenders the
  structure, evaluation and author-question controls as soon as vocabulary,
  study-guide vocabulary/syntax and first-read corrections all converge; no
  reload is part of the contract.
- Formal structure and author-question stages were repeated one-shot checks,
  not conversations: only the current input reached APIS and the UI replaced
  the previous result. The Worker now derives a student/resource/interaction-
  scoped transcript from the existing evidence ledger, includes at most four
  prior turns in the next evaluator prompt and returns at most six turns to the
  browser. The UI presents those turns as a continuing dialogue; idempotent
  replay does not create another turn, and a later lower score cannot relock an
  already completed checkpoint. Author/coach labels, true attempt numbers,
  the six-turn display window and latest-turn accessibility focus now share
  the same authority. A formal request is not sent if its retry receipt cannot
  first be persisted. Lessons with no authoritative author use a text-reading
  coach instead of falsely impersonating an author. The 88
  unpublished local-practice lessons remain local and do not call APIS.
- Identity discovery is now an explicit mutation boundary. Before the exact
  owner is resolved, reading position, font preference, lesson-open evidence,
  first-read callbacks and every check-stage control remain inert or
  anonymous-local; no ownerless mutation can later be rebound to another
  student. Session lookup, owner discovery and every shared-state owner check
  and mutation have a 12-second full-promise bound and retry in place. Identity/
  lesson generations discard stale A→B→A callbacks and reload the visible
  lesson from the current authority; replacing the identity object for the
  same owner atomically carries its pending reading/font mutation into the new
  generation, while changing owner still discards it.
- A real authenticated production run using the configured student environment
  completed lesson 1474 from submitted first read through 12/12 vocabulary,
  3/3 corrections, 19/19 active study-guide items, evaluation, structure and
  author-question. The old production exposed one generic study-guide 500 and
  a structured evaluator 503, and its repeated formal turns contained no
  conversation transcript; those observations reproduce the repaired paths.
  The final study-guide completion removed every downstream lock on the same
  page. No test account identifier, cookie, answer text or raw learner record
  is retained in this repository.
- The final candidate passes, on exact Node 24.18.0 and 22.21.1, first-read
  30 lessons/102 paragraphs, study-guide frontend 27/27, evidence 62/62,
  local-progress 24/24, learning-manifest 11/11 and the shared-state browser
  contract. Both complete `precontent:check` runs passed, including trusted-
  touch mobile 13/13, Reading 74/74, native projection 22/22 and formal staging
  5/5. Both runtimes verified all five PDF/extraction source receipts. The
  native-page gate used a disposable 693-file / 75,196,340-byte subset fetched
  from the exact tracked live public URLs and checked file-by-file against the
  canonical inventory; the canonical Drive token returned `invalid_grant`, so
  this run does not claim a fresh archive readback. Independent final source
  and UI-state reviews reported no remaining P0-P3.
- A clean detached rebuild from default main after the documentation merge reproduced the
  checksum-fixed formal artifact: 1,223 files, projected
  aggregate `3eee253710281c30747e7ba6570f8da6cf0ef080836096b5aea8cbf6c336f0f1`
  and tracked artifact-manifest aggregate
  `4c46462b0798048ce69eac8b5c0ba2691d9979af41388d2299e7738a3b172f06`
  over 164,456,389 bytes. The release marker and tracked manifest file hashes
  are respectively `a53b53fda4908d2380a6c2eda104057b2cfa01c376edf735b3de16445fc40455`
  and `7333bb8bb23007b5291b5eed08491a2bdc392ed57db3364c96d1a7a7c4e4ef36`.
- This is a leaf-only `no-new-capability` change. It adds no migration, direct
  D1 administration, route, binding, Queue/APIS/User Center configuration,
  learning-manifest membership or native/App pointer change. User Center,
  APIS, Queue and Companion are `verified_no_change` consumers.
- Production release is currently fail-closed after merge and exact-main
  checksum-fixed artifact creation. Project policy permits Pages deploy and rollback only through an
  independently reviewed external UC+YW executor; the current external
  workflow is explicitly source-only and exits before credentials, and no
  callable reviewed rollback path has been demonstrated. Manual Pages upload,
  raw `site/` upload, policy bypass and relabelling the dormant executor are
  forbidden. A separately reviewed executor activation and rollback readback
  are required before this candidate can become production.

## 2026-08-22 mobile and learning-stage production closeout

- PR #18 merged as canonical source
  `16b8277afdf32618043703de4eb9b4098858b888`; GitHub Actions run
  `32607440011` passed the exact Node 22.21.1 and 24.18.0 jobs. A second clean,
  detached checkout of that merged SHA passed the complete Node 24.18.0
  `precontent:check`, verified all five study-guide PDF/extraction receipts and
  rebuilt the formal 1,223-file Web artifact. Its projected aggregate is
  `223f05a5aa6333ba3e4be61f04aafc00afafac98359d979a3d1c942678d2e724`
  and tracked artifact-manifest aggregate is
  `c744b7ac352c11b5cea45377ce297d69d4a3b142027a768bcb59dbf76bcd98b1`.
- Production is now Pages deployment
  `619024c7-a261-405b-a13f-8581a90111ac`, branch `main`, exact source
  `16b8277afdf32618043703de4eb9b4098858b888`, with atomic URL
  `https://619024c7.yuwen-course.pages.dev`. The immediate rollback is the
  previously verified deployment `6426b70e-d39b-4ba9-898b-0f5e7a1c3859` /
  source `26f126b`; `581a0180-2085-4960-8cd0-4aee17cb2abd` remains the next
  older anchor. No direct D1 command or migration, Queue/APIS/User Center
  configuration change, route, binding, schema or native/App pointer mutation
  occurred; the authenticated readback retained the existing identity-
  reconciliation boundary.
- Custom-domain and atomic readback both returned HTTP 200 and byte-identical
  `app.js`, `classical-first-read.js` and lesson manifest assets. The live
  learning-health receipt is healthy. Real trusted-touch checks passed 7/7 at
  390x844 and iPad 1024x768, including height-only viewport changes and the
  wide-to-compact close control.
- In an existing authenticated browser, live lesson 1727 read its submitted
  first-read source, displayed 3 marked difficulties and 13/13 vocabulary,
  and exposed both unlocked local-practice stages with zero console errors.
  No new learner submission was created for acceptance. The exact
  commit-then-error same-page transition is instead covered by the executable
  authoritative-readback controller, including submitted, uncommitted and all
  three authority-mismatch branches. In a fresh anonymous browser, both local
  question types on lesson 1693 saved their self-check result without any
  `/api/interaction-check` request or completion claim; formal lesson 1497
  remained login-gated. Live taxonomy and manifest readback preserve the
  symmetric 189 = 101 formal + 88 local split.
- The next action is normal monitoring only. If the custom host, first-read
  authority, 1727 local path or 1497 formal path regresses, roll back to
  `6426b70e-d39b-4ba9-898b-0f5e7a1c3859` and rerun the eight-point standard in
  `docs/VERIFICATION.md`.

## 2026-08-22 mobile and learning-stage repair candidate

- The task-owned candidate is branch
  `codex/yw-mobile-phase-formative-fix-20260822`, based on canonical main
  `d7efad85e435f2d1618538433dc0156beb7227af`. A fresh Cloudflare readback on
  2026-08-22 still names production deployment
  `6426b70e-d39b-4ba9-898b-0f5e7a1c3859` / source `26f126b`; the immediate
  rollback remains `581a0180-2085-4960-8cd0-4aee17cb2abd` / source `04ca518`.
- Mobile atlas scrolling was not blocked by the scroll container. The drawer
  had `overflow-y:auto`, `touch-action:pan-y` and accepted trusted touch input,
  but a global `resize` handler closed it whenever width was at most 1180px.
  Safari toolbar, keyboard and dynamic-viewport height changes therefore
  closed the drawer during an ordinary swipe. The candidate closes only on an
  actual media-query transition from wide to compact; height-only changes now
  preserve the open drawer.
- The classical first-read source session commits before its compensating
  learning-evidence write. A post-commit evidence error or ambiguous response
  therefore returned non-2xx after the source was already submitted. The UI
  treated every non-2xx as an uncommitted attempt and stayed on the first-read
  gate, while reload read the committed source state and unlocked correctly.
  The client now performs one authenticated authoritative readback on a failed
  submit and unlocks in place only when the authoritative lesson ID, text
  version and text digest all match and that exact source is confirmed
  submitted; an actually uncommitted or mismatched attempt stays retryable.
- All 189 student-visible lessons render the structure and author-question
  stages, but the frozen formal A+ manifest publishes those interactions for
  only 101 selected-volume lessons. The other 88 lessons, including
  `lesson-1727`, previously reached the formal evidence resolver and failed
  before APIS or D1 with a generic 502. The UI now classifies manifest-listed
  questions as formal and the other 88 as explicit local practice. Local
  practice is disabled until identity ownership is resolved, then makes no
  evaluator request and no D1, Queue or User Center write. Stale authenticated
  clients receive stable HTTP 422 `learning_resource_not_published` after the
  existing identity reconciliation but before APIS or any formal interaction,
  evaluation, reservation, outbox or Queue write. The existing 101-lesson A+
  denominator is unchanged. A lesson completion that depends on local practice
  is UI-only and cannot emit the hidden `lessonCompleted` evidence event.
  Lesson 1727's structure anchor also skips its title, source label and map
  caption before selecting正文.
- This is a `no-new-capability`, leaf-only Web correction. It changes no route,
  binding, migration, schema, D1 row, Queue setting, User Center contract,
  learning-manifest membership, stable native-content pointer or Companion App
  contract. Source rollback is an ordinary revert; production rollback is the
  recorded Pages deployment above. The native deploy-sync gate remains red for
  any new App-pointer promotion; the reviewed 2026-08-20 Web-only path permits
  a leaf Web release only while the existing stable native pointer and all
  referenced objects remain byte-identical. The exact Node 24.18.0 / 22.21.1
  `precontent:check` and five-file study-guide source verification now pass;
  Reading is 74/74, evidence 56/56, native object checks 22/22 and release-site
  checks 5/5 on each runtime. The formal author artifact contains 1,223 files.
  Independent exact-diff review found no remaining P0-P3 defect or code-level
  release blocker. The production closeout above supersedes this candidate
  status and records the green pull-request checks, clean merged-source build,
  deployment readback and live browser acceptance.

## 2026-08-20 production launch closeout

- PR #16 merged as canonical main
  `26f126bfb38c62b251bbe8815d6ef32c4594bce7`. GitHub Actions recovered for
  this repository during the PR: run `32447617539` passed the exact Node
  22.21.1 and 24.18.0 jobs, so PR #16 has no deferred CI replay debt. The
  complete detached clean-clone `precontent:check` also passed on both Node
  authorities with Reading 74/74, evidence 54/54, native-content 22/22 and
  release-site 5/5.
- Production is Pages deployment
  `6426b70e-d39b-4ba9-898b-0f5e7a1c3859` at that exact source. The immediate
  rollback is `581a0180-2085-4960-8cd0-4aee17cb2abd` / source
  `04ca518767b39b75832740007be11b5b902b0a8c`. The formal 1,223-file artifact
  kept the existing stable native pointer. No migration, route, binding,
  consumer setting or native/App pointer changed.
- Returning-browser and fresh-context live checks both show 189 student-visible
  lessons and open a real lesson without the former immutable-cache helper
  mismatch. The v2 Queue is deliberately open (`delivery_paused=false`,
  modified `2026-08-21T04:48:55.704168Z`); main and DLQ metrics are both zero.
- A normal authenticated UI lesson open created one exact
  `2025-2026 / lessonOpened / release_canary` source event. Source interactions
  advanced 284 to 285 and central YW evidence 277 to 278. UC took the
  `mapped_accepted` admission branch and stored one durable accepted,
  non-scoring, null-policy, all-null-numeric reading evidence row. Existing
  quarantine stayed five, credit stayed zero, and the authenticated weekly
  reading/A+ projection was unchanged. After the designed 15-minute source
  receipt lease, a normal health drain reconciled the source outbox to
  `central_disposition=accepted` with a receipt timestamp; no manual database
  update was used. This proves transport only; it does not claim that September
  scoring has a real sample.
- APIS direct readback with the exact YW headers returned HTTP 200 in 4,118 ms.
  The local evaluator outage path remains a friendly retryable 503 with no
  false ledger/outbox write. The next production action is the read-only
  2026-09-01 first-real-scoring-event check after the academic-year handoff;
  one-shot Codex heartbeat `yw-9` is active for 00:05 Asia/Shanghai and has no
  mutation authority.

## 2026-08-20 Web launch-readiness correction

- The current production alias is Pages deployment
  `581a0180-2085-4960-8cd0-4aee17cb2abd` at canonical source
  `04ca518767b39b75832740007be11b5b902b0a8c`; it is also the rollback anchor
  for this candidate. A real browser with previously cached immutable assets
  fails before loading the lesson catalog because `site/index.html` kept the
  July `vocab-progress.js` cache key after the file added the formal vocabulary
  authority API. The resulting mixed generation throws
  `formalVocabularyResourceKeys is not a function`. The candidate replaces all
  five mutable local entry-asset labels with the first 16 hex characters of
  their tracked source asset SHA-256 and adds an executable gate that fails
  whenever source bytes and HTML cache authority drift again.
- A normal `lessonOpened` UI request previously carried an empty
  `lessonPhase`, while the already-published pre-activation transport canary
  accepts only `release_canary`. The direct interaction handler now derives
  that phase from server time only during
  `[2026-08-11T16:00:00Z, 2026-08-31T16:00:00Z)` and clears it for lesson opens
  outside the window. Browser phase input cannot create or extend the canary.
  The event remains `trace / none / non_scoring` with null numeric results and
  cannot award credit, change a score snapshot, alter A+ progress or issue F.
- A direct APIS `feedback / medium` diagnostic with the exact YW Origin and
  project headers returned HTTP 200 in 13.392 seconds. The production 20-second
  evaluator boundary remains intentionally bounded, but an APIS timeout,
  invalid model JSON or invalid normalized assessment now releases the exact
  durable submission reservation and returns retryable HTTP 503 with a
  15-second `Retry-After` and a student-safe message. It creates no learning
  interaction, evaluation or outbox receipt. A reservation-release failure
  remains a hard error, and the existing second-attempt exhaustion stays 429.
- This is a `no-new-capability` Web correction: no schema, migration, D1 data,
  Queue state, route, binding, source manifest, scoring policy or native/App
  pointer changes. Source rollback is a normal revert. Production rollback is
  the recorded Pages deployment above. The task-owned author checkout passes
  the complete `precontent:check` under exact Node 22.21.1 and 24.18.0,
  including Reading 74/74, evidence 54/54, native-content 22/22 and release-site
  5/5 on each runtime. The five external study-guide PDF/extraction byte and
  page receipts also pass. The formal 1,223-file Web artifact is current at
  aggregate SHA-256
  `96080e7e8eff4e7899e268394b055aef453a39a1980041c506e7f72f6f01c2f9`;
  it preserves the exact existing stable native pointer and excludes every
  candidate/historical native tree. The exact candidate was subsequently
  verified, merged and deployed; the production closeout above supersedes this
  pre-release status without rewriting the historical candidate evidence.

## 2026-08-20 server-authority hardening Draft candidate

- This source-only candidate is branch
  `codex/yw-server-authority-hardening-20260820`. PR #12 was merged unchanged as
  canonical main `10177b360077ef1347db531c14ca287757ef2d8f`; this branch now
  contains an ordinary, non-force merge of that exact main. Conflict resolution
  preserves PR #12's deterministic zero-APIS blueprint, bounded evaluator retry
  and native `getNativeFormativeMastery` routing together with every PR #14
  authority, CSRF, catalog and retired-discussion correction. PR #14 remains a
  Draft until the combined tree rebuilds, passes both exact Node authorities and
  receives a fresh exact-head independent review.
- Hostile regression against the unmodified base proved that an authenticated
  browser could set `submissions.ai_score`, `ai_verdict` and `source` directly,
  and that a syntactically valid but catalog-absent lesson could create both a
  reading submission/star and a semantic learning interaction. Independent
  P0/P1 review then proved three further release blockers: a deduped legacy
  browser score could remain in `MAX(ai_score)` and be relabelled `live`;
  first-read helpers could mutate D1 before, or without, authoritative catalog
  resolution; and `/api/lesson-blueprint` could spend APIS capacity and seed a
  week-long public cache from browser-provided title/excerpt. The retired
  discussion POST was also an unauthenticated GitHub write proxy. Those paths
  violated the existing server, data and cost-authority contracts.
- A later independent review reopened this Draft with four additional P1
  classes. `/api/interaction-check` still trusted browser `mode` and `authors`
  in the scoring prompt; ten cookie-authenticated mutation routes accepted
  missing/foreign Origin and non-JSON requests; pull-request CI did not execute
  the changed blueprint or Reading API suites; and the verification manual
  presented a disposable page fixture as a durable command. Tests first proved
  all four failures against the prior Draft head.
- The browser now gives `/api/reading/submission` only its three words and the
  durable `contextWords` source-event reference. The Worker derives score and
  verdict only from the same student's, same lesson's, same three words'
  `source_ai_assessment`; a missing, cross-user, cross-lesson, wrong-interaction
  or word-mismatched event fails HTTP 422. Browser `aiScore`, `aiVerdict` and
  `source` fields are ignored, and `source` is derived only from the local test
  seam versus production runtime. An unassessed dedupe clears any legacy stored
  score/verdict, and constellation/detail/history views derive score authority
  only from same-student `contextWords` + `a_plus_gate` +
  `source_ai_assessment` ledger rows whose normalized three-word set intersects
  an actual submission. Legacy `submissions.ai_score` is no longer a read or
  brightness authority, and lesson history projects `source` from the current
  trusted runtime instead of returning the old browser-writable column.
- Lesson fallback remains available in `getLessonMeta` / `getLessonData` for
  read compatibility. Every current lesson-bearing mutation route instead
  resolves the exact lesson from `site/data/manifest.json`; all four first-read
  mutation handlers do so before their helper can touch D1. Lesson blueprint
  title/block/excerpt now come from the hydrated authoritative lesson, while
  mode/genres come from `site/data/literary-taxonomy.json`. The endpoint returns
  the source-deterministic blueprint with `Cache-Control: no-store`; it makes no
  APIS call and does not read or write the runtime cache. An absent lesson fails
  HTTP 400 and missing authoritative taxonomy/content fails HTTP 503, both with
  zero APIS/cache side effects. The removed UI's
  legacy discussion POST is fail-closed HTTP 410/no-store and makes no GitHub,
  D1 or Queue call; discussion GET remains read-only. There is no schema,
  migration, scoring-policy, manifest or semantic-revision change.
- `/api/interaction-check` now ignores browser lesson metadata and derives
  normalized mode, genres, author names and response speaker from the exact
  `site/data/literary-taxonomy.json` row. A missing taxonomy row returns HTTP
  503 before identity resolution, APIS, D1 or Queue. The APIS prompt continues
  to use only the hydrated authoritative title/block/excerpt, and the evidence
  ledger retains only allowlisted student answer fields rather than forged
  title/excerpt/mode/genre/author metadata.
- All ten cookie-authenticated POST mutation routes require exact
  `Origin: https://yw.bdfz.net` and `application/json` before reading a binding
  or resolving identity. An exact-format native authorization header may omit
  Origin but must still use JSON and must subsequently pass the existing exact
  `resolveNativeSession` projection before reconciliation or business work; a
  rejected native session produces no D1, APIS or Queue side effect. The local
  `READING_TEST_SLUG` seam cannot bypass this request gate.
- Exact Node 24.18.0 and 22.21.1 each pass the complete
  `precontent:check`. On both runtimes the combined focused matrix passes 96/96,
  Reading API passes 74/74, evidence contract passes 52/52, blueprint quality
  passes 6/6, native-content passes 22/22 and release-site passes 5/5. Five
  study-guide PDF/extraction receipts verify on both runtimes. After both full
  gates, Node 24 rebuilt the deterministic formal staging and both runtimes
  checked the same bytes: 1,223 files / 164,387,142 bytes, projected SHA-256
  `ac6efa919a516c272209a94e0f078373bbfaabdf5c28766dd188cb0b077ec65e`
  and artifact aggregate SHA-256
  `3fcc42802b5f2478e0cc3ec3ffa720ce7feacff6fe9a14ae17c0dddf32085825`;
  the tracked manifest byte SHA-256 is
  `9ff27ae8abd5b7dcafc503aa493809d2ff4b119cb176bdbf481f9298dda975a6`.
  Pull-request CI executes the exact evidence, blueprint and local-D1 Reading
  suites under both Node authorities before the artifact checks; its combined
  exact-head result remains pending until the branch is pushed.
- The predecessor exact-head `P0/P1=0` review does not cover the merged tree. A
  fresh independent exact-head review is required after rebuild, tests and CI;
  until then the source candidate remains a Draft, not a merge authority.
- Production remains unchanged at Pages deployment
  `18213286-37d1-4b71-80b6-78e8b986ed3d` / source `a97eba7` (full source
  `a97eba7589ed6afa7df30ba4f37f2241a22d90d0`). Its deployed Worker and current
  static interaction assets remain a mixed generation, and live
  `/api/learning/health` remains unavailable. This candidate has not been
  deployed.
- Formal release remains **NO-GO**: on both exact Node authorities
  `check:native-content:deploy-sync` fails closed with `current canonical source
  graph lacks an approved audit receipt`. A separately owned Web/App receipt,
  paired User Center/YW review and authenticated live acceptance are still
  required. This task made no deployment, D1/Queue/User Center/GitHub-discussion
  write, binding/configuration change or student-data mutation.
- This is `no-new-capability`. Source rollback is to revert the exact candidate
  commit and rebuild/check the formal artifact manifest. No production or data
  rollback applies unless a later, separately authorized release occurs.

## 2026-08-15 combined assessment, retry and native formative source draft

- This source-only draft starts from canonical main
  `7c7e1e06bad67b17dfa16a500a64ca2e02ad08c1`. The accepted
  `bdfz-native-auth/1` projection, exact native authorization format and
  stable-user dual-credential gate already supersede the older isolated
  reading-bridge implementation.
- One behavior was not superseded: an exact native request that reaches
  `/api/reading/formative-mastery` must use a native-session-bound RPC rather
  than passing an empty Web cookie to `getFormativeMastery`. The source now
  classifies authorization as absent, non-native, exact-native or malformed
  native-looking. Absent/non-native authorization may use Web
  `resolveSession`/`getFormativeMastery` only with a valid bounded
  `bdfz_uc_session` cookie. A header in the native `Bearer ywat_` namespace
  that fails the exact token shape remains 401 even when that cookie is also
  present. Exact native authorization selects only
  `getNativeFormativeMastery`; a missing selected method remains 503.
- An exact native request with a Web cookie resolves both identities before
  reading reconciliation. Different stable User Center ids remain 401; a
  same-user cookie is only a conflict check and never becomes a mastery-RPC
  fallback. The paired User Center entrypoint must independently expose and
  verify the exact `getNativeFormativeMastery` RPC before any release. This YW
  source candidate therefore remains Draft and undeployed until that separately
  owned User Center contract, hostile tests and shared-hub review complete one
  synchronized transaction; this source handoff does not claim live hub
  readiness.
- This is a `no-new-capability`, no-schema-change and no-data-write source
  handoff. It changes no learning rule, formative denominator, scoring role,
  manifest, App pointer, D1 row, Queue message, Pages deployment or production
  traffic. Source rollback is a normal revert of the exact candidate commit.
- Exact Node 24.18.0 and 22.21.1 each pass the unified focused 85/85 contract
  matrix and the complete `precontent:check`, including Reading API 70/70,
  native-content 22/22 and release-site 5/5. The archived textbook page input
  was supplied through a checksum-verified isolated 693-file / 75,196,340-byte
  subset of accepted archive `2026-08-15-textbook-ai-migration`; all 693 files
  match the canonical page SHA-256 inventory, and no archived or canonical
  source byte was modified.
- The one formal build from the combined tree contains 1,223 files / 164,378,212
  bytes. Its projected aggregate is
  `21485dbc7c0c167925a0f3d56835ee19b379ce413aff23aab4c102b244e1f922`,
  artifact aggregate is
  `ae7c907010f3a148f7b68a3bfc5442220091759202acb85ce5a11e04f742f0a2`,
  tracked manifest byte SHA-256 is
  `48b94d286f50a33f9cb9095e05655f6eba2d4ae712c1adb99f033ac6162339e4`,
  and formal marker byte SHA-256 is
  `dd2c63801c44d266428efa495b6cf872665980a520ea40c21be0ac52045dc07a`.
  The stable App pointer remains
  `a5ccd441deb7b0111517c9c1ec597b98e16a6dac789bd32bff3daa96960285a7`
  with the same 278 receipted native paths. Neither predecessor PR's artifact
  count or digest is accepted as authority for this combined draft.

## 2026-08-20 current production and rollback authority (read-only)

- The canonical `yw.bdfz.net` alias currently serves Pages deployment
  `18213286-37d1-4b71-80b6-78e8b986ed3d`, whose deployment metadata records
  source commit `a97eba7589ed6afa7df30ba4f37f2241a22d90d0`. The previously
  described deployment `8da16237-ac91-47e1-afe2-7843e2d4c8a4` / source
  `0ff5d5604ceefef92c99c07033f1e900d9edaaed` is the verified rollback
  authority, not current production. Neither deployment is canonical source
  main or this combined candidate.
- Production D1 retains migrations 0001--0005 and all historical rows. Live
  reading health remains `reading-schema-v4` with
  `bdfz-learning-evidence-v1`. Learning health advertises the current formal
  e310 source family but still projects formative authority
  `yw-formative-20a7145bd573bbb7` / 1,019 items and explicitly reports
  transport/formative-only activation, no runtime scoring, no A+ effect and no
  persistence claim.
- The v1 Queue remains the rollback producer path. The v2 main and DLQ remain
  paused with no producer or consumer. User Center production remains its v251
  rollback; the existing Web binding is usable for the legacy cookie path, but
  native identity/v2 mastery is not live. No source-only result below changes
  those facts or authorizes a deployment, migration, Queue change, User Center
  change, App publication or student-data write.
- Later sections that call the 2026-08-11 carrier "current production" are
  retained historical receipts. This section is the current live disposition,
  and production remains NO-GO until a separately authorized synchronized
  transaction proves the exact combined source, hub contract, backup/restore,
  v2 delivery and real-account A--F readback.

## 2026-08-15 assessment, bounded evaluator retry and anonymous-AI retirement candidate

> **Superseded on 2026-08-23:** the historical two-evaluator limit below is
> incident evidence only. The current `.002Z` evaluator-owned cooldown at the
> top of this file consumes no learner slot and returns no
> `evaluator_retry_exhausted` result.

- This source-only candidate starts from canonical main
  `7c7e1e06bad67b17dfa16a500a64ca2e02ad08c1`. Single-choice grading now applies
  one fail-closed precedence to the full normalized response: an explicit
  single-choice phrase, exactly one answer-lead letter, or exactly one deduped
  A--D letter in the full response. Multiple distinct letters remain ambiguous.
  The source-owned 46-case fixture corpus locks simplified/traditional wording,
  explanation-letter pollution, punctuation, circled choices and the known
  ambiguous `A项错误，B项正确` tradeoff. Student feedback displays source circled
  glyphs such as `①②④` while comparison stays numeric.
- A first evaluator-stage APIS, parse or normalization failure expires only its
  exact `.000Z` reservation by D1 compare-and-swap. One immediate same-mutation
  retry may reclaim the same source event as `.001Z`; ten concurrent contenders
  still admit one evaluator and the slot count remains one. A second evaluator
  failure expires `.001Z` only for truthful timing and returns
  `evaluator_retry_exhausted`; it never permits a third evaluation. Recording or
  D1 failures do not release a reservation. The exact guarantee is one durable
  YW slot and at most two APIS invocations, not preservation of upstream APIS
  quota.
- Capacity exhaustion and evaluator-retry exhaustion retain the compatible
  `learning_submission_rate_limited` code but expose distinct `limitReason`
  values and the exact `retryAfterSeconds`. Both interaction and study-guide UI
  paths give reason-specific retry guidance without suggesting an immediate
  retry after exhaustion.
- `/api/learning-check` authenticates through the normal My identity path before
  returning its existing retired 410 response. Unused `/api/chat` is retired
  with 410, and the active `/api/lesson-blueprint` now returns the existing
  source-deterministic blueprint without any anonymous APIS call. No IP limiter,
  new binding or mutable request-global state was introduced.
- Pull-request CI runs the learning manifest, evidence, preview-isolation,
  reading-identity, 46-case assessment, both UI retry paths and all 189
  deterministic lesson blueprints on exact Node 24.18.0 and 22.21.1 before the
  formal artifact gate.
  The complete local source gate passes on both exact Node authorities; the
  unified focused matrix is 85/85 per runtime, Reading API is 70/70, native
  content is 22/22 and release-site is 5/5. The rebuilt formal artifact is
  1,223 files /
  164,378,212 bytes with aggregate SHA-256
  `ae7c907010f3a148f7b68a3bfc5442220091759202acb85ce5a11e04f742f0a2`;
  its projected aggregate is
  `21485dbc7c0c167925a0f3d56835ee19b379ce413aff23aab4c102b244e1f922`
  and tracked manifest byte SHA-256 is
  `48b94d286f50a33f9cb9095e05655f6eba2d4ae712c1adb99f033ac6162339e4`.
- No catalog, formative authority, learning manifest, semantic revision,
  schema, binding, route topology, Queue, User Center or App pointer changed.
  This is a `no-new-capability` source correction. It performs no deployment,
  D1/Queue/User Center write, traffic change or rollback; any release still
  requires independent exact-commit review and the external production gate.
- A separately received JSON described as “2026 北京卷语文” remains an
  unverified YW input. Current GKS canonical `master` is
  `c741e66add56d458df37bcf678ba8fec61779645` and its current rolling-five
  catalog is 2022--2026 with 119 items. GKS draft PR #1 remains an open Draft at
  `6f46f96416dd896b2c60e70711fd63ba243fc899`; it is a historical conflicting
  branch, not current source authority. Neither that branch nor a separately
  supplied JSON is a reusable YW derivation or publication authority.
- YW must not import, publish or derive content from the supplied JSON or copy
  question/answer text from the waived live release. A future, separately
  reviewed YW PR may add only a source-pinned, link-only transfer overlay after
  GKS source and live authority are reconciled and the YW gate independently
  has a continuous original paper, two independent sources, per-page and
  per-question visual evidence with crop SHA-256, independent Codex answers,
  dual sign-off and publication-hash binding. GKS remains the evidence owner;
  no YW scoring event, D1/Queue write, User Center or App change is authorized.

## 2026-08-14 dedicated precheck project correction

- The primary `yuwen-course` Pages project again gives every preview only
  `yuwen-reading-db-preview`: it has no User Center service binding and no
  Queue producer. Pages applies `[env.preview]` to all preview deployments, so
  adding the production-capable `YuwenEvidenceIdentity` entrypoint there would
  expose it to historical preview code rather than only one reviewed branch.
- `wrangler.precheck.toml` defines a separate Direct Upload project named
  `yuwen-course-foundation-precheck`. Only that new project may bind the
  preview D1 and `bdfz-user-center#YuwenEvidenceIdentity`; it has no Queue,
  production D1, custom domain or production traffic authority. The external
  executor must prove the project had no prior deployments, deploy exactly one
  reviewed write-disabled artifact and read back the exact bindings before the
  controlled Queue/RPC precheck.
- The preview D1 is currently through migration 0004. Its additive 0005 apply
  and ledger/schema/integrity/watermark readback must be a separate journaled
  phase from production YW 0005 before the precheck project may be used.
- No learning rule, score, catalog, artifact byte, App pointer, D1 row, Queue,
  Pages deployment or User Center source changed. Production remains disabled
  until the external executor completes its separately journaled gates.
- Pull-request CI now includes the three preview-binding hostile checks alongside
  the existing 41 learning-manifest/evidence checks, for 44 current focused
  checks on each exact Node authority.

## 2026-08-13 structured-error and recovery closeout candidate

- The generic `/api/learning/interactions` route now preserves the exact
  `classical_first_read_required` or
  `classical_annotated_reading_required` prerequisite, HTTP 422 disposition,
  non-retryable disposition and null timed-retry boundary. Timed submission conflicts keep
  their exact `retryAfterSeconds`; the browser evidence bridge returns these
  structured fields instead of collapsing them into `unavailable`.
- A route-level hostile test now forces the study-guide catalog cache to the
  prior digest while the formative cache observes the next digest. The Worker
  performs exactly one catalog reload, returns
  `study_guide_catalog_changed`/409, and makes zero APIS, learning-ledger,
  outbox or Queue writes.
- The exact canonical User Center SHA is supplied by the UC strong-workspace
  audit pin at review and release time. That audited source owns the hourly
  `scheduled()` source-health probe and calls the exact
  `https://yw.bdfz.net/api/learning/health` route. A request-context test now
  awaits that route's existing `ctx.waitUntil(drainEvidenceOutbox(...))` path
  through a monotonic `pending_mapping` to `accepted` receipt. YW remains a
  Pages project and adds no Cron Trigger or new runtime recovery mechanism.
- This candidate changes no scoring rule, catalog byte, formative authority,
  D1 row, Queue, Pages deployment, User Center source or App content. The App
  pointer remains byte SHA-256
  `a5ccd441deb7b0111517c9c1ec597b98e16a6dac789bd32bff3daa96960285a7`.
- Exact Node 24.18.0 and 22.21.1 each pass the complete
  `precontent:check` and the focused 41/41 structured-error, cache-skew and
  recovery set. The UC strong-workspace audit-pinned source-health suite passes
  6/6 on both Node authorities. This is a `no-new-capability` change: the
  existing Pages request context, D1, service binding and Queue contracts are
  unchanged.
- `.github/workflows/learning-contract-ci.yml` adds the repository's first
  read-only PR check: the exact Node 24.18.0/22.21.1 matrix runs the same 41
  focused source-contract tests, then builds and checks the formal Web artifact
  against the tracked checksum manifest with `contents: read` only. It has no
  deploy, Cloudflare credential, D1 or Queue step; the full local
  `precontent:check` remains the heavier release-source gate.

## 2026-08-13 scoring-correctness source candidate

- The current 241-item study-guide catalog remains structurally stable, but
  eight source prompts whose PDF review receipts omitted visible answer choices
  now reproduce those choices exactly. The content-addressed task authority is
  therefore `yw-study-guides-eae416d57be24516` (193 active / 48 tombstones),
  and the corresponding formative authority is
  `yw-formative-65a150df80285f4e` (1,021 items / 115 lessons / 48 tombstones).
  A future content update must mint new catalog and task-pool digests; it does
  not silently change the annual My scoring policy.
- Deterministic grading now reads only the answer lead, supports circled
  source choices, and handles quotation, colon, bracket, dash, ellipsis,
  punctuation and sentence-segmentation tasks without sending them to AI.
  Explanation prose can no longer smuggle another option letter. Open-response
  normalization preserves a genuine zero and rejects malformed or incomplete
  model output instead of inventing 60.
- Every `/api/interaction-check` evaluation now requires a User Center identity
  and reserves its durable per-user/resource slot before calling APIS. The same
  mutation cannot trigger a second evaluator; an evaluator failure still
  consumes the bounded slot, and the response reports the exact remaining
  window rather than prompting an immediate retry loop. The browser retains
  that mutation ID until a terminal durable receipt, so an explicit retry
  queries the same reservation rather than paying for another evaluator. APIS calls have a
  20-second abort boundary. The untracked legacy `/api/learning-check` scoring
  path is retired with HTTP 410.
- The Worker validates study-guide catalog digest plus semantic revision
  against the formative manifest before reservation/write, reloads both caches
  together once, and then fails closed on drift. Pages preview identity uses
  the exact `USER_CENTER_EVIDENCE` service binding and cannot reuse a cached
  production identity or fall back to public `/api/me`.
- No Pages deployment, D1/Queue write, UC mutation, Android pointer movement or
  production traffic change was performed by this source candidate. The
  foundation pointer remains byte SHA-256
  `a5ccd441deb7b0111517c9c1ec597b98e16a6dac789bd32bff3daa96960285a7`.
- Exact Node 24.18.0 and Node 22.21.1 each passed the complete
  `precontent:check`; the defect-focused matrix passed 61/61 on each runtime,
  Reading API passed 70/70, native-content passed 22/22 and release-site passed
  5/5. Formal Web-only artifact generation, commit/push and live readback remain
  separate release gates.
- Clean external checkouts no longer require the ignored, non-shipping
  `site/data/cache/` snapshot merely to prove removed lessons are absent. When
  that local developer cache exists it is still checked; formal staging keeps
  the entire prefix excluded and the release artifact remains content-addressed.

## 2026-08-13 external-executor release boundary

- Checkout production and rollback entrypoints are disabled. `package.json`
  deliberately exposes no `deploy` or `predeploy` script; local commands may
  build and verify immutable artifacts only.
- The first production wave is bounded to User Center plus YW. It may run only
  through the independently reviewed external executor after exact commits,
  fresh D1 backups, Queue topology, rollback anchors and live preflight pass.
  This does not claim fleet completion: the remaining source adapters stay
  withheld until their own versioned contracts and authenticated acceptance
  are verified.
- The foundation artifact deliberately preserves the live/Android pointer
  `yw-3e77f0f7ffa5d042a6d06763`, byte SHA-256
  `a5ccd441deb7b0111517c9c1ec597b98e16a6dac789bd32bff3daa96960285a7`.
  The stale `yw-82a4...` receipt is not a release authority; current native
  inputs must be regenerated and pass public readback plus physical-device
  acceptance in a later Web/App transaction before any pointer move.
- No Pages deployment, Queue/D1 write, traffic change or rollback was performed
  by this source update.
- The exact formal foundation artifact contains 1,223 files / 164,368,564
  bytes with aggregate SHA-256
  `10144eec24d73e63fe51f271b6d200cf193e504a658f5738c4e258f42053e8be`;
  its tracked manifest byte SHA-256 is
  `e136b867d77c5fdcda6b6698a7e33e745350c2cbfd27fb05964ca82b6cab9a6f`.

## 2026-08-12 e310/v2 User Center source-contract candidate

- This isolated, source-only candidate makes the current Web manifest the
  explicit 2026–27 YW producer contract. It has 869 fully mapped resources:
  768 eligible `performance / a_plus_gate` units and 101 `evaluation`
  resources that remain visible but non-scoring. The annual requirement is
  fixed at 692 distinct `canonicalUnitId` credits and does not grow when the
  live task pool later adds a mapped release.
- Each formal event now uses `bdfz-learning-evidence-event-v2` with
  `schemaVersion: 2` and carries `contractVersion`, `sourceReleaseId`,
  `canonicalUnitId`, `resourceVersion`, `mappingVersion` and a source attempt
  identity. These preserve a real revised attempt while User Center dedupes
  Web, Android and resource revisions at the annual canonical-credit layer.
- The Web producer emits only e310/v2 for `2026-2027`. User Center retains a
  transition adapter for immutable b530/v1 evidence in `2025-2026`; it is
  historical-only and cannot enter the new-year numerator or denominator.
  Unknown future contract years withhold rather than falling through to F.
- Android remains a formal-resource client of this same Web source graph and
  shared User Center ledger. This candidate changes no Android inventory,
  package, release pointer or client-specific denominator.
- Evaluation and every other source fact remain unable to claim `weight`,
  `grade`, `points`, bands or source caps. Unknown releases/mappings must be
  durably held outside scoring until the central contract is activated.
- Additive D1 migration `0005_learning_evidence_central_receipts.sql` separates
  Queue transport (`pending`/`enqueued`) from the authoritative User Center
  disposition. The source outbox keeps unresolved v2 envelopes durably,
  re-emits stale rows after a transport failure, and stops re-emitting once a
  central `accepted`, `pending_mapping`, or `quarantined` receipt exists.
  `pending_mapping` continues to be polled and can advance to `accepted`
  or `quarantined` without another Queue send. Receipt updates compare and
  swap the exact previously read central disposition and count success only
  from D1 `changes=1`, so a stale pending poll cannot overwrite a concurrent
  terminal decision. Historical v1 rows are preserved and are never silently
  rewritten or sent into the v2 Queue.
- YW remains a Pages project. Pages cannot own a Cron Trigger or Queue
  consumer, so recovery is driven by ordinary authenticated interactions and
  the learning-health request that User Center probes hourly. The UC Worker
  owns the v2 main/DLQ consumers, bounded scheduled replay, and append-only
  replay receipts. Learning health projects only privacy-safe aggregate counts.
- After migration 0005, reading health is `reading-schema-v5` and requires the
  v2 recovery index. Before that migration, the candidate health check
  deliberately returns unavailable rather than claiming a usable outbox.
- No Pages deployment, Queue write, D1 migration, User Center release or App
  publication was performed. The production facts recorded in
  the following sections remain unchanged until the paired guarded release is
  separately authorized and read back.

## 2026-08-12 A+—F / App synchronization candidate

- The 723 student-visible active vocabulary questions now have one explicit
  authority split derived from `site/data/learning-manifest.json`: 382 exact
  questions remain formal source-evidence items and 341 remain available as
  local practice. Local-practice answers use the same mastery interaction but
  never call the source endpoint or claim evidence sync. This preserves every
  student question and the existing formal A+ denominator.
- Candidate branch `codex/yw-a-f-evidence-20260812` adds an exact native
  bearer identity path and exposes the current YW A+ activation receipt beside
  the already-live formative health receipt. The source manifest and scoring
  policy are unchanged; eligibility is still computed on the server.
- Android content generation now emits exactly 189 student-visible lessons and
  validates the two hidden Web records without bundling them. Candidate semantic
  digest is `sha256:82a4f9f2b5da4d1df4814db301c40a079a2ddcff03c3ac939a8ce4f9801199b3`.
- Historical anonymous interaction feedback remains local and cannot advance a
  checkpoint. New AI interaction evaluation requires authenticated My identity
  and an accepted durable source-evidence receipt; anonymous evaluation is no
  longer generated.
- Production remains the 2026-08-11 deployment below until the User Center
  native flags, Worker version, Web deploy and native release all pass their
  own guarded gates. No D1 row or production traffic is changed by this source
  checkpoint.
- The authority-split follow-up is source-only on
  `codex/yw-vocab-authority-20260812`; it has not been deployed and changes no
  D1 row, Queue message, User Center contract or App release pointer.
- The same source branch now projects the exact 30 classical first-read assets
  (102 paragraphs) into the immutable native-content graph. Every projected
  lesson retains the Web `textVersionId`, `textDigest`, UTF-16 offset unit and
  paragraph keys, with a receipt-bound native index and per-lesson object.
  This is a blocked development candidate only: the tracked stable pointer and
  formal 382-question inventory are unchanged. `node --test
  scripts/test_native_content.mjs` passes 22/22 locally; a clean Web commit,
  Pages deployment receipt, current native-content review and stable promotion
  remain release gates.

Package: `0.2.1-evaluation-nonscoring`. The deployed Web carrier is commit
`a97eba7589ed6afa7df30ba4f37f2241a22d90d0`, contained by current GitHub `main`.
Production serves Pages deployment
`18213286-37d1-4b71-80b6-78e8b986ed3d` at `yw.bdfz.net`; it was deployed at
2026-08-11T16:25:28.112875Z. The current override below supersedes the retained
2026-08-09 candidate/release narrative.

## 2026-08-11 Web reading finalization

This section is retained as the 2026-08-11 release receipt. Its former
"current production" wording is superseded by the 2026-08-15 rollback
authority above.

- Students can use 189 lesson units. The source manifest retains 191 records,
  including two hidden system records; all 189 student-visible pages use one
  masthead: the redundant `先找方向` label is gone while `起始` remains with
  the lesson title and portrait. The owner-scoped local step indicator is
  collapsed beside the portrait instead of occupying the reading column. New
  readers default to 126%; stored local or remote font preferences still win.
  The atlas label and progress denominator derive from the 189 student units,
  while the two hidden system records cannot be opened by direct hash. A valid
  explicit lesson URL takes precedence over anonymous remembered history.
- All 30 classical lessons now require two consecutive reading stages. After
  the immutable `起始 · 無注疏初讀`, the submitted no-note reading remains
  visible beside source-bound learning tips and the annotated canonical text.
  Inline notes begin hidden, use numeric superscripts, type once, collapse on
  repeat click or Escape, and restore focus. Across 191 reader documents all
  2,933 annotation references bind to the preceding visible character or word.
  Vocabulary and vocabulary/syntax study-guide work unlock only after the
  student explicitly acknowledges the annotated reading; the server enforces
  the same non-scoring receipt gate and supports exact mutation replay.
- Student-visible `bdfz.yuque.com` links are removed. Nine WeChat article URLs
  project through exact `wx.bdfz.net` archive mappings. Every supported
  document, image, audio, video or iframe preview can expand to the full-page
  dialog and shrink back with focus restored. After deleting E01, the 16
  permanently unavailable resources and the separately confirmed-dead
  Bilibili item and the empty exact Sichuan gazetteer `content_30068` page, the
  fallback audit covers 351 page resources: 334 have
  reviewed screenshots, 11 use an already verified direct presentation, and
  6 stop embedding while keeping the original link because an external
  condition remains. The screenshot set includes 49 reviewed authenticated
  captures (22 `ctext.org`, 27 `forum.rdfzer.com`). There are 328 unique WebP
  files and 12,795,016 logical screenshot bytes; manifest SHA-256 is
  `30193e813611eb5e9ec09e2da99f81e5bca50597ed8b16839097eb70458333af`.
  Deleted resources are absent from the Web projection, preview registry and
  screenshot manifest; no permanent/remove blocker remains.
- Preview registration remains exact-target and fail-closed: 538 targets, 118
  redirect targets and 75 hosts with digest
  `sha256:887931515ae55b93d579a6892b5146ef68466c1e2c3ae5ed0c8022e00f2e84b7`.
  Seventeen approved BDFZ exact roots load the real remote sites in both card
  and full-page modes; safe QX figure fragments preserve their remote route.
  All 17 Wikisource and 99 exact Google Sites targets are screenshot-first;
  five reviewed YouTube resources are directly playable after an explicit
  student click. `content_22151` remains as a separate exact source.
  Arbitrary sibling paths and every `bdfz.yuque.com` URL remain forbidden, and
  `xue.bdfz.net` is absent from student resources and all preview authorities.
- Every one of the 189 student lessons now has a unique structure question
  tied to a reviewed focus or a literal text anchor and to the lesson's mode.
  The runtime rejects author impersonation and the generic
  `我是／抽掉／換序／最關鍵的材料` templates before caching.
- The study-guide catalog remains 241 items in 16 lessons, now 191 active and
  50 inactive/tombstoned (`yw-study-guides-9cb5500f46333aac`). The formative
  manifest is `yw-formative-20a7145bd573bbb7`, 1,019 items in 115 lessons with
  50 tombstones. Formal A+/A--F scoring remains unchanged.
- Production D1 already contains migrations 0001--0004 and Reading health is
  `reading-schema-v4`; compound learning health is 200. This Web task does not
  alter D1, User Center, the Queue contract, native App source, or the existing
  App `latest-stable` pointer.
- Runtime capabilities are unchanged: Pages + Assets, the existing D1, service
  binding and Queue. Reproducible release authority is Node `24.18.0`,
  lockfile-resolved Wrangler `4.100.0`, with no new Cloudflare capability.
- User direction pauses App and User Center follow-up until the Web learning
  experience is settled. Consequently the old App-content sync check remains
  truthfully blocked and no App receipt, schema or stable pointer is minted.
  The Web release uses the formal stable artifact already referenced by the
  unchanged pointer; the stable Pages rollback is deployment
  `8da16237-ac91-47e1-afe2-7843e2d4c8a4`, preserving every D1 row.
- The section-06 chat frame remains `about:blank` until `進入同讀` is selected;
  this prevents its remote input from taking focus and moving the parent page.
  Mobile lesson titles may use two lines, the 1024-pixel atlas starts closed,
  and vertical whitespace is tightened without removing reading content.
- Live readback of both the atomic deployment URL and `yw.bdfz.net` matches the
  formal release marker SHA-256
  `e384299f11f5695cfe118950bf4f486e1d803ba6fca4335816c49e03dac437c8`.
  Reading and learning health are 200, the online source/taxonomy counts are
  191/189, the deployed preview/screenshot authorities are 538/118/75 and
  351/334/11/6. Dedicated source-carrier browser acceptance is 32/32 for Web
  polish and 16/16 for embed playback; the live-domain browser closeout also
  verifies the no-autoload chat interval. The independent-load mobile sweep
  passed 189/189 lessons and 30/30 aggregate checks, including `lesson-1589`.
- Formal Web staging is current at 1,223 files / 1,222 projected files. Its
  marker is `formal-stable`, projected aggregate
  `0217dc7579cc58ed3c49364e850c0d0561437638383b8f8b621709ff4816050e`,
  marker SHA-256
  `e384299f11f5695cfe118950bf4f486e1d803ba6fca4335816c49e03dac437c8`
  and artifact-manifest aggregate
  `9513b0c02a02a1b7aa3e98201acf09fc2e9e9daf844ffeca02f528c92c87c785`
  over 163,876,528 bytes. The unchanged stable App release remains exactly 278
  included paths.

## Historical 2026-08-09 objective and implemented scope

The sections from here through the historical production/rollback authority
describe the 2026-08-09 candidate and are retained for provenance only. They
are not current deployment instructions; the 2026-08-11 override above is the
operational authority.

The candidate changes YW from a lesson-plan display into a student-owned
`資料 -> 過程 -> 評價` loop while preserving the existing start, close-reading,
selection lookup, modern three-word response and reading constellation.

- 30 classical first-read assets use reviewed textbook-reader text, remove
  punctuation and annotations, and declare UTF-16 offsets. An authenticated
  student records at least three immutable difficulty marks, guesses, elapsed
  time and a summary before the annotated reader unlocks. Keyboard-only marking
  and post-submit resolution are supported.
- Five source PDFs are verified by bytes, SHA-256, page count and extraction
  receipt. The derived study-guide catalog is
  `yw-study-guides-f4c48caf4acbabb4` /
  `sha256:f4c48caf4acbabb44e14b6d01011c91cb8b659845cf492cecd43348424aa575d`:
  241 items in 16 lessons, 193 active and 48 inactive. Missing source answer
  keys are visibly labelled `Codex 參考答案`; open answers are non-unique and
  assessed against a reference framework/rubric.
- The formative manifest is `yw-formative-52b574175221646f` /
  `sha256:52b574175221646f466a1f55c64730195a99e2756c59a6ea83717da8811832c9`:
  1,021 active items in 115 lessons and 48 retained tombstones. Its public unit
  is `lessonId + competencyTag`; completion is the intersection of valid ledger
  completion keys with the current active set. Item keys remain internal.
- The interaction registry is `yw-interactions-2026-08-09-v2`. The frozen
  formal manifest is separately `yw-e310d45b1d81e9ad` / 869 items. Formative
  mastery cannot alter A--F, A+ or scoring coverage.
- Reader media remains 165 unique objects / 28,066,373 bytes with inventory
  `2c7672e88dc8e1bb0ea1e4af84e59ccaf521ded73e774e35c03abd5547f69d03`.
  The refreshed reader semantic digest is
  `sha256:c53a5c9d86ef10b0e82f3f9951be49b0b0fc0207b934c72cf3218f4df4805f2d`.
- Inline typewriter annotations, expanded resource/slide/matrix previews,
  semantic-query-preserving deduplication, a historical cross-book link,
  0--100 interest slider, owner-scoped local progress and a four-axis formative
  star projection were implemented. The historical cross-book resource is not
  part of the current Web release.
- Migration `0004_classical_first_read_and_outbox_index.sql` adds first-read,
  idempotency/rate-slot and stable identity-link structures. It has not been
  applied to production.

## Historical 2026-08-09 verified candidate behavior

Targeted gates cover first-read submit/immutability/reconcile, vocabulary
wrong-to-right mastery, study-guide source assessment, evidence idempotency,
dynamic formative denominator, stable identity, preview HTML/MIME/network
policy, expanded resource previews, local-progress truthfulness, reader media,
Web projection and desktop/mobile UI. The full command and final receipts are
kept in `docs/VERIFICATION.md`; a passing local test is not production proof.

The latest complete local `prepare:preview-artifact` run passed under the
locked Node 22.21.1 toolchain. It produced a `preview-web-only` tree of 614
files with projected aggregate
`9da4db40dacb2b6a5026b14b4db416c98308d0b461600316f9f2b0941a859dcf`;
all 947 native-content source paths are excluded. The derived native semantic
candidate is `yw-9fad79d2acd5ab37986712da` /
`sha256:9fad79d2acd5ab37986712dab20277c2a8685066b4a637bc5adce709936d131a`
with `appDisposition=blocked`. Its old audit receipt is intentionally reported
as `review-required`, and the existing stable pointer remains byte-unchanged at
`a5ccd441deb7b0111517c9c1ec597b98e16a6dac789bd32bff3daa96960285a7`.

Review rejected the earlier User Center candidate
`f1874e5cc2ed39a907f50c2badfb4cfd7aba55f6` based on canonical main
`844cab6e30590e9853177e55d96944ae7829b88f`: although its formative projection
was non-scoring, it also changed the frozen YW A+ source denominator. A smaller
consumer-only replacement that preserves the canonical A+/A--F snapshot is
under isolated review. No User Center candidate is deployed or authorized by
the current root guard.

## Historical 2026-08-09 release blockers and deferred work

1. Production `GET /api/learning/health` returns 503 under the old
   Web-to-User-Center handshake. The new compound receipt requires a separately
   authorized User Center deployment before the YW producer may ship.
2. The current User Center candidate records
   `deploymentAuthorized=false` and `installedRootGuardCompatible=false`.
   This repository must not bypass, reseal or replace that authority.
3. Production D1 does not yet contain migration 0004. The remote duplicate
   preflight passed read-only; a fresh export/bookmark, additive migration and
   schema readback are still required during an authorized paired release.
4. Teacher/class aggregate difficulty portraits are deferred. Current session
   and Seiue class data do not provide a session-stable, complete and
   event-time-authoritative manageable-class scope; only student owner-scoped
   records are safe in this release.
5. Android import, signing, APK publication and device acceptance start only
   after a production Web compatibility receipt. The native App repository and
   existing `latest-stable.json` are intentionally untouched.
6. The blocked native semantic candidate still needs an independent clean
   three-build App-content audit after a production Web carrier exists. A stale
   audit receipt is a deliberate release blocker, not an approval shortcut.
7. Pages preview isolation completed on 2026-08-09. Dedicated D1
   `yuwen-reading-db-preview` (`39ed36d9-b3f3-40fd-933a-9a68a4066302`) contains
   migrations 0001--0004; preview has no User Center service or Queue binding,
   while production bindings remain explicit under `env.production`. Eight
   branch-latest previews carry exact clean source `918e66e2473ee298ce3af5f23598de9d3e659095`.
   All 12 historical production-bound preview deployments were deleted; ten
   hash hosts return 404 and the two Cloudflare edge routes that outlived their
   control-plane deletion are quarantined by exact-host Access app
   `5d768360-2dd8-458d-a743-182c9ced3b22` and deny policy
   `eaa5cef6-e21f-4182-b9ce-15d000136fee`.

## CAPABILITY_FIT — self-study loop candidate (`blocked`)

1. **Problem.** Replace teacher-facing lesson-plan display with a measurable
   student-owned first-read, correction, assessment and transfer loop. Success
   requires source-bound content, immutable process evidence, a current dynamic
   denominator, authenticated read/write replay and live User Center/App
   compatibility—not merely a rendered page.
2. **Source authority.** Canonical source is this repository on
   `codex/yw-self-study-loop-v2`, targeting Cloudflare Pages project
   `yuwen-course`; production branch remains `main`. The paired User Center work
   exists only in the isolated clean candidate documented above. App, root
   release guard, routes and User Center migrations 0038/0039 are excluded.
3. **Runtime fit.** Retain the established Pages Functions + Assets runtime.
   Existing approved D1, Service Binding and Queue capabilities match durable
   student state, same-account identity RPC and asynchronous evidence delivery.
   This rollout adds one dedicated preview D1 resource using the already
   approved D1 capability; preview intentionally receives no User Center or
   Queue binding. The stable Pages site is not migrated to Workers + Static
   Assets without measured benefit.
4. **Data fit.** D1 is the authoritative YW process ledger; mutation IDs,
   transactions, rate slots and outbox rows provide idempotency and retry.
   Student free-text responses are bounded and retained only in YW D1; the
   queue/User Center envelope is privacy-minimized. Migration 0004 is additive,
   requires a fresh remote export/bookmark and schema readback, and is never
   rolled back with destructive table drops.
5. **Official maturity.** Pages, D1, Service Bindings, Queues and Access are existing
   stable capabilities classified `approved` by the workspace policy refreshed
   2026-08-08. This candidate adds no beta dependency or pricing plan. The new
   preview D1 is a small isolated non-production resource whose storage and
   operations remain within the existing D1 billing/limits; current account
   readback remains `usage_model=standard`. Access is used only as a reversible
   exact-two-host quarantine for deleted preview routes that had not yet
   converged at the edge; it does not cover the custom domain or new previews.
6. **Toolchain.** Release checks use Node `22.21.1`, lockfile-resolved Wrangler
   `4.100.0`, fixed compatibility date `2026-05-12`, generated-schema checks and
   byte-current manifests. `always_use_latest_compatibility_date=false` in live
   preview and production configuration.
7. **Exposure.** The existing custom domain is `yw.bdfz.net`. Preview uses the
   dedicated D1 above and omits the production identity service and evidence
   Queue, so authenticated/student-data routes fail closed there. Old
   production-bound deployments are retired; the two stale edge hostnames are
   deny-all quarantined until deletion has converged everywhere.
   `robots`/Content-Signal policy, custom routes and public registration are
   unchanged by this candidate.
8. **Hub fan-out.** Contracts touch User Center identity/evidence, the shared
   APIS gateway, the evidence Queue and the downstream native App. Nav, image
   and Pulse surfaces are not mutated. User Center must deploy consumer-first;
   App import/signing/device work remains sequenced after the exact Web receipt.
9. **Privacy/security.** Data class is `student_owned`. Only the verified stable
   User Center user ID owns records; only the named session cookie crosses the
   RPC boundary. Raw answers stay in YW D1 and are excluded from the outbox;
   logs/receipts contain no cookie or student payload. Teacher aggregation is
   blocked until fresh, complete class authorization exists.
10. **Resource guard.** Responses and raw payloads are bounded; scoring and
    non-scoring submissions have per-resource/global windows; mutation replay
    is immutable; malformed AI output fails closed; queue failure remains in a
    retryable outbox. No new cost surface is introduced. Existing platform/APIS
    limits remain the outer ceiling, and a 503 health receipt is a stop signal.
11. **Verification.** Locked-toolchain local tests, workerd preview sanitization,
    local D1 concurrency/replay, full projection, privacy scan and native-tree
    exclusion pass. Preview binding isolation and historical deployment cleanup
    passed. Release still stops on live learning health 503, absent production
    migration 0004, unauthorized User Center deployment or any authenticated
    mutation/readback mismatch.
12. **Exit.** The immediate rollout source backup is
    `backup/yw-pre-production-rollout-20260809` at
    `cf9a8ec17c026526c98172970630df3261d76a68`; the older baseline backup remains
    `backup/yw-self-study-loop-pre-20260809` at `037484f8`. Pages rollback
    anchors are listed below. Preserve D1 during code rollback; use the fresh
    pre-migration export for disaster recovery and backward-compatible
    forward-fix for additive schema. App stable content remains untouched.

## Historical 2026-08-09 production and rollback authority

- Pages project / host: `yuwen-course` / `https://yw.bdfz.net/`
- Historical production deployment at that closeout:
  `20be2885-5494-4b98-a130-af022c1a389b`
- Historical production carrier commit at that closeout:
  `e87c697119d7d75d01def58ff781524f73bb3ff9`
- Immediate rollback deployment:
  `ada922c5-62e7-46cc-bcd7-7e97dddcc522`
- Receipt-validated historical anchor:
  `609fdc2b-0410-4f14-b553-b0df3916b6df`
- D1: `yuwen-reading-db`; preserve every row and all additive tables during a
  Pages rollback.
- Current App-compatible content remains
  `yw-3e77f0f7ffa5d042a6d06763`; do not move its stable pointer for this blocked
  Web candidate.

Historical next action (superseded by the 2026-08-11 override): finish the clean
deterministic Web candidate and independent review, then obtain a separately
authorized User Center release. Only after the
compound health receipt is live may the task back up/apply D1, deploy a Pages
preview/production artifact, perform authenticated mutation/replay/readback and
hand the exact Web receipt to the App follow-up task.
- Opening-before-school transport verification does not falsify the academic
  year. From Beijing time 2026-08-12 00:00 until (but excluding) 2026-09-01
  00:00, User Center may accept only the exact server-timed `lessonOpened`
  shape with `lessonPhase=release_canary`, `trace / none / non_scoring` and all
  numeric results null. It is audit-only and can create no credit, snapshot,
  grade or F; delayed replay after the boundary is quarantined. The normal YW
  route explicitly rejects client-supplied `occurredAt` or `academicYear`.

## 2026-09-29 mobile question readability candidate

Owner requested optimization and deployment after textbook verification confirmed
「壹是」in both the original page and all current Web/App projections. Preserve
that source. This candidate preserves the 11 existing multiline study-guide
prompts, wraps narrow metadata/action rows, and gives mobile lookup/submit/retry
controls a minimum 44px height. It changes CSS and its cache version only;
question IDs, answers, scoring, learning records and App content are unchanged.
Exact browser evidence, release and rollback are tracked in
`/Users/ylsuen/CF/reports/operations/yw-text-mobile-20260929/REPORT.md`.
Release remains pending until the registered Pages transaction and live readback.
Baseline Pages6a3d5d0c/sourcee79fdd5; preserve all forward data.

The existing Web polish fixture now includes the canonical text version and digest,
so the current source-authority check can validate its synthetic submitted state.

<!-- merged from accepted formal 1f345fbd (paired maintenance); candidate text above remains current -->
## Current local preparation — 2026-10-17 PDT

suen approved the single minimal caller-pair unlock and full189 continuation.
APIS remains Claude-owned. This separate maintenance branch preserves formal
175f8ae and adds only inert admission/temporary owner identity checking plus
focused tests and documentation. No credentials or live config changed. The
full189 source remains a separate candidate; do not substitute this branch for it.
Window not started; provider/Cloudflare writes0. Source, checks and exact cleanup:
`/Users/ylsuen/CF/_meta/reports/operations/yw-dialogue-20261012/continuation-01a13550/central-release/revision-6/owner-gate-01a149ff/execution-01a14cdd/REPORT.md`.
