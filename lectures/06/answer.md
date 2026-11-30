# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
  - aws_aws___search_documentation({'search_phrase': 'Using versioning S3 developer guide', 'topics': ['general']})
- 気づき・疑問：
  - エージェントのコードは変えず、`app/mcp_servers.json` に数行足すだけでツールが 1 個 → 2 個 → 7 個に増えた。
  - aws を足すとツールが 5 個増え、STEP 4 の入力は 11,257 tokens（STEP 2 は 715 tokens）になった。ツールの説明文や検索結果の分だけ、1 回あたりのトークンが増える。
  - AWS のツール名は `aws_aws___search_documentation` で、`aws_` が二重になっている。サーバー側のツール名がもともと `aws___` で始まり、そこに設定ファイルのサーバー名 `aws_` が付くため。
  - fetch の説明文は英語のまま「インターネットに接続できるようになった」とモデルに伝えている。外部のサーバーの説明文がモデルの振る舞いを変えることが分かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を 1 行足し、`get_lecture_summary` を MCP のツールとして公開した。エージェント側（`app/mcp_servers.json`、`app/mcp_agent.py`）は変えていない。
- 結果：
  - `--list-tools` のツールが 7 個から 8 個に増え、`glossary_get_lecture_summary`（引数 `{"lecture": integer}`）が表示された。
  - 「第2回では何を学びますか？」の [tool call]：glossary_get_lecture_summary({'lecture': 2})。第2回の要点（ファインチューニングと LoRA）をもとに答えた。
  - `uv run pytest -q`：29 passed
- 気づき・疑問：
  - エージェントは起動のたびにサーバーへツールの一覧を問い合わせるので、変えるのはサーバー側だけでよかった。
  - 引数の型（integer）と説明文は、関数の型ヒントと docstring から自動で作られる。「第2回」という言葉から、モデルが `lecture: 2` を自分で組み立てていた。
  - 疑問：stdio のサーバーは起動のたびに立ち上がり直すので、ここではツールの追加がすぐ反映された。HTTP で常に動かしているサーバーでは、サーバーを再起動しないと反映されないのか。
