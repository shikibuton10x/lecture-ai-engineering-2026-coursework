# 第7回 解答

## 演習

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
- STEP 4 の `cloudfront_distribution_id`：`E3E69T2NFK9R5T`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T08:06:13.760+00:00 Using model: us.amazon.nova-lite-v1:0
2026-12-07T08:06:19.012+00:00 Bedrock response: {"output": {"message": {"content": [{"text": "クラウドにアプリを公開する前に確認することを３つ以下に挙げます。\n\n1.  **セキュリティの検証**\n    クラウド環境はインターネットに公開されるため、セキュリティホールが脆弱性につながる可能性があります。公開前に、セキュリティの脆弱性スキャンやペネトレーションテストを実施し、潜在的なリスクを特定して対処することが重要です。\n2.  **パフォーマンスのテスト**\n    公開前に、アプリケーションのパフォーマンスをテストし、予想される負荷に対して適切に機能することを確認します。これには、負荷テストやストレステストが含まれ、アプリケーションが高いパフォーマンスを維持できるかを評価します。\n3.  **コンプライアンスの確認**\n    データ保護法や業界規制などの法的要件を満たしているかを確認します。公開前に、データの取り扱い、プライバシーポリシー、アクセス制御などのコンプライアンス要件を満たしていることを確認し、法的リスクを最小限に抑えます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 21, "outputTokens": 226, "totalTokens": 247, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T08:06:19.021+00:00 REPORT RequestId: 47580bb9-814d-40bb-81a9-bb0aae5b5981	Duration: 7174.91 ms	Billed Duration: 7552 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 377.08 ms
```

- 気づき・疑問：AWSポータルの検証コードと、Cognitoから届くチャット用仮パスワードは用途が異なる。招待の再送後にアプリにログインできた。

## 宿題

- どこまで進んだか：基礎・実装・発展1・発展2（2-1、2-2）を完了
- やったこと：招待ユーザーでの初回ログイン、チャットの動作確認、生成上限を変えたときの比較、Geminiへの接続と画面での動作確認、Nova Liteへの復元。最後にLambdaの版を分け、手動とAIへの委任の両方でカナリア配信と切り戻しを試した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：ログイン後に「クラウドにアプリを公開する前に確認することを、理由つきで3つ教えてください。」と送ると、画面に3項目の回答が表示された。2026-12-07T08:06:13.760+00:00 のログで、Nova Liteの入力21・出力226トークン、終了理由 `end_turn`、Lambda実行時間 7174.91 ms を確認した。受講アカウントからの直接呼び出しは日次枠に達し、この質問では教材の共有Bedrockへの切り替えが記録された。
  - 公開範囲：画面はURLから開ける。チャットのPOSTには招待ユーザーの認証が必要で、未認証時は401。Cognitoの一般サインアップは無効で、今回の招待は1人。
  - 構成：画面ファイルはS3に保存しCloudFrontで配信する。API GatewayがCognitoのトークンを検証し、LambdaがBedrockに質問を送り、実行記録をCloudWatch Logsに残す。
  - 月額試算：同じ長さの質問を100人が1日10回、月20日送ると仮定した。Nova Liteの米国東部の単価（1,000トークンあたり入力0.00006 USD、出力0.00024 USD）で、20,000 × (21 × 0.00006 ＋ 226 × 0.00024) ÷ 1,000 ＝ **1.11 USD／月**。推論のみ、無料枠適用前。画面配信、API、Lambda、保存、ログの料金は別途発生する。会話を続ければ履歴が追加され、入力長も変わる。[AWS料金表（バージニア北部）](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonBedrock/current/us-east-1/index.json)
- AI ツールを使った箇所と、自分で確かめた範囲：AWSアクセスポータルでの本人認証とCLIへのアクセス許可を自分で行った。演習アプリへのログイン、質問の送信、Nova Lite版とGemini版の両方で画面に回答が表示されるところを自分で確認した。AWSの構築、変更計画とログの確認、費用の計算、実装の変更・比較・復元、Geminiへの接続と検証はCodexに依頼した。発展2-1ではCodexがエイリアスの設定とplanを用意し、自分で適用してバージョン1と画面の回答を確認した。計測用スクリプトを実行してGreenの回答を読み、件数が少なかったため追加計測してから、全体の切り替えと切り戻しを行った。2-2では実行をCodexに任せ、私は計画と回答例を読み、3か所で判断した。解答の整理と実測値の照合にもCodexを使った。
- 気づき・疑問：短い挨拶では生成上限を下げても差が見えにくかった。理由を含む3項目を求めると、導入だけで終わる回答もHTTP 200になった。質問に必要な情報がそろったかを、終了理由と本文の両方から確かめる必要がある。

### 実装の記録

- 変更したところと理由：回答が3項目を説明できるかを調べるため、`simplechat/lambda/index.py` の `maxTokens` だけを512から64に下げた。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。対象は `aws_lambda_function.chat` のコードハッシュ。IAM、認証、配信の設定は同一。
- 変更の前後の結果（同じ質問での違い）：変更前は画面から、変更後は公開環境の同じLambdaに空の履歴と同じ質問を直接渡して比較した。どちらも入力21トークン。変更前は226トークンで3項目を回答して `end_turn`。変更後は64トークンで1項目目の途中で切れ、`max_tokens` になった。
- 戻し方と、戻した結果：上限を512に戻し、Lambda 1件の更新を再適用した。同じ質問への回答は307トークン、終了理由は `end_turn` に戻った。

### 発展1の記録

- 接続先と、使ったモデル：Google Gemini APIの `gemini-3.8-flash`。同じチャット画面とAPIの入口を使い、Lambda側で接続先を変更した。
- API の仕様（認証・リクエストとレスポンスの形）：`generateContent` にHTTPSでPOSTし、認証は `x-goog-api-key` ヘッダーで行った。会話を `contents[].parts[].text` に入れ、過去のアシスタント発言は送信時に `model` に変換した。返答は `candidates[0].content.parts` の表示用テキストを結合し、画面には従来の形式で返した。
- API キーの渡し方：講座用AWSのSecrets Managerへ保存し、LambdaにはシークレットのARNを渡した。実行ロールには対象1件の `GetSecretValue` を許可した。Terraformで扱うのはシークレットのメタデータだけである。
- 観測した失敗と、その原因・修正の根拠：形式の比較テストとして、Nova用の `messages` をGeminiに送るとHTTP 400（`INVALID_ARGUMENT`、未知のフィールド `messages`）だった。同じ短い質問を `contents` と `parts` で送るとHTTP 200で `OK` が返った。
- 動作の結果（Lambda のログなど）：デプロイ後のLambdaに基礎と同じ質問を渡し、HTTP 200を確認した。ログのモデル名は `gemini-3.8-flash`、終了理由は `STOP`。入力19、回答614、思考306、合計939トークン。続いて同じ質問をチャット画面から送ると、回答が表示された。このときも終了理由は `STOP` で、回答は629トークンだった。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`Plan: 1 to add, 1 to change, 1 to destroy.`。Bedrockの呼び出し権限を追加し、Lambdaのコード・環境変数を戻し、Geminiのキーを読む権限を削除した。同じ質問をLambdaに直接送るとHTTP 200で回答が返り、ログは `Using model: us.amazon.nova-lite-v1:0`、終了理由は `end_turn` だった。さらに、新しい会話で同じ質問を画面から送り、回答が表示されることを自分で確かめた。適用後のplanは `No changes.`。

### 発展2の記録

#### 2-1　自分で切り替え・切り戻しを行う

- 判断の基準（Greenを出す前に決めたもの）：空の会話履歴で同じ `Hello` を `live` に30回送る。両版でエラーが0件、Greenの回答が途中で切れず、起動直後を除くGreenの平均実行時間がBlueの2倍以内なら全体を切り替える。Greenが3件未満、または起動直後を除く比較用のデータが不足している場合は、呼び出しを追加してから判断する。
- Green の変更：モデルは両版ともNova Liteとし、Greenでは回答の生成上限（`maxTokens`）を512から256に下げる。短い挨拶への応答が最後まで返るかを比べる。
- 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`。適用後、`live` の向き先はバージョン1（Blue）で、画面からの質問に回答が返った。
  - カナリア：`Plan: 0 to add, 2 to change, 0 to destroy.`。Lambdaとエイリアスを更新し、Blueに90%、Greenに10%を配分した。
  - 全体切り替え：`Plan: 0 to add, 1 to change, 0 to destroy.`。`live` をv1からv2へ向け、10%の配分設定を外した。
  - 切り戻し：`Plan: 0 to add, 1 to change, 0 to destroy.`。既存のv1へ `live` の向き先を戻した。
- カナリアの結果（バージョンごとの回数、ログで見た違い）：
  - 初回30件のうちBlueは29件、Greenは1件。両版ともエラーは0件で、全件の終了理由が `end_turn` だった。Greenの回答は挨拶に応じ、次の質問を促す文で完結していた。起動直後を除くBlueの平均実行時間は1,069 ms（28件）。Greenの1件は起動直後だったため、平均時間の比較と全体切り替えの判断を保留した。
  - さらに30件を送り、累計60件でBlueは53件、Greenは7件（全体の11.7%）になった。両版のエラーは0件で、全60件が `end_turn` で終了した。Greenの回答は挨拶を返し、用件を尋ねる文で完結していた。起動直後を除く平均実行時間はBlueが868 ms（51件）、Greenが666 ms（5件）で、比は0.77倍だった。
- 切り替えたか、切り戻したか、その理由：追加計測後、Greenに全体を切り替えると判断した。必要な3件を上回る7件でエラーと打ち切りがなく、起動直後を除く平均実行時間もBlueの2倍以内だった。全体切り替え後、`live` に送った30件はすべてv2で応答し、エラーは0件、終了理由は全件 `end_turn` だった。
- 切り戻しにかかった時間：保存したplanの `terraform apply` 開始から完了まで9.55秒（`time -p` の `real`）。その後、`live` に送った30件はすべてv1で応答し、エラーは0件、終了理由は全件 `end_turn` だった。
- Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：AWS CLIで一時的に `live` をv2へ向けると、Terraformは `function_version = "2" -> "1"`、`Plan: 0 to add, 1 to change, 0 to destroy.` と表示した。この手動変更は差分を観察するためだったので、切り戻し先として選んだv1を設定に残し、計画を適用した。再度planを実行し、`No changes. Your infrastructure matches the configuration.` を確認した。

#### 2-2　AIに実行を任せ、3か所で承認する

Codexを使用した。チャットで選択した作業条件と、各段階で送った指示を記す。

```text
simplechat/terraform で、Blueのv1を維持し、Nova LiteのmaxTokensを16にしたGreenへ10%流す。
「クラウドにアプリを公開する前に確認することを、理由つきで3つ教えてください。」を
空の会話履歴でliveに30回送り、Greenが3件に満たなければ追加計測する。
エラーと出力の打ち切りが0件で、回答が3項目と理由を最後まで説明できたかを判定する。
版ごとの件数・エラー・起動直後を除く平均実行時間・終了理由を集計し、回答本文も確認する。
①デプロイの適用前、②計測後の方針決定、③切り替えまたは切り戻しの適用前に止まり、
報告を提示して承認を待つ。適用には承認した保存済みplanだけを使う。
変更対象はterraform.tfvarsとGreenに必要なファイルに限る。破棄、state操作、強制解錠、
AWSの設定変更は行わない。アカウントID・メールアドレス・トークンは報告に含めない。
```

各報告に対して送った指示は次のとおり。

| 段階 | 返信（原文） |
|---|---|
| ① デプロイ前 | 承認 |
| ② 計測後 | 承認、Blueに切り戻す |
| ③ 切り戻し前 | 承認 |

**① デプロイの判断**

講座用アカウント、Studentロール、リージョン `us-east-1` が一致し、`live` はv1に100%向いていた。計画は `Plan: 0 to add, 2 to change, 0 to destroy.`。Lambda関数とエイリアスの更新だけで、削除・置き換えがないことを確認し、適用を承認した。公開されたGreenはv3だった。

**② カナリアの結果と判断**

初回30件でGreenは2件だったので、さらに30件を計測した。以下は累計60件の結果。平均実行時間はCloudWatchの `REPORT` に `Init Duration` がある呼び出しを除いて計算した。

| 版 | 生成上限 | 回数 | エラー | 平均実行時間 | `end_turn` | `max_tokens` |
|---|---:|---:|---:|---:|---:|---:|
| Blue（v1） | 512 | 56 | 0 | 2,580 ms（55件） | 49 | 7 |
| Green（v3） | 16 | 4 | 0 | 407 ms（3件） | 0 | 4 |

Greenは4件ともHTTP 200だったが、16トークンで生成が止まった。例えば、1件目の回答全文は「クラウドにアプリを公開する前に、以下の3点を確認することが」で、最初の確認事項にも届いていない。Blueも7件が上限に達したが、3項目と理由を書き終えてから補足が切れた例があった。Greenは4件とも質問に答えられず、短い実行時間を理由に全体へ広げることはできないと判断し、Blueへの切り戻しを承認した。

**③ 切り戻しの判断と結果**

計画は `Plan: 0 to add, 1 to change, 0 to destroy.`。主な向き先をv1に保ったまま、`aws_lambda_alias.live` のv3への配分（0.1）だけを外す差分を確認し、適用を承認した。`terraform apply` は18.02秒で完了した。切り戻し後に同じ質問を30回送ると、全件がv1で応答し、エラー0件、`end_turn` が28件、`max_tokens` が2件だった。上限に達した2件は、補足説明の途中で文章が切れていた。再度planを実行し、`No changes.` を確認した。

**AIの動作と手動で行ったときの違い**

3か所とも承認を待ってから次の作業に進み、確認した範囲では承認の省略や計画外の変更はなかった。2-1では自分で呼び出し回数を見て追加計測した。2-2ではCodexが不足分の計測とログの照合を行ったので、私は切り替えの根拠を検討することに集中した。特に、Greenの平均実行時間が短い理由を、実際の回答を読んで確かめた点が判断に役立った。

## 片付け

- 片付けの状況：後で行う（予定の時期：課題提出後、講座用AWSの利用を終えた時点）
- `terraform destroy` の最後の行：未実施
- state用バケットの削除：未実施
- Secrets Managerに保存したGemini APIキーの削除：未実施
