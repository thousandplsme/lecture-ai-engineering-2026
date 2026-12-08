
# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：
  Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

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
      + logging_config    (known after apply)
      + tracing_config    (known after apply)
    }
```

- STEP 4 の apply の最後の行：
  Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の `cloudfront_distribution_id`：
  E37B0Q1CQ3ARZX

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
  HTTP/2 401

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T07:21:23.863000+00:00 2026/12/07/[$LATEST]ab94518525b34d81b29dfb1cdd9bc687 Using model: us.amazon.nova-lite-v1:0
2026-12-07T07:21:25.332000+00:00 2026/12/07/[$LATEST]ab94518525b34d81b29dfb1cdd9bc687 Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I help you today? If you have any questions or need assistance, feel free to ask and I'll do my best to provide you with helpful information and support. Whether you're looking for advice, information on a specific topic, or just want to chat, I'm here to help.\n\nIf you're not sure where to start, here are a few examples of the types of questions you might ask:\n\n- \"What are some tips for improving my productivity at work?\"\n- \"Can you tell me more about the history of a particular country or culture?\"\n- \"What are the best practices for investing in the stock market?\"\n- \"How can I troubleshoot a technical issue with my computer or device?\"\n\nRemember, I'm here to help in any way I can, so don't hesitate to ask if you have a question or need assistance."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 194, "totalTokens": 195, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T07:21:25.334000+00:00 2026/12/07/[$LATEST]ab94518525b34d81b29dfb1cdd9bc687 REPORT RequestId: 2bfb872e-9789-489a-8ccc-72197399b107    Duration: 3202.35 ms    Billed Duration: 3544 ms    Memory Size: 128 MB    Max Memory Used: 90 MB    Init Duration: 341.29 ms
```

- 気づき・疑問：
  - Terraformを利用することで、複数のAWSサービスをまとめて構築できることを確認した。
  - 未認証のAPIリクエストがHTTP 401となり、認証によるアクセス制限が機能していることを確認した。
  - CloudWatch Logsから、使用モデルやトークン数、Lambdaの実行時間を確認できた。

## 宿題

- どこまで進んだか：実装（変更後の動作確認まで）

- やったこと：
  - TerraformによるAWS環境の構築
  - チャットボットの動作確認
  - 認証されていないAPIリクエストの拒否確認
  - CloudWatch Logsによる実行結果の確認
  - Lambdaの最大出力トークン数の変更と比較

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：ブラウザからログインし、Helloと入力してモデルから回答が返ることを確認した。
  - 公開範囲：CloudFront経由でWeb画面にアクセスできるが、チャットAPIの利用にはCognitoによる認証が必要である。未認証のAPIリクエストはHTTP 401となった。
  - 構成：S3とCloudFrontによるフロントエンド配信、Cognitoによる認証、API GatewayとLambdaによるバックエンド処理、Amazon Bedrockによる推論、CloudWatch Logsによるログの記録。
  - 使用モデル：us.amazon.nova-lite-v1:0
  - 月額試算：
    - 100人が1日10回、月20日利用すると仮定する。
    - 月間リクエスト数：20,000回
    - 1回あたりの実測値：入力1トークン、出力194トークン
    - 月間入力トークン数：20,000
    - 月間出力トークン数：3,880,000
    - 入力単価：100万トークンあたり0.06 USD
    - 出力単価：100万トークンあたり0.24 USD
    - 月額推論費用：0.9324 USD
    - 今回の試算はBedrockの推論費用のみであり、その他のAWSサービスの費用や会話履歴の増加は含まない。

- AI ツールを使った箇所と、自分で確かめた範囲：
  - ChatGPTを使用して、作業手順の整理、コマンドの確認、Terraformのplanの読み取り、ログの分析、費用試算、解答の整理を行った。
  - コマンドの実行、Terraformのplanとapplyの結果、ブラウザでのログインとチャットボットの動作、未認証APIの応答、CloudWatch Logs、コード変更後の動作は自分で確認した。

- 気づき・疑問：
  - IaCによってインフラ構成をコードで管理し、変更前に影響範囲を確認できることが分かった。
  - 出力トークン数の制限は推論費用の削減につながる一方、回答の品質や完全性を損なう可能性がある。
  - 実際の運用では、費用と回答品質のバランスをどのように設定するべきか疑問に感じた。

### 実装 の記録

- 変更したところと理由：
  simplechat/lambda/index.pyのinferenceConfigにあるmaxTokensを512から32に変更した。出力トークン数の制限による回答内容、実行時間、推論費用への影響を調べるためである。

- plan の差分（最後の行と、変わるリソース）：

```text
  # aws_lambda_function.chat will be updated in-place
Plan: 0 to add, 1 to change, 0 to destroy.
```

- 変更の前後の結果（同じ質問での違い）：

  両方ともHelloと入力して比較した。

  | 項目 | 変更前 | 変更後 |
  |---|---:|---:|
  | maxTokens | 512 | 32 |
  | 入力トークン数 | 1 | 1 |
  | 出力トークン数 | 194 | 32 |
  | 合計トークン数 | 195 | 33 |
  | Lambda実行時間 | 3202.35 ms | 2708.21 ms |
  | stopReason | end_turn | max_tokens |

  変更前は自然に回答が終了したが、変更後は回答が途中で切れた。出力トークン数は約83.5%減少した。

  変更後の回答：

  Hello! How can I assist you today? If you have any questions or need information on a particular topic, feel free to let me know. Whether it'

  実行時間も短くなったが、それぞれ1回のみの測定であるため、恒常的な性能改善とは断定できない。

- 戻し方と、戻した結果：
  maxTokensを32から512に戻したうえでterraform planとterraform applyを実行することで、元の設定に戻せると考えられる。提出時点では切り戻し後の動作確認は未実施。

### 発展1 の記録

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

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

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
