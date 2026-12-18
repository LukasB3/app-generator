# Limits

| Setting | Default |
| --- | --- |
| Jobs running at once | 2 |
| Job timeout | 15 minutes |
| Job budget | 120 requests, 250,000 output tokens, $4 |
| Jobs per visitor | 3 per hour, $5 per day, by address and by account |
| Jobs overall | 10 per hour, 30 per day, $10 per day, $90 per 30 days |
| Queue length | 10 |
| Prompt length | 1,000 characters |
| Browser check | one at a time, 20 seconds, 768 MB; its picture of the page is published up to 300 kB |
| App size | 30 files, 300 kB per file, 1.5 MB in total |
| App lifetime | 1 day, or 10 days when requested from an account, then removed from the apps repository. Up to 6 apps on the start page stay until they are taken off |
| App data | 3 tables per app with 12 columns each, 500 rows per table, 2 kB per row, 150 tables overall; dropped with the app |
| Live data | 60 requests per address per minute; 300 lookups per visitor and 5,000 overall per day that are not answered from memory |
| Job records | 30 days |

Dollar budgets count what finished jobs have cost, so jobs that are still waiting or running can take a total past its budget, each by at most the cap for one job.

Generated apps can load six bundled libraries and five bundled fonts, and nothing else from outside their own files: a QR code generator, Chart.js, Preact with htm, a set of line icons, the project's own clients for an app's tables and for live data, and the font families Inter, Space Grotesk, Fraunces, JetBrains Mono and Nunito. They are listed in [sandbox/libs/README.md](../sandbox/libs/README.md).
