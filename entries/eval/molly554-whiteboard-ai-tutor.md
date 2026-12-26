---
name: "whiteboard-ai-tutor"
genre: "eval"
url: "https://github.com/molly554/whiteboard-ai-tutor"
repo: "molly554/whiteboard-ai-tutor"
license: "MIT"
stars: 663
language: "HTML"
created: "2026-11-11"
updated: "2026-12-18"
forks: 38
open_issues: 7
commits_30d: 21
commit_cadence: "daily"
commits_90d: 39
size_kb: 9896
archived: false
flags: ["unverified"]
risk_notes: "READMEの取得本文は途中で途切れており、依存関係・実行条件・最短手順の該当箇所を確認できない。README記載のベンチマーク結果は著者側の報告で、独立実測ではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/TheArthiAI/status/2124047568976191790"]
fetched_at: "2026-12-26T10:07:47.119777+00:00"
---

# whiteboard-ai-tutor

## 出来ること

- LLMがJSON形式で描画指示を出し、ブラウザー上のプレイヤーが手書き風にホワイトボードへ再生する参照実装と、Claude・Gemini・DeepSeekのモデル比較ベンチマークを含む。READMEによると、記録済みレッスンを再生でき、モデル比較画面で同じ質問のボードや記録された指標を見比べられる。新しいレッスンの生成にはベンチマークランナーと利用者自身のAPIキーが必要と説明されている。

## 目的・背景

- 描画しながら説明し、学習者の割り込みを受け付ける対話を、小さなJSONプロトコル、ブラウザー再生、割り込み時に現在のボードをモデルへ送る処理で実装する試み。READMEは参照実装とモデル評価の二つを目的として挙げる。モデル別の成績・費用・速度はREADMEに記された著者側の評価結果であり、サンプル数などの限界もREADMEに記載されている。

## 依存関係

- 取得できたREADME本文では、依存関係の具体的な一覧を確認できない。

## 実行条件

- READMEでは、新しいレッスンの生成にベンチマークランナーと利用者自身のAPIキーが必要とされる。記録済みレッスンの再生は説明されている。PDF保存の説明ではデスクトップ版ChromeまたはEdgeを使い、印刷画面でSave as PDFを選ぶ手順が示されている。その他の実行環境条件は取得できた本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のPDF保存手順: 記録済みレッスンを開き、プレイヤーで「PDF preview」を選択し、プレビューで「Print / Save as PDF」を選ぶ。デスクトップChromeまたはEdgeで「Save as PDF」を選び、A4横向き、既定倍率、ブラウザーのヘッダーとフッターをオフにする。プレビューには各ステップ終了時のボードと説明文が含まれるとREADMEは説明している。

## 変更履歴

- 2026-12-26: 初回登録
