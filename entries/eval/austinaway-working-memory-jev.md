---
name: "Working Memory Jev · Passage"
genre: "eval"
url: "https://github.com/AustinAWay/Working-Memory-Jev"
repo: "AustinAWay/Working-Memory-Jev"
license: "unknown"
stars: 86
language: "Python"
created: "2026-09-18"
updated: "2026-12-04"
forks: 13
open_issues: 0
commits_30d: 47
commit_cadence: "daily"
commits_90d: 47
size_kb: 3432
archived: false
flags: ["unverified"]
risk_notes: "スロット推定値と信頼度は、学生の記憶を測定する検証済み指標でも、過負荷確率として校正された値でもないとREADMEに明記されています。対応範囲は英語の教材文で、数式・コード・曖昧な参照などでは結果が不正確になり得ます。API料金・割当量は別途適用されます。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131743515868610744"]
fetched_at: "2026-12-27T09:18:30.129148+00:00"
---

# Working Memory Jev · Passage

## 出来ること

- 英文教材文を全体・文単位・読解ステップ単位で分析し、選択した1〜5スロットの予算と推定需要を比較します。平均・ピーク推定、カテゴリ式の信頼度、原文箇所のハイライト、提案された概念グループと関係の確認、手動でのグループ修正・エクスポートに対応するとREADMEにあります。

## 目的・背景

- 教材文が学習者に一度に保持させる概念や関係の量を、教育者が点検するための実験的な補助ツールです。READMEは、研究が設計の動機になっている一方で、アプリの数値予測を検証するものではないと説明しています。

## 依存関係

- Python 3.12（テスト済み基準）、Node.js 22 と npm、利用者自身の TypeSafe/Jev API キーが必要です。分析時には passage と学習者のコンテキストが TypeSafe に送信され、ローカルホストで動かしてもオフライン推論ではありません。

## 実行条件

- README記載の基本手順は、リポジトリをcloneし、Python仮想環境を作成して requirements.lock を導入、webディレクトリで npm ci と npm run build を実行し、.env にAPIキーを設定して python run.py を起動する方法です。macOS向け Setup.command / Start.command と、Windows手順を掲載した setup guide も案内されています。

対応言語: 英文の教材文が対応範囲とREADMEに記載。入力言語として確認できるのは英語。（出典: https://github.com/AustinAWay/Working-Memory-Jev）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルサーバーを起動して画面を開き、最大6,000文字の英文を入力してスロット予算を選択します。Contextで学習目標と学習者が実際に示した既有知識を記入し、Checkを実行します。平均・ピーク・信頼度を確認した後、ハイライトされた文や読解ステップ、グループ分けを点検・修正します。

## 変更履歴

- 2026-12-27: 初回登録
