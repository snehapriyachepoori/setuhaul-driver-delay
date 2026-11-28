# Status board

| Step | Status | Last updated | Open items | Gate passed? |
|---|---|---|---|---|
| 1 Problem framing | done | 27 Nov 2026 | Audit rewritten for the real schema (24 queries, 18 issues, 4 controls); results in audit_results_REAL.txt | Yes |
| 2 Cause and effect | needs update (light) | 27 Nov 2026 | Check mechanisms M1 to M4 against real data; M4 (UTC time) is not in the real data | Yes, with CHG-001 check |
| 3 Architecture (option B) | done | 27 Nov 2026 | Text brought in line with the build (CHG-006, CHG-007, CHG-008 done); cost section and `03_cost_estimate.xlsx` use measured tokens (CHG-012) | Yes |
| 4 Build | core done | 27 Nov 2026 | Steps 1-5, 7-9 done; 95 tests pass; real-model scenario passes; pushed to GitHub. Open: LangSmith (E5), scheduler (E6) | Yes, core |
| 5 Test and harden | done (core + failure) | 28 Nov 2026 | T-01 to T-15, T-18 and failure tests T-19 to T-24 (`tests/failure/`, 19 tests, `docs/failure_tests.txt`); 95 tests pass. The two gaps found (T-19 repeat on a new thread; T-22 failed commit with no hand-off) are fixed (CHG-015) | Yes |
| 6 Observe | partly | 27 Nov 2026 | Audit row per turn; `docs/measures.md` (all nine); no LangSmith yet | No |
| 7 Client readout | done | 28 Nov 2026 | `docs/client_readout.md` + one-page `.pdf`; reviewed with learner; unsupported "regulated loads" claim removed (CHG-014) | Yes |

## Submission checklist (General Instructions.txt)
| # | Item | File | State |
|---|---|---|---|
| 1 | Problem sheet + data audit, each issue proved by a query | `docs/01_submission_problem_sheet.md`, `docs/01_audit_queries.sql`, `docs/audit_results_REAL.txt` | Ready (real data) |
| 2 | Decision register, 13 decisions with reason + evidence | `docs/03_decision_register.md` | Ready; entries marked **Test** get their numbers from the build |
| 3 | Working prototype, public GitHub repo, versions in README | this repo, `README.md` | Built, tested (95 tests), pushed: github.com/snehapriyachepoori/setuhaul-driver-delay |
| 4 | Scenario run ending in one escalation | `docs/scenario_run.md` + recording | Ready: transcript + video (https://drive.google.com/file/d/1S-sx1aLPULcVHeY2Bkw-VIneLmCg2PQr/view?usp=sharing) |
| 5 | Integrity proof: no double booking | `docs/integrity_proof.txt` | Ready: 1,000 / 100 / 0; control double-books |
| 6 | One-page client readout (policy, limits, risks) | `docs/client_readout.md` + `.pdf` | Ready (reviewed 28 Nov 2026) |
| - | Filled template | `docs/snehapriya_submission.md` + `.pdf` | Filled; PDF version for upload (all 9 links checked); "Challenges faced" added 28 Nov 2026 |

## Final submission check (28 Nov 2026)
All six items checked against `General Instructions.txt`: 18 issues each with a proof query; decisions D-01 to D-13 answer brief 1 to 13; public repo; README has pinned versions, one command (`python run.py demo`), the AI-assistance note and "what does not work yet"; every link in `docs/snehapriya_submission.pdf` opens (repo public, video public). Upload: `docs/snehapriya_submission.pdf`.
