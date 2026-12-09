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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:
            }
        }
      + ephemeral_storage (known after apply)
      + logging_config (known after apply)
      + tracing_config (known after apply)
    }

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E1ROLTK3PD0JG1
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：Using model: Using model: us.amazon.nova-lite-v1:0
Bedrock response: {"output":{"message":{"content":[{"text":"こんにちは！今日はどんなお手伝いをしましょうか？質問や話したいことがあれば、どうぞお知らせくださいね。😊"}],"role":"assistant"}},"stopReason":"end_turn","usage":{"inputTokens":2,"outputTokens":28,"totalTokens":30}}
REPORT RequestId: 0571e3cc-5002-494f-b17a-227cc76bd571 Duration: 5905.26 ms
- 気づき・疑問：Terraformを利用してS3、CloudFront、Cognito、LambdaなどのAWSリソースをまとめて構築できることが分かった。
CloudFrontの作成には数分かかり、他のリソースより時間がかかった。ログインせずにAPIを呼び出すと401エラーになり、認証機能が正常に動作していることを確認できた。

## 宿題
<!-- 基礎・実装・発展1・発展2のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：CloudFront の公開 URL にアクセスし、登録済みメールアドレスでログインした。 ログインせずに API を呼び出したところ、HTTP/2 401 Unauthorized が返り、認証が有効であることを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）： 
【動作】「こんにちは」と送信したところ、 「こんにちは！今日はどんなお手伝いをしましょうか？」 という回答が返された。
【公開範囲】登録ユーザーのみ
【構成】画面配信：Amazon CloudFront、画面ファイル保存：Amazon S3、認証：Amazon Cognito、API：Amazon API Gateway、アプリ処理：AWS Lambda
LLM：Amazon Bedrock（Amazon Nova Lite）、ログ：Amazon CloudWatch Logs、Terraform State 保存：Amazon S3
【月額試算】
1日10回、月20日利用すると仮定し、1回あたり入力100トークン、出力1000トークンとすると、
月間入力トークン数：20,000
月間出力トークン数：200,000
Amazon Nova Lite の料金
入力：0.06ドル / 100万トークン
出力：0.24ドル / 100万トークン
より、
入力費用：0.0012ドル
出力費用：0.048ドル
合計：0.0492ドル/月（約7.4円/月）

- AI ツールを使った箇所と、自分で確かめた範囲：AIを利用して手順の確認、月額試算及び answer.md の記載内容を整理した。
 Terraform の実行、AWS へのデプロイ、ログイン、チャット送信、ログ確認は自分で実施した。
- 気づき・疑問：Terraform により複数の AWS サービスを一括で管理できることが分かった。CloudFront のデプロイには時間がかかることが分かった。
認証されていない利用者は API を実行できないことを確認できた。

### 実装 の記録

<!-- 実装に取り組んだ場合だけ書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方（実際に戻した場合はその結果）：

### 発展1 の記録

<!-- 発展1 に取り組んだ場合だけ書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：

### 発展2 の記録

<!-- 発展2 に取り組んだ場合だけ書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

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
