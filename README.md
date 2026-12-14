## 摘果みかん / mikan-919

実装の大部分は AI に任せて、「何をどういう思想や構造で作るか」を考えるのが好きな学生です。
プログラミング言語、Web、AI エージェント、LLM 周りの思いつきを Rust や TypeScript で形にして試しています。

### 作ったもの・試したもの

- [galois](https://github.com/mikan-919/galois) — 外部クレートなしの Rust + CUDA で定数メモリ（$O(1)$ 状態）の言語モデル構造を検証する実験基盤（[Hugging Face](https://huggingface.co/mikan-919/galois-0.1-255m) / Zenodo: [MES-KV](https://doi.org/10.5281/zenodo.25060605)・[MES-MoE](https://doi.org/10.5281/zenodo.25129971)・[ICENet](https://doi.org/10.5281/zenodo.25142663)）
- [qwenling](https://github.com/mikan-919/qwenling) — Qwen4-35B-A3B を 16 GB の GPU 1 枚で動かす Rust + CUDA 製の推論エンジン（[crates.io](https://crates.io/crates/qwenling)）
- [octoling](https://github.com/mikan-919/octoling) — Inkling-2 Mini を 16 GB の GPU 1 枚で動かす Rust + CUDA 製の推論エンジン（[crates.io](https://crates.io/crates/octoling)）
- [localscale](https://github.com/mikan-919/localscale) — Rust 標準ライブラリのみで OAuth 2.1 と Tailscale 公開を内蔵したローカル向け Streamable HTTP MCP サーバー（[crates.io](https://crates.io/crates/localscale) / [記事](https://zenn.dev/mikan_919/articles/localscale-zero-dep-rust-mcp)）
- [zrsh](https://github.com/mikan-919/zrsh) — 外部クレートなしの Rust 標準ライブラリのみで POSIX.1-2024 に沿いつつ、行編集や安全構文と最小限の拡張点を載せたシェル（[crates.io](https://crates.io/crates/zrsh) / [記事](https://zenn.dev/mikan_919/articles/zrsh-zero-dep-posix2024-shell)）
- [Pyris](https://github.com/mikan-919/pyris) — Hono 互換の TypeScript アプリをビルド時に静的ディスパッチへ変換する Rust（oxc）製 AOT コンパイラ（[記事](https://zenn.dev/mikan_919/articles/pyris-hono-aot-compiler)）
- [Oriel](https://github.com/mikan-919/oriel) — ローカルの Codex をブラウザーから操作し、GitHub Issue と Linear で進めるためのツール（[記事](https://portfolio.mikan-919.workers.dev/blog/2026-11-13-oriel-cost/)）
- [hibana](https://github.com/mikan-919/hibana) — 依存型・細分化型・代数的効果を持つ静的型付け言語の試作
- [irisout](https://github.com/mikan-919/irisout) — JSX をランタイムなしの Vanilla JS に変換するビルド時コンパイラ（[記事](https://zenn.dev/mikan_919/articles/irisout-ui-compiler)）
- [shiro](https://github.com/mikan-919/shiro) — 複数のエージェントが非同期に会話へ参加するローカル向け AI チャット／コーディングエージェント
- [contmux](https://github.com/mikan-919/contmux) — AI エージェントの作業環境をコンテナ単位で隔離する tmux 風 TUI
- [Rhodolite](https://github.com/mikan-919/rhodolite) — 関数を跨いで依存の要求を伝播させる独自言語の試作
- [hypharness](https://github.com/mikan-919/hypharness) — 複数エージェントが分担して自己改良するハーネス（試して 10 日で終了。[記事](https://portfolio.mikan-919.workers.dev/blog/2026-11-13-hypharness/)）

---

Portfolio: https://portfolio.mikan-919.workers.dev/ ・ Zenn: https://zenn.dev/mikan_919
