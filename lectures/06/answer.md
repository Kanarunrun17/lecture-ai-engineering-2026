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

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
