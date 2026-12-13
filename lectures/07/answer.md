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
- STEP 4 の `cloudfront_distribution_id`：E3JFN6BPU80T7B
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-13T01:08:59.356000+00:00 2026/12/13/[$LATEST]b21a4f1355d64aa2a6d30c03a54f57c5 Using model: us.amazon.nova-lite-v1:0
2026-12-13T01:09:00.195000+00:00 2026/12/13/[$LATEST]b21a4f1355d64aa2a6d30c03a54f57c5 Bedrock response: {"output": {"message": {"content": [{"text": "私はOpen Assistantです。人間の知識をもとに、さまざまな質問に対して回答を提供するAIアシスタントです。どんな質問でもお気軽にどうぞ。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 5, "outputTokens": 39, "totalTokens": 44, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T01:09:00.197000+00:00 2026/12/13/[$LATEST]b21a4f1355d64aa2a6d30c03a54f57c5 REPORT RequestId: ad0eaeed-0f8d-41d0-810d-1a724a56410c    Duration: 2819.70 ms    Billed Duration: 3220 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 400.17 ms
```

- 気づき・疑問：
```
Terraformを利用することで、複数のAWSサービスの設定やサービス間の接続をコードで管理し、短時間で環境を構築できることを実感しました。
また、「あなたは誰ですか？」という簡単な質問に対しても、約3秒の処理時間を要したことが印象的でした。ログを確認すると、Bedrockの呼び出し前後のログ間隔は約0.8～1.4秒であり、それ以外の処理にも相応の時間を要していました。
LLMを利用したシステムの応答速度を改善する際には、モデルの推論速度だけでなく、周辺処理も含めてボトルネックを特定することが重要だと感じました。
```

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装
- やったこと：
  - 構築したチャットボットの動作及び公開範囲の確認
  - AWSリソースの構成確認
  - 実測したトークン数に基づく月額推論費用の試算

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  **① 動作**

  「あなたは誰ですか？」という質問を2回送信し、正常に回答が返ることを確認した。CloudWatch Logsから以下の実行結果を確認した。

  | 項目 | 1回目 | 2回目 |
  |---|---|---|
  | 実行日時（JST） | 2026/12/13 10:08:59 | 2026/12/13 10:15:25 |
  | 使用モデル | us.amazon.nova-lite-v1:0 | us.amazon.nova-lite-v1:0 |
  | 入力トークン数 | 5 | 5 |
  | 出力トークン数 | 39 | 91 |
  | 合計トークン数 | 44 | 96 |
  | Lambda実行時間 | 2819.70ms | 3112.76ms |
  | Lambda初期化時間 | 400.17ms | 344.20ms |
  | Lambda課金対象時間 | 3220ms | 3457ms |

  **② 公開範囲**

  - 画面のURL：インターネット上に公開されており、URLを知っていればログイン画面にアクセスできる。
  - API：インターネット経由でアクセスできるが、チャットAPIの利用には認証が必要となる。
  - サインアップ：一般利用者による自由なサインアップはできず、指定した利用者がログインできる構成となっている。
  - 未認証時の制限：認証情報を付与せずにAPIを呼び出したところ、HTTP 401が返り、未認証の利用者は回答を取得できないことを確認した。

  **③ 構成**

`terraform state list`を実行し、36個の管理対象リソースと8個のデータソースを確認した。
「演習で作るアプリ」の各役割と、主要なTerraformリソースの対応関係は以下のとおりである。

| 役割 | AWSのサービス | 定義しているTerraformのファイル | 主なTerraformリソース |
|---|---|---|---|
| 画面の配信（CDN） | Amazon CloudFront | `frontend_hosting.tf` | `aws_cloudfront_distribution.website` |
| 画面ファイルの保存 | Amazon S3 | `frontend_hosting.tf`、`frontend_upload.tf` | `aws_s3_bucket.website`、`aws_s3_object.frontend`、`aws_s3_object.index_html` |
| 利用者の認証 | Amazon Cognito | `cognito.tf` | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| APIの入口 | Amazon API Gateway | `api_gateway.tf` | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_integration.chat_post` |
| アプリの処理 | AWS Lambda（Python） | `lambda.tf`、`simplechat/lambda/index.py` | `aws_lambda_function.chat` |
| 回答の生成 | Amazon Bedrock（Amazon Nova Lite） | `lambda.tf` | `aws_lambda_function.chat` |
| ログ | Amazon CloudWatch Logs | `lambda.tf` | `aws_cloudwatch_log_group.chat_lambda` |

  **④ 月額試算**

実際の利用に近い条件で試算するため、以下の質問を10回送信し、CloudWatch Logsから入力・出力トークン数の平均値を算出した。

質問内容：

「私はカクテル初心者です。
はじめに、ギムレットを作ってみたいと考えています。
初心者向けに分かりやすく作り方を教えて」

試算前提は以下のとおりとした。

| 項目 | 前提条件 |
|---|---|
| 利用者数 | 100人 |
| 1人1日あたりの質問数 | 10回 |
| 月間利用日数 | 20日 |
| 月間質問数 | 20,000回 |
| 使用モデル | Amazon Nova Lite（us.amazon.nova-lite-v1:0） |
| 入力トークン数（10回の実測平均） | 36 |
| 出力トークン数（10回の実測平均） | 458.3 |
| 入力単価（100万トークンあたり） | 0.06 USD |
| 出力単価（100万トークンあたり） | 0.24 USD |

月額推論費用：

20,000 ×（36 × 0.06 ÷ 1,000,000 ＋ 458.3 × 0.24 ÷ 1,000,000）
＝ 2.24304 USD/月（約2.24 USD/月）

なお、上記はBedrockの推論費用であり、その他AWS環境の費用は含まない。
また、10回中5回は出力トークン数が512に達し、回答が途中で終了していた。出力上限の変更や会話履歴の蓄積によって、実際の利用時には費用が増加する可能性がある。

料金参照先：https://aws.amazon.com/bedrock/pricing/


- AI ツールを使った箇所と、自分で確かめた範囲：
  - ChatGPTを利用して、実行ログの読み解き、AWSサービスの役割の整理、月額推論費用の試算を行った。
  - AWS環境の構築、ブラウザからの質問送信、curlによる未認証アクセスの拒否確認、CloudWatch Logsの取得は自分で実施し、結果を確認した。

- 気づき・疑問：
  - 同じ質問でも回答内容や出力トークン数が異なるため、処理時間や費用を評価する際には、複数回の計測が必要であると感じた。
  - また、10回中5回で出力トークン数が上限に達し、回答が途中で終了したことから、生成設定が費用だけでなく回答品質にも影響することを実感した。
  - 今回の月額試算では推論費用が非常に小さかったが、実際の業務システムでは、会話履歴やRAGによる参照情報の追加によって入力トークン数が増加するため、実際の利用形態を想定した試算が重要だと感じた。

### 実装 の記録
- 変更したところと理由：
  `simplechat/lambda/index.py`のmaxTokensを512→1024へ変更。出力トークン試算の際に、回答が上限に到達して途中で終了してしまったため。
- plan の差分（最後の行と、変わるリソース）：
  - `aws_lambda_function.chat`の`source_code_hash`が更新されることを確認した（update in-place）。
  - Plan: 0 to add, 1 to change, 0 to destroy.
- 変更の前後の結果（同じ質問での違い）：
  変更前と同じ質問を10回送信し、CloudWatch Logsから実行結果を確認した。

  | 項目 | 変更前 | 変更後 |
  |---|---:|---:|
  | maxTokens | 512 | 1024 |
  | 平均入力トークン数 | 36 | 36 |
  | 平均出力トークン数 | 458.3 | 506.8 |
  | 平均Lambda実行時間 | 3.236秒 | 3.743秒 |
  | 出力上限による途中終了回数 | 5回 | 0回 |
  | 月額推論費用 | 2.24304 USD | 2.47584 USD |

  出力トークン数の上限を2倍にした結果、回答の途中終了がなくなった。一方、平均出力トークン数の増加は約10.6%、月額推論費用の増加は約10.4%にとどまった。
  なお、変更後もギムレットの材料に誤りがあり、出力トークン数の上限を増やすことが回答内容の正確性の向上につながるわけではないことが分かった。

- 戻し方と、戻した結果：
  - `git restore -- ../lambda/index.py`を実行し、maxTokensを512に戻した。
  - `git diff`で差分がないことを確認した。
  - `terraform plan -out=day7.tfplan`を実行し、`aws_lambda_function.chat`の`source_code_hash`が変更前の値に戻ることを確認した。
  - `terraform apply day7.tfplan`による再デプロイ後、同じ質問を5回送信した。5回中2回で出力トークン数が512に達し、回答が途中で終了したことから、変更前の設定に戻ったことを確認した。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
