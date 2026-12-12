# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
aws_lambda_function.chat will be created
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：
cloudfront_distribution_id = "E3O0MDT7G6A5MQ"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Using model: us.amazon.nova-lite-v1:0
Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありません、誤解を招いてしまいました。お伝えしたいことがあれば、どうぞお聞かせください。何か特別なことや、お手伝いできることがあれば、喜んでお手伝いします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 558, "outputTokens": 52, "totalTokens": 610, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
REPORT RequestId: 254acafb-ed00-491a-811c-7329589d3c9b    Duration: 2696.48 ms    Billed Duration: 3036 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 339.05 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：
  - 別ブラウザで公開 URL を開き、ログイン前後のアクセスを確認した。
  - 短い質問（`hello`）を送り、回答が返ることを確認した。
  - ログの時刻とリクエスト ID を手がかりに、使ったモデル・トークン数・実行時間を確認した。
  - 自分の利用量を仮定し、Amazon Bedrock の公式単価を使って推論の月額を試算した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：
    - 別ブラウザで公開 URL を開き、ログイン前はログイン画面、ログイン後はチャット画面になった。
    - ログインせずに API を呼ぶと HTTP 401 になり、Lambda は呼ばれなかった。
    - ログイン後に短い質問（`hello`）を送り、回答が返った。
    - ログの時刻と `RequestId: 254acafb-ed00-491a-811c-7329589d3c9b` を照合し、`us.amazon.nova-lite-v1:0` を使ったことを確認した。
    - その実行は入力 558 トークン、出力 52 トークン、実行時間 2696.48 ms、課金時間 3036 ms、最大メモリ使用量 90 MBだった。
  - 公開範囲：
    - 公開 URL は誰でも開けるが、画面からのサインアップはできず、`allowed_emails` に登録したアドレスだけがログインできる。
    - ログイン前はチャット API を使えず、認証なしのリクエストは 401 になる。
    - ログイン後は、許可されたアドレスだけがチャットを利用できる。
  - 構成：
    - 画面：S3 の静的コンテンツと CloudFront の配信
    - 認証：Cognito User Pool・User Pool Client・許可されたユーザー
    - API：API Gateway
    - 処理：Lambda
    - 推論：Amazon Bedrock（`us.amazon.nova-lite-v1:0`）
    - ログ：CloudWatch Logs
  - 月額試算：
    - 仮定：利用者 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回
    - 1 回あたり：入力 558 トークン、出力 52 トークン（STEP 5 のログ）
    - 公式単価：Amazon Nova Lite の入力 $0.06 / 1M トークン、出力 $0.24 / 1M トークン
    - 推論の月額：`20,000 × (558 × $0.06 / 1M + 52 × $0.24 / 1M) = $0.9192`（約 $0.92）
    - 無料利用枠を引く前の推論料金のみ。Lambda、API Gateway、CloudFront、S3、CloudWatch Logs の料金は含めない。

- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールは、`answer.md` の項目整理に使った。
  - URL・認証・質問と回答・ログ・公式単価・月額の計算は、実行結果と公式料金ページで確認した。

- 気づき・疑問：
  - ログイン前は 401 で Lambda が呼ばれないため、認証を API Gateway が担っていることが確認できた。ACLやSGでルートを絞ることが重要だと感じた。
  - 会話を続けると、それまでの会話も入力トークンに含まれるため、月額試算では会話の長さを前提にした方がよい。
  - 月額試算は推論だけで、Lambda などの利用量課金は含めていない。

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

- 片付けの状況：後で行う（予定の時期：12/14　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
