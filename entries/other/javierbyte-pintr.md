---
name: "Pintr"
genre: "other"
url: "https://github.com/javierbyte/pintr"
repo: "javierbyte/pintr"
license: "BSD-3-Clause"
stars: 847
language: "TypeScript"
created: "2021-05-08"
updated: "2026-11-29"
forks: 61
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 4
size_kb: 13475
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2132178640951493102"]
fetched_at: "2026-12-27T02:29:48.391160+00:00"
---

# Pintr

## 出来ること

- 画像をプロッター風の線画に変換し、単線のSVGイラストとして出力できます。READMEにはPNG出力にも触れています。

## 目的・背景

- 画像の見た目をもとに線を選び、元画像に近づける線画を生成するツールです。READMEによると画像処理はローカルで行われ、画像は端末外へ送信されません。

## 依存関係

- 画像データの処理とリサイズに `canvas-image-utils` を使用するとREADMEに記載されています。

## 実行条件

- Web版の利用環境や必要なブラウザ条件はREADMEに記載されていません。iPhone・iPad向けアプリも案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 画像を入力し、definitionスライダーで候補となる線の探索数を調整して生成します。結果はSVGとして書き出せます。READMEでは、画像をグレースケール化して明暗を正規化し、ランダムな位置から次の線を探索する流れを説明しています。

## 変更履歴

- 2026-12-27: 初回登録
