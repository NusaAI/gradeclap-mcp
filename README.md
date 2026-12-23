# GradeClap MCP server and Agent Skills

GradeClap helps teachers mark paper exams. Multiple choice is scored on the teacher's computer, AI drafts readings of written answers, and the teacher confirms every mark.

**Cloud MCP server:** `https://api.gradeclap.com/mcp` (Streamable HTTP). Setup for each client: https://gradeclap.com/agents/?utm_source=github&utm_medium=listing&utm_campaign=mcp-skills

| What you do | Cost |
|---|---|
| Connect, validate an answer key, look up answer sheets | Free (0 credits) |
| AI reading through MCP | Needs a paid credit pack or an active School Workspace: https://gradeclap.com/pricing/?utm_source=github&utm_medium=listing&utm_campaign=mcp-skills |

Free starter credits work in the GradeClap app, not through MCP.

**Privacy:** no student names or IDs are needed on the cloud server. Full scans and class lists stay on the teacher's computer. When you ask for AI reading, the anonymous answer crops and rubric text you send go to zero-data-retention AI endpoints. If you ask AI to draft an answer key, the marking-scheme page you send goes the same way. Exceptions, including child-safety screening: https://gradeclap.com/privacy/?utm_source=github&utm_medium=listing&utm_campaign=mcp-skills

**Skills:** copy a folder from `skills/` into your agent's skills folder.

- `exam-answer-key-builder`: turns a CSV, a spreadsheet or a QuizClap export into a checked answer key, and picks the answer sheet.
- `paper-exam-marking`: goes from printed sheet to confirmed marks and gradebook export.

Built by university STEM educators. Questions: support@gradeclap.com
