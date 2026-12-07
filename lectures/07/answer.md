# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`EVT7U9LGIFX4B`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T00:48:52.012000+00:00 2026/12/07/[$LATEST]200b64b3a3494c8b9c46a58011a7bc64 Using model: us.amazon.nova-lite-v1:0
2026-12-07T00:48:54.618000+00:00 2026/12/07/[$LATEST]200b64b3a3494c8b9c46a58011a7bc64 Bedrock response: {"output": {"message": {"content": [{"text": "LLMは、Large Language Model（ラージ・ランゲージ・モデル）の略称で、自然言語処理の分野で使用される人工知能モデルの一種です。これらのモデルは、膨大な量のテキストデータを使用してトレーニングされ、自然言語の理解や生成能力を向上させています。以下にLLMの主要な特徴と応用例を示します。\n\n### 主要な特徴\n1. **大規模なデータセット**：膨大な量のテキストデータ（書籍、ウェブサイト、論文など）を使用してトレーニングされます。\n2. **深層学習**：深層ニューラルネットワーク（主に変換モデルや疎結合ニューラルネットワーク）を使用して、言語の構造や文脈を理解します。\n3. **多様な言語能力**：文法の理解、意味の解釈、文脈に基づく応答生成など、幅広い自然言語処理タスクに対応できます。\n4. **転移学習**：一度トレーニングされたモデルを、特定のタスクに応じた微調整を行うことで、新しいタスクにも応用可能です。\n\n### 応用例\n1. **チャットボット**：顧客サービスや情報提供のための対話システムの構築。\n2. **翻訳サービス**：異なる言語間の翻訳タスクの自動化。\n3. **コンテンツ生成**：記事、レポート、ストーリーなどのテキスト生成。\n4. **検索エンジンの改善**：より自然な言語での検索クエリの理解と応答の生成。\n5. **教育ツール**：学習補助や質問応答システムの開発。\n\n### 代表的なLLMモデル\n- **GPT（Generative Pre-trained Transformer）**：OpenAIが開発したシリーズで、さまざまなバージョンがあります（例：GPT-2、GPT-3、GPT-4）。\n- **BERT（Bidirectional Encoder Representations from Transformers）**：Googleが開発した言語理解モデル。\n- **RoBERTa（A Robustly Optimized BERT Pretraining Approach）**：BERTの改良版。\n\nこれらのモデルは、自然言語処理技術の進歩を大きく牽引し、様々な産業やサービスに応用されています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 506, "totalTokens": 509, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T00:48:54.633000+00:00 2026/12/07/[$LATEST]200b64b3a3494c8b9c46a58011a7bc64 REPORT RequestId: 03be6abf-6207-42f3-82dd-aa42cab267dd	Duration: 4429.87 ms	Billed Duration: 4789 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 358.62 ms
```

- 気づき・疑問：
  - 手元に業務用の default プロファイルがあるため、アカウントの取り違えに注意した。`allowed_account_ids` で守られるのは Terraform だけで、`setup-state-bucket.sh` や `aws` コマンドは、実行前に `AWS_PROFILE` とアカウント ID を自分で確かめる必要があった
  - plan の `will be read during apply` の行は、リソースの作成ではなく、apply のときに情報を読むだけの行だと分かった
  - ログインせずに呼ぶと、Lambda ではなく API Gateway が 401 を返すので、Lambda も Bedrock も料金がかからない
  - 疑問：Lambda のログに回答の全文が残る。本番で会話の内容をログに残してよいか、残すなら保存期間をどうするか

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 5 までの結果をもとに、動作・公開範囲・構成を確かめ、AWS の価格表 API（`aws pricing get-products`）で単価を調べて月額を試算した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

#### 動作

| 項目 | 値 |
|---|---|
| 時刻 | 2026-12-07 00:48:52 UTC（日本時間 09:48） |
| 使ったモデル | `us.amazon.nova-lite-v1:0`（`Switching to the shared Bedrock role` の行はなく、自分のアカウントの Bedrock で動いた） |
| トークン数 | 入力 3、出力 506（合計 509）。`stopReason` は `end_turn` で、途中で切れていない |
| 実行時間 | Duration 4,429.87 ms（課金 4,789 ms）。初回の起動（Init Duration）358.62 ms を含む |
| メモリ | 128 MB のうち 90 MB を使用 |

#### 公開範囲

| 対象 | 誰が使えるか | 根拠 |
|---|---|---|
| 画面の URL（CloudFront） | URL を知っていれば誰でも、画面のファイル（HTML・JS・CSS）を読み込める。ただし表示されるのはログイン画面だけ | CloudFront には認証がない。S3 のバケットは一般公開を禁止し（`aws_s3_bucket_public_access_block`）、CloudFront からだけ読める（`aws_cloudfront_origin_access_control`） |
| API（`POST /chat`） | Cognito でログインした利用者だけ | `aws_api_gateway_authorizer.cognito`（`COGNITO_USER_POOLS`）。ログインせずに呼ぶと `HTTP/2 401` が返ることを確かめた。このとき Lambda は呼ばれない |
| API（`OPTIONS`） | 誰でも | CORS のプリフライトの応答だけで、Lambda も Bedrock も呼ばない |
| サインアップ | 誰もできない | `allow_admin_create_user_only = true`。ユーザーは Terraform（`allowed_emails`）で作った 1 人だけ |

ログインしないとできないこと：質問を送ること（Lambda・Bedrock の呼び出し）。ログインしなければ、料金のかかる推論は起きない。

#### 構成（`terraform state list` との対応）

| 役割 | リソース |
|---|---|
| 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
| 画面ファイルの保存 | `aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend["assets/..."]`（JS・CSS の 2 つ） |
| 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.*`、`aws_api_gateway_integration.*`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、`aws_api_gateway_gateway_response.cors[...]` ほか |
| アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda` |
| 回答の生成（Bedrock を呼ぶ権限） | `aws_iam_role_policy.chat_lambda_bedrock`（モデル ID は Lambda の環境変数 `MODEL_ID`） |
| ログ | `aws_cloudwatch_log_group.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |

#### 月額試算

前提：

- 質問数：利用者 100 人 × 1 日 10 回 × 20 日 = **20,000 回／月**
- 1 回のトークン数：
  - ケース A（観測した値）：入力 3、出力 506。1 回目の短い質問の値
  - ケース B（会話を続ける場合）：入力 1,000、出力 500 と仮定。会話を続けると、それまでの会話も入力に含まれるので、入力は A より大きくなる
- 単価：us-east-1、オンデマンド、無料利用枠を引く前。AWS の価格表 API（`aws pricing get-products`）で 2026-12-07 に確かめた

| 単価 | 値 |
|---|---|
| Nova Lite 入力 | $0.00006 / 1K トークン |
| Nova Lite 出力 | $0.00024 / 1K トークン |
| Lambda リクエスト | $0.20 / 100 万回 |
| Lambda 実行時間 | $0.0000166667 / GB 秒（x86） |
| API Gateway（REST） | $3.50 / 100 万回（最初の 3.33 億回まで） |
| CloudFront データ転送（北米） | $0.085 / GB（最初の 10 TB まで） |
| CloudFront HTTPS リクエスト | $0.01 / 1 万回 |
| CloudWatch Logs 取り込み | $0.50 / GB |

推論の月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）：

- ケース A：20,000 ×（3 × 0.00006 ＋ 506 × 0.00024）/ 1,000 = $0.0036 ＋ $2.43 = **約 $2.43**
- ケース B：20,000 ×（1,000 × 0.00006 ＋ 500 × 0.00024）/ 1,000 = $1.20 ＋ $2.40 = **約 $3.60**

推論以外（ケース A・B で共通。無料利用枠を引く前）：

| サービス | 計算 | 月額 |
|---|---|---|
| Lambda | リクエスト 20,000 × $0.2/100 万 ＝ $0.004。実行時間 4.789 秒 × 0.125 GB × 20,000 ＝ 11,972 GB 秒 × $0.0000166667 ＝ $0.20 | 約 $0.20 |
| API Gateway | 20,000 × $3.5/100 万（プリフライトの OPTIONS も数えると最大 2 倍） | 約 $0.07〜0.14 |
| CloudFront | 画面の読み込みを 1 人 1 日 1 回 = 2,000 回と仮定。1 回 約 0.25 MB（gzip 後）× 2,000 ＝ 0.5 GB × $0.085 ＝ $0.04。リクエスト 約 8,000 回 × $0.01/1 万 ＝ $0.008 | 約 $0.05 |
| CloudWatch Logs | 1 回あたり約 4 KB（回答の全文を `Bedrock response:` に書くため）× 20,000 ＝ 0.08 GB × $0.50 | 約 $0.04 |
| S3 | 画面ファイル 約 1 MB の保存と、CloudFront からの読み込み（キャッシュされる） | $0.01 未満 |

合計：**ケース A で約 $2.8、ケース B で約 $4.0／月**。いちばん大きいのは Bedrock の出力トークンで、全体の 6〜9 割を占める。

無料利用枠（条件は別に確かめる）：Lambda は毎月 100 万リクエストと 40 万 GB 秒、CloudFront は毎月 1 TB と 1,000 万リクエスト、CloudWatch Logs は毎月 5 GB までが、無料利用枠の対象とされている。この規模なら、Lambda・CloudFront・CloudWatch Logs の料金はほぼ 0 になる見込み。API Gateway の無料利用枠は、アカウントを作ってから 12 か月の条件があるので、配布されたアカウントで使えるかは別に確かめる。Cognito は 100 人の規模では無料の範囲と考えているが、プランごとの条件は別に確かめる（今回の試算には入れていない）。

- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude Code）を使った箇所：コマンドの実行（state 用バケットの作成、plan・apply、`curl`、ログの取得、`terraform state list`、価格表 API での単価の取得）、plan の要約、`answer.md` への記入、月額の計算
  - 自分で確かめた範囲：配布されたアカウント ID と実行先のアカウントが一致していること、`allowed_emails` に書くメールアドレス、apply を承認する判断、ブラウザでのログイン・パスワードの変更・質問して回答が返ること
- 気づき・疑問：
  - 月額の大半は Bedrock の出力トークンで、推論以外は無料利用枠でほぼ 0 になる。費用を下げるには、`maxTokens`、指示（簡潔に答えさせる）、モデルの選び方で出力を抑えるのが効く
  - 毎回それまでの会話をすべて送るので、会話が長いほど入力が増える。Lambda も Bedrock の応答を待つ時間まで課金される
  - 疑問：`us.` で始まるモデル ID（リージョンをまたぐ推論）の単価は、通常のオンデマンドと同じか。今回は同じとして計算した

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
