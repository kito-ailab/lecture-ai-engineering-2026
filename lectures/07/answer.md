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
- STEP 4 の `cloudfront_distribution_id`：`E33NLQDA6C66UW`
- STEP 5 のログイン前の API の結果（`curl` の1行目）：`HTTP/2 401`（共有されたステータスコード `401` を確認後、レスポンスの1行目を再取得）
- STEP 5 の Lambda のログ（同じログストリームと時刻の記録を取得。時刻はUTC）：

```text
2026-12-02T08:44:56.297Z Using model: us.amazon.nova-lite-v1:0
2026-12-02T08:44:58.447Z Bedrock response: {"output": {"message": {"content": [{"text": "LoRA（Low-Rank Adaptation）は、大規模な言語モデルを微調整するための効率的な方法です。この技術は、モデルの重みを変更するのではなく、小さな低ランクの行列を学習することで、モデルのパフォーマンスを特定のタスクやデータセットに適合させることを可能にします。\n\nLoRAの主な利点は以下の通りです：\n\n1. **効率性**: 大きなモデルの重みを変更するのではなく、小さな低ランクの行列を学習することで、メモリ使用量と計算コストを大幅に削減できます。\n\n2. **可逆性**: LoRAは可逆的であるため、適応したモデルから元のベースモデルに戻すことができ、柔軟性を提供します。\n\n3. **スケーラビリティ**: 大きな言語モデルに適しており、多様なタスクやデータセットに対して適応させることができます。\n\nLoRAは、特にデータが限られている状況や計算資源が制限されている場合に役立つため、研究や実用的なアプリケーションで広く採用されています。例えば、特定の業界用語や専門知識を含むデータセットにモデルを適応させる際に有用です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 262, "totalTokens": 268, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T08:44:58.458Z REPORT RequestId: 67318eaa-a78a-4a7b-babe-109aec0cc0d7	Duration: 3954.45 ms	Billed Duration: 4302 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 347.10 ms
```

- 気づき・疑問：AWS CLIの表示時にコンテナ内に `less` がなくエラーになったため、`AWS_PAGER=""` を設定して解消した。ログインなしのAPIアクセスを拒否できることと、推論結果をログで追えることを確認した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：ローカルのDockerコンテナにTerraformとAWS CLIの実行環境を用意し、AWS SSOでログインした。Terraformの変更計画を確認してチャットアプリを初回デプロイし、画面へのアクセス、未認証のAPI呼び出し、Lambdaのログを確認した。
- 基礎の記録：
  - 動作：2026年12月2日17:44頃（日本時間）のLambdaログで、`us.amazon.nova-lite-v1:0` がLoRAに関する回答を生成したことを確認した。入力6トークン、出力262トークン、合計268トークン。実行時間は3,954.45 ms、課金対象時間は4,302 msだった。
  - 公開範囲：画面はCloudFrontのURLを知っていれば取得できる。利用者は事前に指定したメールアドレスでCognitoにログインする。画面からのサインアップは無効で、ログインせずにAPIへPOSTすると401が返った。
  - 構成：CloudFrontで画面を配信し、S3に画面ファイルを保存する。Cognitoが利用者を認証し、API Gatewayがトークンを検証してLambdaに処理を渡す。LambdaはAmazon BedrockのNova Liteで回答を生成し、CloudWatch Logsに実行ログを残す。Terraformのstateは別のS3バケットで管理する。
  - 月額試算：利用者100人が1日10回、月20日質問すると仮定し、月20,000回とする。今回の1回分のログを全質問に当てはめ、入力6・出力262トークンと仮定する。講義資料と[AWSの解説記事](https://aws.amazon.com/blogs/machine-learning/prompting-for-the-best-price-performance/)に記載されたNova Liteの参考単価、100万トークンあたり入力0.06米ドル・出力0.24米ドルを使用すると、20,000 ×（6 ÷ 1,000,000 × 0.06 ＋ 262 ÷ 1,000,000 × 0.24）＝ **1.2648米ドル／月**。無料枠を引く前の推論料金であり、Lambda、API Gateway、CloudFront、S3、CloudWatch Logsなどは含まない。会話履歴や質問内容によってトークン数は変わるため、1回の実測に基づく参考値である。単価は[Amazon Bedrock料金ページ](https://aws.amazon.com/bedrock/pricing/)の実際のリージョン・料金条件でも確認する。
- AI ツールを使った箇所と、自分で確かめた範囲：AIにDocker環境の作成、手順の説明、エラーの対処、記録の整理を支援してもらった。自分でAWS SSOへのログイン、Bedrockの応答、plan・applyの結果、画面へのアクセス、未認証APIの401、Lambdaログを確認した。
- 気づき・疑問：モデル利用料は質問回数だけでなく入力・出力の長さにも左右される。会話履歴の増加による入力トークンの変化と、推論以外のインフラ費用も踏まえて見積もる必要がある。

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
