---
name: paper-exam-marking
description: Guides a teacher through marking a paper exam with GradeClap on their own computer, from answer sheet and scan to confirmed marks and gradebook export (Excel, e-Rapor, Moodle, Canvas, SIAKAD). Use when a teacher wants to mark scanned answer sheets, print sheets for a class, finish a GradeClap grader file, or export confirmed marks for Moodle.
license: MIT
compatibility: The agent route needs the local GradeClap MCP package and Node.js, see https://gradeclap.com/agents/. The browser route needs no install.
metadata:
  publisher: GradeClap
  homepage: https://gradeclap.com/agents/
---

# Paper exam marking

Result: a grader file in which the teacher has confirmed every written mark, and the exports they need.

## Two rules for the whole job

**1. Student data stays in files. Never paste, attach or open student scans, class lists or grader files in the chat.**

- Pass file paths to the local GradeClap tools and work from the counts they return.
- Do not read those files with other tools, such as a file reader, a shell command or image viewing.
- If the teacher pastes a scan or class list, do not use it. Ask them to delete that message and give the file path instead.
- Leave `GRADECLAP_ALLOW_PII_IN_CONTEXT` unset.

**2. The teacher decides every written mark.** AI readings are drafts. You cannot confirm marks for the teacher, and you never report a draft as a final grade.

## Choose the route

| Route | When | How |
|---|---|---|
| Browser | No local tools, or the teacher wants to use free starter credits | Guide them through https://gradeclap.com/kiosk with https://gradeclap.com/guide/. Steps 1, 2 and 4 below still apply |
| Agent | The local GradeClap tools are connected | Follow all the steps below |

Install the local tools with the current command at https://gradeclap.com/agents/. Set `GRADECLAP_ALLOWED_ROOT` to the exam folder, so the tools can only read and write there.

**Cost:** without a key, the local tools prepare sheets, score multiple choice, build the grader file and export, all for 0 credits. AI reading of written answers through MCP needs a paid credit pack or an active School Workspace, and an agent key in `GRADECLAP_AGENT_KEY`. The teacher puts the key in the MCP settings, never in the chat. Prices: https://gradeclap.com/pricing/

## Steps

### 1. Key and answer sheet

1. Build `answer_key.json` with `gradeclap_build_key`, or with the `exam-answer-key-builder` skill, which also recommends a sheet that fits.
2. Create the sheets with `gradeclap_generate_cards`:
   - `blank`: one master to photocopy. Students shade their own ID.
   - `booklet`: several pages per student, for essays.
   - `class_pack`: sheets with names already printed, made from the class list. Pass `roster_path`. Keep the PDF and its manifest on this computer.

Done when the teacher has confirmed the key and has the PDF.

### 2. Print and scan

Tell the teacher:

- Print at 100% scale, single-sided.
- Scan one filled-in test sheet before printing the class set.
- After the exam, scan the sheets to PDF on the office copier and save them in the exam folder. Keep the pages of each student together. Scan settings: https://gradeclap.com/guide/

Done when the scans are in the exam folder and you have the folder path.

### 3. Prepare the scans (0 credits)

Call `gradeclap_prepare_scans` with `scan_paths` and `key_path`, plus `roster_path` or `manifest_path` if there is one. It aligns the pages and scores multiple choice on this computer.

Compare the number of scripts with the number of students who sat the exam. Report rejected pages and unmatched scripts before going on.

Done when the teacher has explained or rescanned every missing or rejected page.

### 4. Agree the credits, then build

1. Read `credits_required` and tell the teacher the exact figure for each reading mode. `offline` costs 0 credits: multiple choice is scored, and the teacher reads the written answers.
2. Wait for their choice.
3. Call `gradeclap_build_grader` with the `prep_id`, the `reading_mode`, and `approve_credits` set to the figure the teacher agreed to.

If the tool says a paid plan is required, offer the `offline` mode or the browser route.

Done when the `GradeClap_Grader_*.html` file exists.

### 5. The teacher confirms

Ask the teacher to open the grader file in a browser, compare each draft with the handwriting, and confirm or change every written mark. They also settle student matches, loose pages and duplicate IDs there.

Check progress with `gradeclap_inspect_grader`, which returns counts and no names.

Done when it returns `ready_for_final_export: true`. Until then, `pending_confirmations` lists what is left.

### 6. Export

| Target | How |
|---|---|
| Excel gradebook | `gradeclap_export_reports`, format `xlsx` |
| Moodle CSV | format `moodle_csv` |
| Canvas CSV | format `canvas_csv` |
| e-Rapor CSV (Indonesia) | format `erapor_csv`. Set `erapor_sep` to `;` if Excel uses Indonesian settings |
| SIAKAD or another school system | In the grader file, the teacher clicks "Custom SIAKAD / School CSV..." and matches the column names. There is no MCP format for this |

The CSV formats for school systems refuse to run while anything is unconfirmed. Go back to step 5 rather than setting `allow_incomplete`, unless the teacher asks for a partial export. Unconfirmed marks stay empty, never 0.

For Moodle, use the CSV: the teacher imports it and checks the preview in Moodle. Do not use `gradeclap_sync_moodle`, even if it is in your tool list. This skill does not cover it yet, and it replaces grades already saved in Moodle.

Done when the files are saved and the teacher knows where they are. Tell them to keep the grader file, because it holds the confirmed marks.
