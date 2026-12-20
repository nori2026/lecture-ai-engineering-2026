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
- STEP 4 の `cloudfront_distribution_id`：E2XS5IU1J29NS2
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-02T05:42:47.726000+00:00 2026/12/02/[$LATEST]0abbfcda195d41848993d8029deb6e92 Using model: us.amazon.nova-lite-v1:0
2026-12-02T05:42:48.693000+00:00 2026/12/02/[$LATEST]0abbfcda195d41848993d8029deb6e92 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどのようなお手伝いが必要ですか？質問や話したいことがありましたら、遠慮なく教えてくださいね。楽しい会話をしましょう！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 36, "totalTokens": 39, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T05:42:48.706000+00:00 2026/12/02/[$LATEST]0abbfcda195d41848993d8029deb6e92 REPORT RequestId: 0928a383-68ba-4e91-b12b-512f054e9d9e    Duration: 2693.62 ms    Billed Duration: 3038 ms        Memory Size: 128 MB  Max Memory Used: 90 MB   Init Duration: 344.26 ms
2026-12-02T05:43:01.170000+00:00 2026/12/02/[$LATEST]0abbfcda195d41848993d8029deb6e92 Using model: us.amazon.nova-lite-v1:0
2026-12-02T05:43:02.513000+00:00 2026/12/02/[$LATEST]0abbfcda195d41848993d8029deb6e92 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、リアルタイムの気象情報を提供することはできません。最新の気温や天気予報については、天気予報サイトや気象アプリをご利用いただくことをお勧めします。例えば、Yahoo!天気やウェザーニュースなどが便利です。\n\n大阪の天気をチェックして、素敵な一日をお過ごしください！他にお手伝いできることがあれば、いつでも聞いてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 52, "outputTokens": 98, "totalTokens": 150, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T05:43:02.515000+00:00 2026/12/02/[$LATEST]0abbfcda195d41848993d8029deb6e92 REPORT RequestId: 4615d170-2144-4167-942e-3750e6cce9e8    Duration: 1344.54 ms    Billed Duration: 1345 ms        Memory Size: 128 MB  Max Memory Used: 90 MB
```

- 気づき・疑問：実際のAWSの運用をすることができて楽しめました。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装
- やったこと：Terraform で simplechat（36 リソース）を自分の AWS アカウントにデプロイし、画面・API・ログで動作を確かめた。基礎の記録（動作・公開範囲・構成・月額試算）を書き、実装で `maxTokens` を 512 から 100 に変えて再デプロイし、元に戻した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-02、ログで確認。使ったモデルは `us.amazon.nova-lite-v1:0`（us-east-1）。「こんにちは」で入力3・出力36トークン、「天気」で入力52・出力98トークン。実行時間は約1.3〜2.7秒（Billed 1345〜3038 ms）、メモリは128MBのうち最大90MB。
  - 公開範囲：画面（CloudFront の URL）は、URL を知っていれば誰でも開ける。ただし、ログインしないとチャットは使えない。API（API Gateway の `/chat`）は Cognito の認証つきで、トークンなしで呼ぶと `HTTP/2 401`。サインアップは、管理者が作成したユーザーだけ。
  - 構成：`terraform state list` で確認。画面の配信は CloudFront（`aws_cloudfront_distribution.website`）、画面ファイルの保存は S3（`aws_s3_bucket.website` と `aws_s3_object.*`）、認証は Cognito（`aws_cognito_user_pool.chatbot`）、API の入口は API Gateway（`aws_api_gateway_rest_api.chatbot`、Cognito の authorizer 付き）、アプリの処理は Lambda（`aws_lambda_function.chat`）、ログは CloudWatch Logs（`aws_cloudwatch_log_group.chat_lambda`）。回答の生成は Bedrock の Nova Lite で、専用のリソースはなく、IAM の権限（`aws_iam_role_policy.chat_lambda_bedrock`）と Lambda の環境変数 `MODEL_ID` で呼び出す。
  - 月額試算：利用者100人 × 1日10回 × 20日 = 20,000回/月と仮定。単価は Nova Lite の入力 $0.06・出力 $0.24（どちらも100万トークンあたり。公式ページで確認した値に書き換える）。推論の月額 = 20,000 ×（入力 × 入力単価 ＋ 出力 × 出力単価）。「天気」（入力52・出力98）の規模なら約 $0.53、出力が上限の512トークンに達する長い回答（入力10）なら約 $2.47。出力の長さが月額を左右する。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含めていない（無料利用枠の条件は別に確認する）。
  - AI ツールを使った箇所と、自分で確かめた範囲：手順の説明、`answer.md` の文面の下書き、月額試算の計算に Claude を使った。コマンドの実行、plan と apply の結果、ログの数値は、自分の環境で実行して確かめた。単価は、公式ページで照合する。
  - 気づき・疑問：詳しい質問だと、変更前の512トークンでも回答が途中で切れた。maxTokens は、回答の長さと実行時間（料金）の両方に効く。会話を続けると、履歴が入力トークンに含まれて増える。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py` 195行目の `maxTokens` を 512 から 100 に変更した。出力の上限を下げると、1か所の変更で、回答の途中打ち切りと出力トークン数・実行時間の変化を観察できるため。
- plan の差分（最後の行と、変わるリソース）：変わるのは `aws_lambda_function.chat` の `source_code_hash` だけ（update in-place）。最後の行は「Plan: 0 to add, 1 to change, 0 to destroy.」S3・CloudFront の削除や置き換えは出なかった。
- 変更の前後の結果（同じ質問での違い）：質問は「日本の四季について、詳しく説明してください。」。変更前は outputTokens 512、Duration 5846 ms で、回答は「文化的特徴」の途中まで出た。変更後は outputTokens 100、Duration 2902 ms で、回答は「春」の途中で終わった。どちらも stopReason は max_tokens（変更前から、この質問は 512 でも上限に達していた）。inputTokens は 10 → 537 に増えたが、同じ会話を続けたため履歴が入力に含まれたからで、変更の影響ではない。
- 戻し方と、戻した結果：`git restore simplechat/lambda/index.py` で戻し、plan（1 to change）と apply をした。同じ質問で outputTokens が 512 に戻り、回答も変更前と同じ位置で終わった（Duration 5565 ms）。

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
