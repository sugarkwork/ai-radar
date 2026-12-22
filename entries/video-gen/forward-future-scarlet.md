---
name: "Scarlet"
genre: "video-gen"
url: "https://github.com/Forward-Future/scarlet"
flags: ["unverified"]
risk_notes: "編集結果の品質はREADMEの作例に基づく。モデルごとの料金・利用条件は提供範囲では確認できない。"
repo: "Forward-Future/scarlet"
stars: 2129
forks: 247
open_issues: 6
size_kb: 73218
language: "TypeScript"
created: "2026-11-13"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134849337616486604"]
fetched_at: "2026-12-21T13:07:54.990579+00:00"
---

# Scarlet

## 出来ること

- READMEによると、自然言語で編集を依頼し、カットの変更前後を比較して採用・修正・却下できる。文字起こし検索、字幕、画面内の指示、Bロールや画面内映像の配置、動画や他の編集ソフト向けタイムラインの書き出しを案内している。

## 目的・背景

- 元の素材を保持しながら、編集箇所を確認して対話的に修正する動画編集を目的とする。READMEでは約52分の収録素材から23分43秒の編集例を紹介している。作者が示した作例であり、独立した性能評価ではない。

## 依存関係

- READMEでは編集用モデルの接続を案内している。Google Driveからの読み込みには接続設定が必要で、ソースビルド時のGoogleサインイン設定は開発文書を参照する。具体的なモデル要件や依存パッケージの一覧は提供されたREADME範囲では不明。

## 実行条件

- READMEはmacOS、Windows、Linux向けと説明し、Ubuntuを配布対象として明記している。サンプルプロジェクトはサインインなしで試せるとされる。その他のシステム要件は提供範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式READMEからリリースを開く。2. Try a sample projectで44秒のNASA素材の4つのカットを比較する。3. 自分の素材を編集する場合はEdit my own footageを選び、素材を追加してモデルを接続する。4. /dialogue-passで撮り直し部分のカットを依頼する。5. Before/Afterを確認し、Keep、Revise、Rejectから選択して書き出す。

## 変更履歴

- 2026-12-22: 初回登録
