---
name: "Shotluma"
genre: "image-gen"
url: "https://github.com/realZachi/shotluma"
repo: "realZachi/shotluma"
flags: ["unverified"]
risk_notes: "生成されたキャンバスのコピーと要約は英語とREADMEに記載されています。プロンプトは任意の言語で書けるとされていますが、日本語での生成品質は確認されていません。"
stars: 158
forks: 31
open_issues: 8
size_kb: 20890
language: "TypeScript"
created: "2026-07-23"
updated: "2026-10-19"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 10
commit_cadence: "monthly"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/awe0_io/status/2119599246647480419"]
fetched_at: "2026-11-22T16:05:18.582927+00:00"
---

# Shotluma

> 出典の確認日時: 2026-11-22 16:04 UTC ～ 2026-11-22 16:05 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、ブラウザーでiOS App Store用の複数画面のスクリーンショットをデザインし、PNG形式で一括ZIP出力できます。AIエージェントはエディター操作を通じて要素を配置するため、テキスト、図形、グラデーション、端末モックアップなどを個別に選択・編集できると説明されています。手動編集、単一画面のAI修正、遠近感のある端末モックアップにも対応するとされています。

## 目的・背景

- 完成画像を生成して終わるのではなく、後から編集できるデザイン要素でストア掲載用のスクリーンショット一式を作ることを目的としています。プロジェクトとアップロード画像はブラウザー内のIndexedDBに保存され、通常の編集・保存・書き出しではAIサービスを呼び出さないとREADMEに記載されています。

## 依存関係

- ローカル開発にはBun 1.3以上と最新のデスクトップブラウザーが必要です。AI生成はCodexアプリまたはCLIへの接続、もしくは対応プロバイダーのキーを利用します。READMEに記載されたプロバイダーはMoonshot、Google、Qwen、OpenAI、Anthropic、xAI、OpenRouter、OpenCode Zen/Goです。Codex連携には、対象PCにインストール済みでChatGPTにサインインしたCodexが必要です。

## 実行条件

- ローカルでは `bun install` の後に `bun run dev` を実行します。AIなしでもエディターを使用できます。ホスト版でCodex連携する場合は、ブラウザーからローカルのループバックコネクターを介してCodex App Serverに接続します。プロバイダーキーはブラウザーのlocalStorageに暗号化されず保存されるとREADMEに記載されています。生成時には説明文と選択したスクリーンショットが選択プロバイダーまたはCodexに送信され、プロバイダーの制限や料金が適用される場合があります。

対応言語: プロンプト入力は任意の言語に対応するとREADMEに記載。生成されるキャンバスのコピーと要約は英語。これはAIプロンプトの記述言語と生成テキストの言語についての記述であり、UIの対応言語は不明。（出典: https://github.com/realZachi/shotluma）
日本語対応: 日本語でプロンプトを記述できるとREADMEの「任意の言語」という説明から読み取れる。一方、生成されるキャンバスのコピーと要約は英語と明記されており、日本語出力の対応は確認できない。（出典: https://github.com/realZachi/shotluma）

## 最短手順

- ローカルで試す場合はBun 1.3以上とデスクトップブラウザーを用意し、リポジトリーで `bun install`、`bun run dev` の順に実行します。画面でテンプレートまたは空の画面を選び、要素を追加・編集して、必要に応じてAI生成を使い、最後に「Export all as ZIP」から形式を選びます。ホスト版でAIを使う場合はエディターで「Generate with AI」からCodexモデルを選択し、「Connect Codex」の案内に従います。

## 変更履歴

- 2026-12-05: 初回登録
