---
name: "How to make your first AI team (builder's guide)"
genre: "article"
url: "https://x.com/i/article/2130984566751920128"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "記事の手順・体験談は著者の記述であり、独立した動作検証ではない。記事はローカル利用に必要な条件や制約も記載している。GitHub READMEではSwitch Cloudも案内し、「agents run 24/7」としているが、これは著者のローカル実行手順とは別の利用形態。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Av1dlive/status/2131065200841523208"]
fetched_at: "2026-12-27T23:59:16.631162+00:00"
---

# How to make your first AI team (builder's guide)

## テーマ

- Switch Roomsを使い、1つの共有ルームで人と複数のコーディングエージェントが共通の指示・会話・ファイル文脈を参照しながら作業する構成。

## 著者の主張

- 著者は、spec・builder・reviewerに役割を分け、人が仕様承認、作業の引き継ぎ、レビュー、マージ判断を行う構成を紹介。Switch Consoleをインストールし、既に利用しているエージェントを選び、ルーム指示とdefinition of done文書を設定する手順、各役割に送るプロンプト、テンプレート保存まで掲載している。著者は自身の例で作業したと報告し、テスト実行結果や制約も説明している。

## 裏取り・注意点

- 記事本文を手順の一次資料として確認。GitHubの対象リポジトリREADMEは、Switchが人とエージェントの共有ルームを提供し、Claude Code、Codex、Antigravity等を接続すること、ローカル実行とSwitch Cloudの選択肢を案内している。記事の手順は著者による具体例であり、独立した再現確認はしていない。著者自身も、ローカルのエージェントはConsoleが開いており各プロバイダーにサインイン中の場合に応答すること、互換性はエージェントと設定に依存するため小さなタスクで確認すること、指示文上の制約は強制ロックではない場合があることを記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://x.com/i/article/2130984566751920128
公式リポジトリREADME: https://github.com/sandbox-quantum/switch

## 変更履歴

- 2026-12-28: 初回登録
