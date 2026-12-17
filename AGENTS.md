# RTypeScript — Codex / ChatGPT

## Working in RTypeScript

Read [POLICY.md](POLICY.md) and the relevant section of [PORTING.md](PORTING.md). Treat historical handoff messages as context.

Use a typed function and an invalid call. Compare diagnostics, then run the emitted JavaScript for the valid case.

Report type checking and code emission independently.

型注釈付き関数と不正な呼び出しで診断を比較し、正常例から生成した JavaScript を実行します。

型検査とコード生成の結果を別々に報告します。

Keep API changes backward compatible and versionless. Do not introduce REST. Report checks run and checks skipped. Keep existing translations aligned. Ask before adding README.japan.md.

## RTypeScript — proposal review / 設計案の確認

Require runtime validation of external values even when declarations compile.

型宣言がコンパイルできても外部値は実行時に検証します。

Check [PORTING.md](PORTING.md) and [POLICY.md](POLICY.md). Keep proposals separate from measured results. / 設計案と実測結果を区別します。 Maintain existing README translations together. / 既存の各言語版 README を同期します。

[Reaxt](https://github.com/aon-co-jp/Reaxt/blob/main/HYBRID.md) · [Rnpm](https://github.com/aon-co-jp/Rnpm)
