---
name: exam-answer-key-builder
description: Turns an exam answer key into a validated GradeClap answer_key_v1 JSON file and picks the printable answer sheet that fits. Use when a teacher has a key in CSV, TSV, a spreadsheet or a QuizClap export and wants to mark a paper exam, check a key for mistakes, or choose a bubble sheet.
license: MIT
compatibility: Needs an MCP client connected to https://api.gradeclap.com/mcp (Streamable HTTP). No login for the two tools used here.
metadata:
  publisher: GradeClap
  homepage: https://gradeclap.com/agents/
---

# Exam answer key builder

Result: an `answer_key.json` file the teacher has checked, and a link to the matching blank answer sheet PDF.

This skill uses two GradeClap tools, both free (0 credits) and without login:

- `gradeclap_validate_answer_key`: converts and checks the key, and recommends a sheet.
- `gradeclap_list_templates`: lists the sheets, what each one holds, and the PDF link pattern.

If the tools are missing, add the remote MCP server `https://api.gradeclap.com/mcp`. Setup for each client: https://gradeclap.com/agents/. Use the MCP endpoint, because the REST version of these tools asks for a key.

**What to send:** question numbers, answers, marks and rubric text only. Student names, IDs, scans and class lists are never needed. The key itself goes to GradeClap's server for checking. If the teacher wants the key to stay on their computer, point them to the Answer key tab at https://gradeclap.com/kiosk, which imports the same formats in the browser.

## Steps

### 1. Get the key as rows or as a QuizClap export

For rows, use this header. A tab-separated paste works too.

```csv
question,answer,marks,clo,type
1,A,1,CLO1,mcq
2,DROP,1,CLO1,mcq
51,9.81 +- 0.05 m/s^2,2,CLO2,number
52,photosynthesis; fotosintesis,1,CLO2,text
53,H2SO4,1,CLO2,formula
54,,2,CLO2,hand
```

| `type` | Answer cell |
|---|---|
| `mcq` | One letter A to E. `DROP` cancels the question |
| `number` | A value, with an optional tolerance (`+-`) and unit |
| `text` | Accepted answers, separated by `;` |
| `formula` | A chemical formula. Upper and lower case count |
| `hand` | Empty. The teacher marks this box by hand |

Essay and working questions use one row each, without a type column. The order is label, kind, marks, outcome, rubric points, question text:

```csv
W1,essay,10,CLO1,C1: Clear thesis (4); C2: Uses evidence (6),Discuss the causes.
```

Kinds: `math`, `working`, `chem`, `diagram`, `essay`.

Copy the teacher's answers as given. If an answer is missing or unclear, ask. Do not solve the question yourself and present the result as the key.

Done when every question in the exam has a row, or the QuizClap export is loaded.

### 2. Validate

Call `gradeclap_validate_answer_key` with one of:

- `csv_text`, plus `exam_id` and `exam_title`
- `quizclap_json`: the whole export, or one quiz as `{ "title": ..., "questions": [...] }`
- `key_json`: an existing `answer_key_v1` object

If a QuizClap export returns `status: "choose_quiz"`, show the teacher the quiz list, then call again with `quiz_index`. If the export is refused as too large, send only the one quiz.

### 3. Check the result, not only `valid`

`valid: true` means the JSON is well formed. Rows can still be missing or misread. Check all of these:

- **`errors` and `problems`:** each problem is a row that was left out. Fix it and validate again.
- **`notes`:** each note is a guess or a skipped item, such as a duplicate question number, a decimal comma, or a QuizClap poll. Show them to the teacher.
- **Counts:** the totals in `summary` must equal the number of questions in the exam.
- **Number answers:** in `key.short`, each numeric answer must have `type: "number"`. A unit the server does not know turns the answer into plain text with no warning, and it would then be matched as text.

Done when `errors` and `problems` are empty, the counts match, and the teacher has seen every note.

### 4. Choose the sheet

Read `recommended_card`:

- **`fits: true`:** give the teacher the PDF link in `blank_master_urls`.
- **`fits: false`:** question numbers fall outside the numbers printed on that sheet. `reason` says which numbers the sheet has. Offer to renumber the key or split the test, then validate again.
- **`extra_pages`:** the exam needs these pages as well. Build their links from the `blank_masters` pattern in `gradeclap_list_templates`.

Use a v2.3 sheet (the template name ends in `_v23`) unless the teacher already printed another version.

Done when `fits` is `true` and every page has a PDF link.

### 5. Hand over

Save the returned `key` object unchanged as `answer_key.json`. Then give the teacher:

1. The file, and the number of questions of each type.
2. The total marks, so they can compare with the exam paper.
3. The sheet link, with this advice: print at 100% scale, single-sided, and scan one test page before printing the class set.
4. The next step: import the file in the Answer key tab at https://gradeclap.com/kiosk, or use the `paper-exam-marking` skill.

The teacher confirms the key before it is used for marking.

## Costs

Validating keys and looking up sheets is free (0 credits). AI reading of written answers through MCP is a separate step that needs a paid credit pack or an active School Workspace. Current prices: https://gradeclap.com/pricing/
