# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：EQUYHX212OR74
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-25T09:33:52.554000+00:00 2026/12/25/[$LATEST]7973b6f82fd14072b8cccd45cf06023a Using model: us.amazon.nova-lite-v1:0
2026-12-25T09:33:53.554000+00:00 2026/12/25/[$LATEST]7973b6f82fd14072b8cccd45cf06023a Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私はオープンアシスタントという人工知能のモデルです。あなたの質問に答えるためにここにいます。何かお手伝いできることがあれば、ぜひ教えてください。例えば、情報の提供、アドバイス、クリエイティブなアイデアなど、どんなことでも喜んでお手伝いします。どうぞお気軽にお問い合わせください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 84, "totalTokens": 91, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-25T09:33:53.574000+00:00 2026/12/25/[$LATEST]7973b6f82fd14072b8cccd45cf06023a REPORT RequestId: 9efd7243-72e9-4c06-8656-6d89976a121b    Duration: 2879.16 msBilled Duration: 3209 ms Memory Size: 128 MB     Max Memory Used: 91 MB  Init Duration: 329.30 ms
```

- 気づき・疑問：ユーザ認証の仕組みといった自作するには非常に難度が高いものも、AWSのマネージドサービスを使うことで簡単に取り入れることがで切るということ。一方で、このような前提の知識なくAIとの壁打ちでサービスを作って公開するのは怖いということ。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：初回デプロイを完了し、動作確認を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
     - 動作：
          - 時刻：2026-12-25T09:58:54.119000+00:00 (UTC時刻)
          - 使ったモデル：us.amazon.nova-lite-v1:0
          - トークン数：
               - 初回："inputTokens": 15, "outputTokens": 512, "totalTokens": 527, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0
               - 2往復：inputTokens": 543, "outputTokens": 462, "totalTokens": 1005, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0
               - 3往復："inputTokens": 1015, "outputTokens": 512, "totalTokens": 1527, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0
          - 実行時間：
               - 初回：Duration: 4580.03 msBilled Duration: 4908 ms 
               - 2往復：Duration: 2501.25 msBilled Duration: 2502 ms
               - 3往復：Duration: 4266.78 msBilled Duration: 4267
     - 公開範囲：
          - URLを開く: 誰でも可能
          - API: APIでチャットをするには認証が必要
          - サインアップ：Terraformでallowed_emailesに記載したメールアドレスのユーザのみ
          - ログインしないとできないこと：サインアップしてチャット画面を開くこと、APIでのチャット
     - 構成：下記の表
     - 月額試算：下記の仮定で計算する
          - 1回の質問あたり、3往復チャットをすると仮定
          - 1か月あたり、利用者100名で、一日10回チャットを行い、20日使用すると仮定
          - 入出力トークンは上記の実測より
               - 入力：15 + 543 + 1,015 ＝ 1,573トークン/3往復
               - 出力：512 + 462 + 512 ＝ 1,486トークン/3往復
          - 月20,000回行われると、推定料金は約 $9.02 USD

| 役割 | 該当する Terraform state のリソース |
|---|---|
| 画面の配信（CDN） | `aws_cloudfront_distribution.website`<br>`aws_cloudfront_origin_access_control.website` |
| 画面ファイルの保存 | `aws_s3_bucket.website`<br>`aws_s3_bucket_public_access_block.website`<br>`aws_s3_bucket_cors_configuration.website`<br>`aws_s3_bucket_policy.website`<br>`aws_s3_object.index_html`<br>`aws_s3_object.config_js`<br>`aws_s3_object.frontend[...]` |
| 利用者の認証 | `aws_cognito_user_pool.chatbot`<br>`aws_cognito_user_pool_client.chatbot`<br>`aws_cognito_user.allowed[0]`<br>`aws_api_gateway_authorizer.cognito` |
| API の入口 | `aws_api_gateway_rest_api.chatbot`<br>`aws_api_gateway_resource.chat`<br>`aws_api_gateway_method.chat_post`<br>`aws_api_gateway_integration.chat_post`<br>`aws_api_gateway_deployment.chatbot`<br>`aws_api_gateway_stage.prod` |
| アプリの処理 | `aws_lambda_function.chat` |
| 回答の生成（Amazon Bedrock） | `aws_iam_role_policy.chat_lambda_bedrock` |
| ログ | `aws_cloudwatch_log_group.chat_lambda` |
     
- AI ツールを使った箇所と、自分で確かめた範囲：構成の理解、API単価の読み取り、計算をAIの補助で行った。
- 気づき・疑問：想像していたよりも利用料金が安く感じた。普段使うようなAIはエージェント的な動作をして大量にトークンを消費しているため料金が高くなっていて、今回のような単純な質問に対する答えをエージェント的な動作なく行うだけであれば利用料は抑えられると気付いた。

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

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-******-us-east-1 を削除しました。
