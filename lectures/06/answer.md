# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：2026年11月29日に、Codex CLI の MCP 設定を公式ドキュメントで調べ、演習の `app/mcp_servers.json` と比較した。
- 結果：
  - **設定を書く場所**：演習は `app/mcp_servers.json` の `mcpServers` にサーバーごとの設定を書く。Codex は TOML の `[mcp_servers.<サーバー名>]` に設定を書く。
  - **コマンドで起動する書き方**：演習と Codex はどちらも `command` に実行ファイル、`args` に引数を指定し、起動した子プロセスと標準入出力（stdio）で通信する。演習の `glossary` の起動設定は Codex では `[mcp_servers.glossary]` に `command = "uv"` と `args = ["run", "python", "-m", "app.mcp_server"]` を置く形になる。
  - **URL で接続する書き方**：どちらも `url` に、稼働中の MCP サーバーの URL を指定する。演習で追加する AWS のサーバーなら、Codex では `[mcp_servers.aws]` に `url = "https://knowledge-mcp.global.api.aws"` と書く。接続方式は Streamable HTTP。
  - **有効になる範囲**：演習の設定は、このリポジトリにある `app.mcp_agent` が読み込む。Codex の `~/.codex/config.toml` はユーザー共通で、プロジェクトの `.codex/config.toml` は信頼済みのプロジェクトで有効になる。同じ設定項目ではプロジェクト側がユーザー共通設定より優先される。
- 気づき・疑問：JSON と TOML で見た目は違っても、サーバー名と接続方式の対応を押さえれば設定を読み替えられる。用語集のようにリポジトリ内の Python モジュールを起動する設定は、対応するプロジェクトに置くと適用範囲が明確になると考えた。

参照資料（2026年11月29日確認）

- [OpenAI 公式ドキュメント — Codex CLI の MCP 設定](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)
- [OpenAI 公式ドキュメント — 設定ファイルの適用範囲と優先順位](https://learn.chatgpt.com/docs/config-file/config-basic)
- [講座の演習用設定ファイル](https://github.com/matsuolab/lecture-ai-engineering-2026/blob/lec06-start/app/mcp_servers.json) ・ [第6回の演習手順](https://github.com/matsuolab/lecture-ai-engineering-2026/blob/main/lectures/06/problem.md)
