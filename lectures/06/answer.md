# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`[tool call]   glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：`[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning'})`
- 考察（気づき・疑問）：`gemini-3.8-flash` で実行した。公開ツールは用語集だけで1個、`fetch` を追加すると2個、AWSを追加すると7個になった。STEP 3とSTEP 4では目的のツールに加えて用語集も呼ばれた。ツール一覧とトレースを見比べると、公開されている機能と、各質問でモデルが選んだ機能を確認できた。

## 宿題

### 実装

- 取り組んだレベル：実装
- 実施内容：用語集から指定回の用語を1つ選び、確認問題と答えを返す `make_quiz(lecture)` を作成してMCPサーバーに公開した。該当する用語がない場合は、利用可能な講義回を戻り値に含め、再指定できるようにした。
- 検証結果：`gemini-3.8-flash` で第2回のクイズを試すと、`glossary_make_quiz({'lecture': 2})` が呼ばれ、「学習率」の問題と答えが返った。ローカル環境で `AIE_MODEL=gemini-3.8-flash` を指定し、「第99回のクイズを作って」を `--trace` 付きで再実行した。次の結果がモデルに渡り、回答にも選択可能な講義回が示された。

  ```text
  [tool call]   glossary_make_quiz({'lecture': 99})
  [tool return] glossary_make_quiz -> 第99回の用語は用語集にありません。第1回、第2回、第3回、第4回、第6回から選んでください。…
  ```

  同じメッセージで `ValueError` を送出した場合は、`[tool error]` に `Error executing tool make_quiz` が出て、用語集への追加呼び出しが発生した。提出用ブランチの `uv run --frozen pytest -q` ではテスト24件とサブテスト35件が通過した。
- 考察（気づき・疑問）：範囲外の入力は、利用できる回を `return` で伝えると、モデルが具体的な修正方法を案内できた。用語集には第5回の用語が収録されていないため、最小値と最大値で範囲を決めると第5回も受け付けてしまう。実際に用語がある回から候補を作るようにした。

### 発展

- 取り組んだレベル：発展
- 実施内容：2026年11月30日に [OpenAIのCodex公式ドキュメント](https://developers.openai.com/codex/mcp) を参照し、演習の `app/mcp_servers.json` と比較した。
- 比較結果：

  | 観点 | 演習のエージェント | Codex |
  | --- | --- | --- |
  | 設定を書く場所 | `app/mcp_servers.json` の `mcpServers` にサーバー名をキーとして追加 | `config.toml` の `[mcp_servers.<名前>]` に記載。CLIの `codex mcp add` でも登録できる |
  | コマンド起動 | `glossary` に `command` と `args` を設定 | `[mcp_servers.glossary]` に `command = "uv"` と `args = ["run", "python", "-m", "app.mcp_server"]` を設定。CLIでは `codex mcp add glossary -- uv run python -m app.mcp_server` |
  | URL接続 | `aws` の `url` にサーバーのURLを指定 | `[mcp_servers.aws]` の `url` に同じURLを指定。CLIでは `codex mcp add aws --url https://knowledge-mcp.global.api.aws` |
  | 有効になる範囲 | この演習の `app.mcp_agent` が、同じディレクトリにあるJSONを読む | `~/.codex/config.toml` はユーザー設定。プロジェクトの `.codex/config.toml` は、そのプロジェクトを信頼済みにすると読み込まれる |

  Codex CLI 0.147.0 の `codex mcp get --json` に `-c` で用語集サーバーの一時設定を渡し、ローカル環境で再確認した。`transport.type` は `stdio` で、`command` と `args` は表の指定どおりだった。同じコマンドで確認したAWS設定の `transport.type` は `streamable_http` だった。
- 考察（気づき・疑問）：JSONからTOMLに変わっても、サブプロセスを起動する接続には `command` と `args`、運用済みのサーバーへの接続には `url` を使う。Codexで `uv run python -m app.mcp_server` を起動するときは、`app` を読み込めるように、必要に応じて `cwd` で教材リポジトリを指定できる。
