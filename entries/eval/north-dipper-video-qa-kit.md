---
name: "Video QA Kit"
genre: "eval"
url: "https://github.com/north-dipper/video-qa-kit"
repo: "north-dipper/video-qa-kit"
stars: 1
forks: 0
open_issues: 0
size_kb: 1097
language: "Python"
created: "2026-12-24"
updated: "2026-12-27"
archived: false
license: "MIT"
commits_30d: 27
commits_90d: 27
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/CY160909/status/2137314078095724626"]
fetched_at: "2026-12-28T00:26:05.058532+00:00"
---

# Video QA Kit

## 出来ること

- ローカルの動画・音声を走査して、フレーム番号と証拠をまとめたオフラインレポートを作成する。フラッシュ、黒フレーム、フレーム欠落・重複、フリーズ、クリッピング、無音、音声オフセットなどを確認できる。選択したフレームをアシスタントに渡して映像の連続性をレビューしたり、初回レビューの問題一覧と編集後の版を比較したりする手順もREADMEに掲載されている。

## 目的・背景

- 映像編集の技術的な異常やレビュー漏れを見つけ、修正後に同じ箇所を再確認するためのツール。レビューでは、実際に見た画像・聞いた音声を記録し、未確認の範囲やサンプリング上の制限を明示する設計がREADMEに説明されている。README記載の評価では、技術的異常の制御テストと、映像連続性レビューの小規模な比較結果が示されているが、後者は一般的な精度を確立するものではなく、改訂手法の新しいブラインドテストも未実施とされている。

## 依存関係

- READMEの初回手順ではPython 3.10以降と、libx264付きFFmpeg 6以降を案内。`uvx --from "video-qa-kit[ffmpeg]" vqa demo --lang en`では対応環境向けにFFmpegを含む依存関係を初回取得すると説明されている。任意の音声認識は利用者が指定するディレクトリ内のモデルを使う。

## 実行条件

- 書き込み可能な作業フォルダで実行する。READMEにはuvを使うデモ手順と、仮想環境を作成してインストールする手順がある。CLIはモデルを自動起動せず、メディアはローカルで処理されると説明されている。アシスタントにレビューを依頼する場合、そのアシスタント側の利用料金が発生することがある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvを用意し、書き込み可能なフォルダで `uvx --from "video-qa-kit[ffmpeg]" vqa demo --lang en` を実行する。生成された `demo/report.html` と `demo/comparison/report.md` を開く。手元の動画は `vqa review cut.mp4 --out out --lang en` で走査し、`vqa queue out` で確認対象を出して、`out/brief.txt` または `out/report.html` を読む。

## 変更履歴

- 2026-12-28: 初回登録
