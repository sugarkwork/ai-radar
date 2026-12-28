---
name: "澜姿 (gen-ai-pose-image)"
genre: "image-gen"
url: "https://github.com/wzc520pyfm/gen-ai-pose-image"
repo: "wzc520pyfm/gen-ai-pose-image"
license: "unknown"
stars: 1131
language: "JavaScript"
created: "2026-10-29"
updated: "2026-12-16"
forks: 87
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 64
size_kb: 28046
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順・機能は独立した実機検証をしていない。姿勢線稿・衣装・顔画像の権利や条件は各配布元に依存し、このリポジトリのMITライセンスはプログラムのみとREADMEに記載。GitHub API上のライセンス値はunknown。 GitHub APIでライセンスを確認できていません。"
open_issues: 3
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130920455095599523"]
fetched_at: "2026-12-28T03:54:28.836679+00:00"
---

# 澜姿 (gen-ai-pose-image)

## 出来ること

- READMEによると、288組・1,439枚の姿勢線稿から姿勢を選び、同じモデル画像に姿勢・衣装・顔の参照を組み合わせて画像生成できる。Docker ComposeまたはNode.jsで起動する単独のWebスタジオで、DeepSeek Harnessプラグインとしても利用できる。生成先はGemini、OpenAI、Seedream、ComfyUIなどから設定し、利用可能なモデルや接続条件は選択したサービスと設定に依存する。

## 目的・背景

- READMEは、姿勢スタジオとDeepSeek Harnessプラグインを提供し、姿勢・衣装・顔の参照を独立して選べるものと説明している。姿勢線稿、衣装画像、顔画像は外部ギャラリーから必要に応じて読み込む。README記載の生成例や機能説明は作者の説明であり、独立した効果検証ではない。

## 依存関係

- Node.jsで起動する場合はNode.js 22.19以降が必要とREADMEに記載。Docker Composeでの起動方法も掲載されている。画像生成には設定した外部サービスの利用条件と、必要に応じてサービスのAPIキーが関係する。既存のComfyUIを使う場合は接続先を設定する。

## 実行条件

- Node.js版は `npm install`、`npm run dev` で起動する。Docker版は `docker compose up -d --build` で起動する。姿勢を選んで複数選択し、必要なら衣装・顔・モデルを設定して生成する。クラウド生成では設定画面にサービスとキーを指定する。キーがない場合は画像ごとのプロンプトを作成し、README記載の `dsh-image-gen` に渡せる。成人向け姿勢・衣装は明示的に有効化する設定になっている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.19以降を用意し、リポジトリで `npm install`、`npm run dev` を実行する。スタジオで姿勢を選び、必要に応じて衣装・顔・モデルを設定する。生図設定でサービスを選びキーを入力して生成する。DeepSeek Harnessに追加する場合は、README記載の `dsh plugin --profile web add gen-ai-pose-image` を実行し、対象profileを再起動する。

## 変更履歴

- 2026-12-28: 初回登録
