# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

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

  # aws_lambda_permission.api_gateway will be created
  + resource "aws_lambda_permission" "api_gateway" {
      + action              = "lambda:InvokeFunction"
      + function_name       = "simplechat-chat"
      + id                  = (known after apply)
      + principal           = "apigateway.amazonaws.com"
      + region              = "us-east-1"
      + source_arn          = (known after apply)
      + statement_id        = "AllowAPIGatewayInvoke"
      + statement_id_prefix = (known after apply)
    }

  # aws_s3_bucket.website will be created
  + resource "aws_s3_bucket" "website" {
      + acceleration_status         = (known after apply)
      + acl                         = (known after apply)
      + arn                         = (known after apply)
      + bucket                      = (known after apply)
      + bucket_domain_name          = (known after apply)
      + bucket_namespace            = (known after apply)
      + bucket_prefix               = "simplechat-web-"
      + bucket_region               = (known after apply)
      + bucket_regional_domain_name = (known after apply)
      + force_destroy               = true
      + hosted_zone_id              = (known after apply)
      + id                          = (known after apply)
      + object_lock_enabled         = (known after apply)
      + policy                      = (known after apply)
      + region                      = "us-east-1"
      + request_payer               = (known after apply)
      + tags_all                    = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + website_domain              = (known after apply)
      + website_endpoint            = (known after apply)

      + cors_rule (known after apply)

      + grant (known after apply)

      + lifecycle_rule (known after apply)

      + logging (known after apply)

      + object_lock_configuration (known after apply)

      + replication_configuration (known after apply)

      + server_side_encryption_configuration (known after apply)

      + versioning (known after apply)

      + website (known after apply)
    }

  # aws_s3_bucket_cors_configuration.website will be created
  + resource "aws_s3_bucket_cors_configuration" "website" {
      + bucket = (known after apply)
      + id     = (known after apply)
      + region = "us-east-1"

      + cors_rule {
          + allowed_headers = [
              + "*",
            ]
          + allowed_methods = [
              + "GET",
              + "HEAD",
            ]
          + allowed_origins = [
              + "*",
            ]
          + expose_headers  = []
            id              = null
          + max_age_seconds = 3000
        }
    }

  # aws_s3_bucket_policy.website will be created
  + resource "aws_s3_bucket_policy" "website" {
      + bucket = (known after apply)
      + id     = (known after apply)
      + policy = (known after apply)
      + region = "us-east-1"
    }

  # aws_s3_bucket_public_access_block.website will be created
  + resource "aws_s3_bucket_public_access_block" "website" {
      + block_public_acls       = true
      + block_public_policy     = true
      + bucket                  = (known after apply)
      + id                      = (known after apply)
      + ignore_public_acls      = true
      + region                  = "us-east-1"
      + restrict_public_buckets = true
    }

  # aws_s3_object.config_js will be created
  + resource "aws_s3_object" "config_js" {
      + acl                    = (known after apply)
      + arn                    = (known after apply)
      + bucket                 = (known after apply)
      + bucket_key_enabled     = (known after apply)
      + cache_control          = "no-cache"
      + checksum_crc32         = (known after apply)
      + checksum_crc32c        = (known after apply)
      + checksum_crc64nvme     = (known after apply)
      + checksum_sha1          = (known after apply)
      + checksum_sha256        = (known after apply)
      + content                = (known after apply)
      + content_type           = "application/javascript"
      + etag                   = (known after apply)
      + force_destroy          = false
      + id                     = (known after apply)
      + key                    = "config.js"
      + kms_key_id             = (known after apply)
      + region                 = "us-east-1"
      + server_side_encryption = (known after apply)
      + storage_class          = (known after apply)
      + tags_all               = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + version_id             = (known after apply)
    }

  # aws_s3_object.frontend["assets/index-CcxwEGk7.css"] will be created
  + resource "aws_s3_object" "frontend" {
      + acl                    = (known after apply)
      + arn                    = (known after apply)
      + bucket                 = (known after apply)
      + bucket_key_enabled     = (known after apply)
      + checksum_crc32         = (known after apply)
      + checksum_crc32c        = (known after apply)
      + checksum_crc64nvme     = (known after apply)
      + checksum_sha1          = (known after apply)
      + checksum_sha256        = (known after apply)
      + content_type           = "text/css"
      + etag                   = "af67ed714e0704e97e2ef2475b40ab1b"
      + force_destroy          = false
      + id                     = (known after apply)
      + key                    = "assets/index-CcxwEGk7.css"
      + kms_key_id             = (known after apply)
      + region                 = "us-east-1"
      + server_side_encryption = (known after apply)
      + source                 = "./../frontend/build/assets/index-CcxwEGk7.css"
      + storage_class          = (known after apply)
      + tags_all               = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + version_id             = (known after apply)
    }

  # aws_s3_object.frontend["assets/index-Y9S7VBKr.js"] will be created
  + resource "aws_s3_object" "frontend" {
      + acl                    = (known after apply)
      + arn                    = (known after apply)
      + bucket                 = (known after apply)
      + bucket_key_enabled     = (known after apply)
      + checksum_crc32         = (known after apply)
      + checksum_crc32c        = (known after apply)
      + checksum_crc64nvme     = (known after apply)
      + checksum_sha1          = (known after apply)
      + checksum_sha256        = (known after apply)
      + content_type           = "application/javascript"
      + etag                   = "799bd69ef2ea4fdfcf849ec9ffedbb96"
      + force_destroy          = false
      + id                     = (known after apply)
      + key                    = "assets/index-Y9S7VBKr.js"
      + kms_key_id             = (known after apply)
      + region                 = "us-east-1"
      + server_side_encryption = (known after apply)
      + source                 = "./../frontend/build/assets/index-Y9S7VBKr.js"
      + storage_class          = (known after apply)
      + tags_all               = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + version_id             = (known after apply)
    }

  # aws_s3_object.index_html will be created
  + resource "aws_s3_object" "index_html" {
      + acl                    = (known after apply)
      + arn                    = (known after apply)
      + bucket                 = (known after apply)
      + bucket_key_enabled     = (known after apply)
      + cache_control          = "no-cache"
      + checksum_crc32         = (known after apply)
      + checksum_crc32c        = (known after apply)
      + checksum_crc64nvme     = (known after apply)
      + checksum_sha1          = (known after apply)
      + checksum_sha256        = (known after apply)
      + content                = <<-EOT
            <!DOCTYPE html>
            <html lang="ja">
              <head>
                <meta charset="utf-8" />
                <meta name="viewport" content="width=device-width, initial-scale=1" />
                <meta name="theme-color" content="#000000" />
                <meta
                  name="description"
                  content="Amazon Bedrock を使用したチャットボットアプリケーション"
                />
                <title>Bedrock チャットボット</title>
                <!-- デプロイ時に、Terraform がここに config.js（API の URL など）を読み込むタグを差し込む -->
                <script type="module" crossorigin src="/assets/index-Y9S7VBKr.js"></script>
                <link rel="stylesheet" crossorigin href="/assets/index-CcxwEGk7.css">
              <script src="/config.js"></script></head>
              <body>
                <noscript>このアプリを実行するには、JavaScriptを有効にする必要があります。</noscript>
                <div id="root"></div>
              </body>
            </html>
        EOT
      + content_type           = "text/html"
      + etag                   = (known after apply)
      + force_destroy          = false
      + id                     = (known after apply)
      + key                    = "index.html"
      + kms_key_id             = (known after apply)
      + region                 = "us-east-1"
      + server_side_encryption = (known after apply)
      + storage_class          = (known after apply)
      + tags_all               = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + version_id             = (known after apply)
    }

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-77fa1d1a8ca0a6e803dc97fe41"
- STEP 4 の `cloudfront_distribution_id`："E44SFKOYCFZYO"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```2026-12-05T14:47:44.018000+00:00 2026/12/05/[$LATEST]62dcee70eece42ed94e447a4454e2796 Using model: us.amazon.nova-lite-v1:0
2026-12-05T14:47:47.725000+00:00 2026/12/05/[$LATEST]62dcee70eece42ed94e447a4454e2796 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！テストは大丈夫ですか？何か質問や気になることがありますか？例えば、特定のトピックについて知りたいことや、困っていることがあれば、遠慮なく聞いてくださいね。どんな質問でもお手伝いします！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 55, "totalTokens": 57, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T14:47:47.727000+00:00 2026/12/05/[$LATEST]62dcee70eece42ed94e447a4454e2796 REPORT RequestId: d7a78421-57f9-4a7b-adbb-f765c55777df    Duration: 5548.74 ms Billed Duration: 5902 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 352.82 ms

```

- 気づき・疑問：マーケティングの仕事でGCPのBQを使ったことはあったがAWSは初めてでかなり戸惑った。AWSのコンソールのログインIDがわからなくなってしまったため、検索して通常のAWSから入ろうとしたところログインができなかった。再度、スライドのURLから入ったらログインができた。通常のAWSコンソールログインページからはログインできないのか？

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：演習の STEP 1〜5（state 用バケットの作成、plan の確認、apply、画面からのログインと質問、Lambda のログ確認）を行い、基礎の 4 項目を記録した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：    - 【時刻】に画面から質問を 1 回送り、Lambda のログで処理を確認した
    - 使ったモデル：【Using model: の値】
    - トークン数：入力 【inputTokens】／出力 【outputTokens】（Bedrock response の usage）
    - 実行時間：【REPORT の Duration】ms、メモリ使用量 【Max Memory Used】MB
  - 公開範囲：
    - 画面の URL（CloudFront）は、URL を知っていれば誰でも開ける
    - ログインできるのは `allowed_emails` に書いた自分のアドレスだけ。画面からのサインアップはできない
    - API は Cognito のトークンを確認するため、ログインしていないと 401 で拒否され、LLM は呼べない
  - 構成（`terraform state list` より）：
    - 画面の配信（CloudFront）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`（CloudFront だけが S3 を読めるようにする設定）
    - 画面ファイルの保存（S3）：`aws_s3_bucket.website` と、その設定（`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`）。画面ファイル本体は `aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend["assets/…"]`（CSS と JS）
    - 利用者の認証（Cognito）：`aws_cognito_user_pool.chatbot`（利用者の名簿）、`aws_cognito_user_pool_client.chatbot`（画面からログインするための設定）、`aws_cognito_user.allowed`（`allowed_emails` に書いた自分）
    - API の入口（API Gateway）：`aws_api_gateway_rest_api.chatbot` を中心に、`/chat` のパス（`aws_api_gateway_resource.chat`）、POST と OPTIONS のメソッド・連携、Cognito でトークンを確かめる `aws_api_gateway_authorizer.cognito`、公開する段階 `aws_api_gateway_stage.prod`
    - アプリの処理（Lambda）：`aws_lambda_function.chat`。API Gateway から呼び出す許可が `aws_lambda_permission.api_gateway`
    - 回答の生成（Bedrock）：Bedrock 自体は Terraform で作らない。Lambda に Bedrock を呼ぶ権限を与えるのが `aws_iam_role.chat_lambda` と `aws_iam_role_policy.chat_lambda_bedrock`
    - ログ（CloudWatch Logs）：`aws_cloudwatch_log_group.chat_lambda`。Lambda がログを書く権限が `aws_iam_role_policy_attachment.chat_lambda_basic`
  - 月額試算：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月、1 回あたり入力 168 トークン・出力 131 トークン（Nova Lite に戻したあとのログの実測値）
    - 単価（Amazon Nova Lite、地理的クロスリージョン推論・Standard Tier、Bedrock 料金ページ 2026-12-06 時点）：入力 0.06 ドル／100 万トークン、出力 0.24 ドル／100 万トークン
    - 推論の月額 = 20,000 ×（168 × 0.06 ＋ 131 × 0.24）÷ 1,000,000 = 20,000 × 0.00004152 ≒ 0.83 ドル
    - 168 トークンには、同じ会話の過去のやり取りも含まれる。会話が長くなるほど入力トークンは増えるので、実際の月額はこれより高くなりうる
    - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含めていない（無料利用枠の条件は別に確かめる必要がある）
        - 会話を続けると、それまでの会話も入力に含まれるため、実際の入力トークンはこれより増える
    - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含めていない（無料利用枠の条件は別途確認が必要）
- AI ツールを使った箇所と、自分で確かめた範囲：エラー（ThrottlingException、ブランチの不一致など）の意味と、手順の進め方を Claude に質問した。コマンドの実行、plan・ログの確認、数値の記入は自分で行い、画面とログで確かめた
- 気づき・疑問：自分の AWS アカウントでは Bedrock の 1 日のトークン枠が足りず ThrottlingException になったが、アプリは運営の共有ロールに切り替えて動く作りだったのでできた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えた。より小さく安いモデルに替えると、回答・速さ・トークン数がどう変わるかを確かめるため。コードは変えず、設定値 1 か所だけを変更した
- plan の差分（最後の行と、変わるリソース）：
  - 最後の行：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 変わるリソース：`aws_lambda_function.chat` だけが更新（update in-place）。環境変数 `MODEL_ID` が `"us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"` に変わる
- 変更の前後の結果（同じ質問「テスト」での違い）：

  | | Nova Micro（変更後） | Nova Lite（戻した後） |
  |---|---|---|
  | 時刻（UTC） | 2026-12-05 15:23 | 2026-12-05 15:29 |
  | 入力トークン | 63 | 168 |
  | 出力トークン | 99 | 131 |
  | 実行時間（Duration） | 4,976 ms | 7,262 ms |
  | Bedrock の呼び出しから応答まで（ログの時刻差） | 約 3.2 秒 | 約 5.3 秒 |
  | 回答の内容 | 何を手伝えるかを丁寧に聞き返す | 同様の聞き返しに、具体例を多めに挙げる |

  - どちらも、ログの `Using model:` で設定したモデルが使われたことを確かめた
  - どちらの 1 回目にも `Init Duration` が出ており、設定を変えるたびに Lambda が新しく起動し直していた
  - 入力トークンの差は、同じ会話を続けたため過去のやり取りが入力に積み上がったためと考える。正確に比べるには、新しい会話で同じ質問を送る必要がある
- 戻し方と、戻した結果：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に書き直し、`terraform plan -out=revert.tfplan` で `Plan: 0 to add, 1 to change, 0 to destroy.`（`MODEL_ID` が micro から lite に戻る）を確かめてから apply した。同じ質問を送り、ログの `Using model:` が `us.amazon.nova-lite-v1:0` に戻ったことを確かめた

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
