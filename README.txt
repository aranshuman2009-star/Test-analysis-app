JEE TEST ANALYSIS PRO — VERSION 3.0

HOW TO USE ON ANDROID
1. Extract this ZIP into a folder using your phone's Files app.
2. For installable PWA/offline service worker support, host the folder on a static HTTPS host (for example GitHub Pages). Opening index.html directly still works for localStorage in most browsers, but service-worker installation requires HTTPS or localhost.
3. Open the hosted link in Chrome.
4. Tap Chrome menu (⋮) > Add to Home screen / Install app.

FEATURES
- Quick subject-wise correct / incorrect / unattempted counts.
- Question-wise logs with chapter, result, time, mistake type and per-question marks awarded.\n- Enter exact marks per question for JEE Advanced partial credit and question-specific negative marking.
- Combined mode: question-wise data is used for score when question logs exist; quick counts are used otherwise.
- Dashboard, score trend, subject summary, chapter analysis, mistake book.
- JSON backup/restore, CSV export and print-to-PDF.
- Local browser storage; no account or server upload.

IMPORTANT
- Standard JEE Main preset uses +4/-1. Change marking scheme as appropriate for your test.
- JEE Advanced has question-specific marking patterns. Use question-wise entry and adjust the score/maximum manually in your own record where a paper has partial-credit or multiple-correct rules; this v1 calculates a simple per-question +/− scheme and does not infer Advanced marking rules automatically; enter the exact awarded marks in each question's Marks awarded field.
- Export a JSON backup regularly. Clearing browser data can remove local records.


VERSION 3.0 NEW FEATURES
- Performance Intelligence / Analytics tab.
- Subject-wise accuracy trend across question-logged tests.
- Speed-versus-accuracy scatter chart using entered question times.
- Chapter heatmap with accuracy signals and sample-size awareness.
- Revision priority queue: chapters with at least 2 attempts and below 75% accuracy.
- Simple next-test percentage trend projection based on up to the last 6 tests.
- Subject accuracy and average logged question-time summary.

ANALYTICS NOTES
- Chapter and subject analytics require question-wise entries. Quick-entry-only tests contribute to score history but not question-level charts.
- Speed analysis only uses questions with time entered.
- Chapter signals are descriptive and can be unstable with small samples.
- Score projection is a simple linear trend normalized by each test's maximum marks. It is not an exam prediction or guarantee.
- The revision queue threshold is a built-in heuristic, not a claim about official JEE chapter weightage.


VERSION 4.0 UPGRADES
- Default 75-question grid: 25 Physics, 25 Chemistry, 25 Mathematics.
- Tap question tiles to select and edit question details.
- Bulk status marking and subject-wise C/W/S sequence entry.
- Multi-select incorrect-answer causes per question.
- Per-question difficulty field.
- Existing test history key and backup format retained for compatibility.
- Service worker cache updated to v4.
