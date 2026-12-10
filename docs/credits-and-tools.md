# Credits and development tools

## Team contributions

The original contribution records are retained in Git commits, pull requests, Jira and the dated sprint documentation. The catalog documentation credits Justin for the typed sample catalog and earlier compatibility examples, QiXin Chen for the C++ API and socket metadata integration, and Howard Heaven Jr. for the original socket rule. See the original ticket evidence for the remaining team contributions and review history. These notes are not a complete individual authorship breakdown.

## Dependencies and external services

| Dependency | Use | Source / license |
| --- | --- | --- |
| cpp-httplib 0.58.0 | C++ HTTP server | https://github.com/yhirose/cpp-httplib — MIT |
| JSON for Modern C++ 3.12.0 | C++ JSON parsing | https://github.com/nlohmann/json — MIT |
| TypeScript | Separate catalog frontend build | https://github.com/microsoft/TypeScript — Apache-2.0 |
| ZenRows | Server-side retailer page retrieval | https://www.zenrows.com/ — external service |
| B&H Photo and other retailer links | Product listings and offer references | Retailer-provided data |
| Vercel | Hosting and Python API routing | https://vercel.com/ — external service |

The C++ headers retain their original copyright and license notices. The npm lockfile records the frontend dependencies. External services are subject to their own terms; never include personal API credentials in a submission.

## Development assistance

The repository includes optional ZenRows AI-agent skills, recipes and editor MCP configuration in .zenrows/ and .vscode/mcp.json. They are retained for transparency and are not required to build the application or run its controlled tests.

ChatGPT assisted with the December 10, 2026 repository cleanup, including updating the README, demonstration guide, dependency notes and ignore rules. This statement does not establish the extent of AI assistance in earlier sprint work. Before submission, each group member should review their contributions, record any additional assistance accurately, and follow the instructor's disclosure policy.

Original sprint notes and repository history have not been rewritten.
