# RTypeScript — Codex / ChatGPT

## Working in RTypeScript

Read [POLICY.md](POLICY.md) and the relevant section of [PORTING.md](PORTING.md). Treat historical handoff messages as context.

Use a typed function and an invalid call. Compare diagnostics, then run the emitted JavaScript for the valid case.

Report type checking and code emission independently.

型注釈付き関数と不正な呼び出しで診断を比較し、正常例から生成した JavaScript を実行します。

型検査とコード生成の結果を別々に報告します。

Keep API changes backward compatible and versionless. Do not introduce REST. Report checks run and checks skipped. Keep existing translations aligned. Ask before adding README.japan.md.
