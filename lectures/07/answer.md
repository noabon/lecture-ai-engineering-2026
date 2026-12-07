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
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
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
- STEP 4 の `cloudfront_distribution_id`：`E39GWWHYHY5SJ`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T06:12:27.106000+00:00 2026/12/07/[$LATEST]466d29410de243df9599480e2db535cf Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:12:28.090000+00:00 2026/12/07/[$LATEST]466d29410de243df9599480e2db535cf Bedrock response: {"output": {"message": {"content": [{"text": "昔、ある村に年頃の男の子が生まれましたが、両親は病気で亡くなってしまいました。男の子は親戚の家を転々としましたが、どこも受け入れてくれず、最終的に山に入っていきました。そこで老いた猿、犬、キジに出会い、契約を結び、鬼退治の旅に出発しました。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 84, "totalTokens": 95, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026/12/07/[$LATEST]466d29410de243df9599480e2db535cf REPORT RequestId: 0b21848b-f1eb-45b0-8505-a8ad30977c88   Duration: 2693.03 ms   Billed Duration: 2963 ms        Memory Size: 128 MB     Max Memory Used: 90 MB Init Duration: 269.10 ms
```

- 気づき・疑問：ログインなしで API を呼ぶと `401 Unauthorized` になり、認証が必要なことを確認できた。Bedrock の応答ログには、モデル名と入出力トークン数が記録されていた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎まで完了
- やったこと：Terraform の plan で作成内容を確認して AWS にデプロイし、ログイン後のチャット応答、ログイン前の API 応答、Lambda のログを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  **動作**

  - 実行時刻：2026-12-07 06:12 UTC
  - 使用モデル：`us.amazon.nova-lite-v1:0`
  - ログで確認した1回分のトークン数：入力 11、出力 84（合計 95）
  - Lambda の実行時間：2693.03 ms（約 2.69 秒）
  - Lambda の最大メモリ使用量：90 MB / 128 MB
  - 初回起動時間：269.10 ms

  **公開範囲**

  - チャット画面は CloudFront の URL から開けるが、利用には Cognito のログインが必要。
  - ログインできるのは `allowed_emails` に登録したメールアドレスだけで、画面からのサインアップはできない。
  - ログインせずに API を呼び出すと `HTTP/2 401` が返り、認証されていないリクエストが拒否された。
  - 公開 URL は共有しない。

  **構成**

  - CloudFront：チャット画面を配信する。
  - S3：画面ファイル（`index.html`、JavaScript、CSS、`config.js`）を保存する。`terraform state list` では `aws_s3_bucket.website`、`aws_s3_object.*` などを確認した。
  - Cognito：利用者のログインを管理する。
  - API Gateway：チャット API の入口となり、Cognito の認証を確認する。
  - Lambda：`aws_lambda_function.chat` としてアプリの処理を実行し、Bedrock に質問を送り回答を返す。
  - Bedrock：Amazon Nova Lite で回答を生成する。
  - CloudWatch Logs：Lambda の実行ログを保存する。
  - `aws_lambda_permission.api_gateway` は API Gateway が Lambda を呼び出すための許可。

  **月額推論料金の試算**

  試算条件：

  - 利用回数：100人 × 1日10回 × 20日 ＝ 20,000回／月
  - リージョン：`us-east-1`
  - モデルID：`us.amazon.nova-lite-v1:0`
  - 1回あたりのトークン数：入力 11、出力 84
  - 参考単価：入力 0.06 USD／100万トークン、出力 0.24 USD／100万トークン

  計算：

  - 入力料金：20,000 × 11 ÷ 1,000,000 × 0.06 ＝ 0.0132 USD
  - 出力料金：20,000 × 84 ÷ 1,000,000 × 0.24 ＝ 0.4032 USD
  - 月額推論料金：0.0132 ＋ 0.4032 ＝ **0.4164 USD**

  これは無料利用枠を差し引く前の Bedrock 推論料金の試算であり、Lambda、API Gateway、CloudFront、S3、CloudWatch Logs、Cognito の料金は含まない。トークン数は1回分のログから取得した値で平均とは限らず、会話履歴や回答の長さによって料金は変動する。公式料金ページでは対象リージョンの単価を直接確認できなかったため、AWS公式ブログに掲載された米国東部（オハイオ）の単価を参考にした。

  参照先（確認日：2026-12-07）：

  - [Amazon Bedrock 公式料金ページ](https://aws.amazon.com/bedrock/pricing/)
  - [AWS公式ブログ（参考単価）](https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/)

- AI ツールを使った箇所と、自分で確かめた範囲：AI に演習手順・Terraform のリソースの役割・料金計算の説明と確認を依頼し、answer.md の記録整理にも利用した。AWS へのログイン、plan/apply、チャットの動作、401 応答、Lambda ログとトークン数は自分で実行・確認した。
- 気づき・疑問：ログインなしの API 呼び出しが 401 となり、認証の入口が API Gateway にあることを確認できた。Bedrock の推論料金はトークン数で見積もれるが、実際の月額には他の AWS サービス料金も加わる。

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
