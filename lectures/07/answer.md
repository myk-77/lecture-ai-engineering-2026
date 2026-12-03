# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のLambdaブロック：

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
- STEP 4 の `cloudfront_distribution_id`：`E17N1IU9NYN9CT`
- STEP 5 のログイン前のAPI結果：HTTP `401`。
- STEP 5 のLambdaログ：

```text
2026-12-03T11:27:02 Using model: us.amazon.nova-lite-v1:0
2026-12-03T11:27:03 Bedrock response: {"output": {"message": {"content": [{"text": "Terraformのstateは、インフラストラクチャの状態とメタデータを記録します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 17, "outputTokens": 21, "totalTokens": 38, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T11:27:03 REPORT RequestId: <REQUEST_ID> Duration: 2437.66 ms Billed Duration: 2715 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 277.26 ms
```

## 宿題

到達したレベルは発展1。AWSのチャットアプリからGoogleのGemini APIとMac上のOllamaにそれぞれ接続し、同じ質問への回答を確認した。

### 基礎の記録

- 動作は2026年12月3日20:27 JSTに確認した。Nova Liteが単発の質問に回答し、入力17・出力21トークン、Lambda全体で2,437.66 msだった。
- 画面はCloudFront経由でHTTP 200。APIにはCognitoの認証が必要で、未認証のPOSTは401だった。ユーザー自身によるアカウント作成は無効で、管理者が指定した1アカウントでログインできる構成だった。
- CloudFrontがS3の画面を配信し、API GatewayがCognitoで認証を確認する。LambdaがBedrockを呼び出し、CloudWatch Logsが応答と時間を記録する。Terraformのstateは暗号化とバージョン管理を有効にした別のS3バケットに置いた。
- 月2万件を仮定した推論の月額はUSD 0.1212。入力17と出力21を使い、米国東部のNova Liteの単価を入力USD 0.06／100万、出力USD 0.24／100万として計算した。`20,000 × (17 × 0.06 + 21 × 0.24) ÷ 1,000,000`。会話履歴の増加やAPI Gateway、Lambda、CloudFront、S3、CloudWatch Logsなどの料金はこの試算の対象外。 [AWS公開価格表](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonBedrock/current/us-east-1/index.json)
- AWSポータルの認証とチャットアプリの初回ログインは本人が行った。Codexが、計画の確認、Terraformの適用、検証質問、ログ照合、比較の取りまとめを支援した。

### 実装の記録

- 出力の上限による違いを見るため、`index.py` の `maxTokens` だけを512から16へ変えた。変更計画は `0 to add, 1 to change, 0 to destroy` で、変更対象は `aws_lambda_function.chat` のコードハッシュだった。
- 「Terraformのstateは何を記録しますか？ 1文で答えてください。」を会話履歴なしで各条件に1回ずつ送った。基礎版は21トークンで文を完結し、実装版は16トークンで「Terraformのstateは、インフラストラクチャの構成と状態を記録」まで出力した。実装版の停止理由は `max_tokens`。Lambda実行時間は2,437.66 msから2,490.06 msで、1回ずつの比較なので速度への効果は判断できない。
- `maxTokens` を512へ戻し、再度Lambdaだけを更新した。復帰時の適用結果は `0 added, 1 changed, 0 destroyed` だった。

### 発展1の記録

#### Gemini API

- `gemini-3.5-flash-lite` の `generateContent` を使用。`x-goog-api-key` ヘッダーで認証し、`contents[].parts[].text` に質問を渡す。回答は候補内のテキスト、トークン数は `usageMetadata` から取得する。既存キーの一時コピーをAWS Secrets Managerへ置き、実行ロールは該当シークレットの取得だけを許可した。教材用の固定質問のみを送れるようにした。
- 直接のAPI試行はHTTP 200で、入力19・出力32トークン、4,386 msだった。一時シークレットの作成処理は一度中断した。再開時に作成状況を確認し、専用の1件を使った。LambdaとIAMポリシーの更新は `0 added, 2 changed, 0 destroyed` だった。
- AWSアプリ経由では「Terraformのstateは、構成したインフラストラクチャの実際の状態とコードの対応関係（メタデータ）を記録します。」と返答。20:41 JST、入力19・出力29トークン、停止理由は `STOP`、外部API往復5,012 ms、Lambda全体7,287.04 msだった。検証後にBedrockへ戻した計画・適用は、変更2、追加0、削除0。Gemini用のAWSシークレットは回復期間付きで削除を予約した。

#### 手元のローカルLLM

- MacのOllamaで `gemma4:e2b-it-qat` を使用。`POST /api/chat` に `messages` と `stream: false` を渡し、`message.content`、`prompt_eval_count`、`eval_count`、`total_duration` を記録した。同じ質問に「Terraformのstateは、インフラストラクチャの現在の設定と、Terraformが管理しているリソースの情報を記録します。」と回答した。入力27・出力29トークン、Ollamaの処理3,524.80 msのうち読み込みは2,832.83 msだった。
- Mac内の中継は未認証のPOSTを401で拒否し、認証した同じ質問にはHTTP 200で実際のGemma 4の回答を返した。Cloudflareの外部経路は、既定リージョンでDNS解決に失敗した。DNSが解決した米国リージョンでもTCP 7844がタイムアウトし、QUICの再試行はトンネル作成時に429だった。代替として、認証付きのngrok一時HTTPSトンネルを使った。AWSの演習端末から同じパスへの未認証POSTが401で拒否された。
- LambdaはAWS Secrets Managerの専用シークレット1件から中継トークンを取り出し、`Authorization: Bearer` ヘッダーで認証した。Mac側の中継は会話履歴のない固定質問のみOllamaへ渡す。変更したのはLambdaとシークレット取得を許可するIAMポリシーの2件で、追加と削除は0件だった。
- 21:42 JSTにAWSのチャットで「Terraformのstateは、インフラストラクチャのリソースの状態と、Terraformコードと実際のインフラストラクチャとのマッピングを記録します。」と返った。Macの中継はHTTP 200、CloudWatchの停止理由は `stop`。入力27・出力34トークン、Ollama内3,629.34 ms（モデルの読み込み3,073.36 ms）、Lambdaから中継までの往復4,296 ms、Lambda全体6,552.35 ms。各条件を1回ずつ試した。

### 比較で確認したこと

- Ollamaの処理3,629.34 msのうち、モデルの読み込みに3,073.36 msかかった。読み込み済みの状態でも同じ質問を試すと、モデル読み込みと通信が待ち時間にどれだけ影響するかを確認できる。

### 片付け

動作確認後はLambdaとIAMポリシーの2件を更新してBedrockに復帰し、Nova Liteの回答を確認した。ngrokとMac側の中継を停止し、Ollama接続用のシークレットは7日間の回復期間を付けて削除を予約した。演習用AWSリソースは提出後に片付ける。
