# Security

## Posture

Student data is private to each signed-in user. Answer keys are not exposed to other users, no secrets are kept in frontend code, and no model or outside API calls are made from the frontend. Students can delete a course and all of its data.

## Testing

Testing used only the team's own application and test accounts: an admin-only Tool Tester, the Base44 security scan, and an ArgosX Pro verification scan with two signed-in test users (**96/100, no cross-user exposure found**). Free scans of public pages scored 95 (sample replay) and 98 (About). AI calls were disabled during scanning.

## Reports

- [ArgosX Pro verification report](docs/ArgosX-Pro-Verification-Report.pdf): 96/100, two signed-in test users, no cross-user exposure found
- [ArgosX free scan, sample replay page](docs/ArgosX-Free-Scan-Sample-Replay.pdf): 95/100
- [ArgosX free scan, About page](docs/ArgosX-Free-Scan-About.pdf): 98/100

The score reflects the areas the scan tested; it does not mean the whole app is secure or bug-free.

## Findings in context

| Finding | Category | Severity | Context |
|---|---|---|---|
| Public sample replay list | By design | Medium | Recorded run, no AI; writes are admin-only |
| Permissions-Policy and CSP headers | Host limit | Low | Base44 does not let apps set these headers |
| No social-preview image | Cosmetic | Low | Link previews only |
| Uploads and deletes not exercised | Scope | N/A | Read-only scan; tested separately |

## Reporting a vulnerability

Please contact the author, Haley Bohn, through GitHub rather than opening a public issue, and do not test against real users' data.
