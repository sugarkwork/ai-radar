---
name: "SmartImposter WebGPU"
genre: "3d-motion"
url: "https://github.com/SamG-Coder/SmartImposter-WebGPU"
flags: ["unverified"]
risk_notes: "性能値と画質比較はREADMEに記載された作者側の測定結果で、独立した再測定ではありません。記載の値はRTX 5080・Edge 158・1920×1080などの条件に依存します。"
repo: "SamG-Coder/SmartImposter-WebGPU"
stars: 146
forks: 21
open_issues: 0
size_kb: 1172402
language: "Rust"
created: "2026-12-03"
updated: "2026-12-03"
archived: false
license: "MIT"
commits_30d: 10
commits_90d: 46
commit_cadence: "weekly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2137805828711465009"]
fetched_at: "2027-01-01T08:32:49.140760+00:00"
---

# SmartImposter WebGPU

## 出来ること

- RustをWebAssemblyへコンパイルし、WebGPUでブラウザー上に大規模な森林を描画するレンダラー。READMEでは近距離の実メッシュ、中距離の深度付きインポスターのフラグメントシェーダー描画、遠距離のコンピュート点ラスタライザーを距離に応じて使い分け、共通のG-buffer・深度バッファとライティングパスを使う構成を説明しています。太陽光の樹木影や、描画対象から漏れる地面向けの林冠モデルも記載されています。

## 目的・背景

- デスクトップ版のレイトレーシング森林を、レイトレーシング機能のないWebGPU環境でブラウザー描画することが目的です。READMEによれば、複数の並行作業で約200件の測定実験を行い、採用した方式を統合しています。性能・画質比較はREADME記載の作者側測定として扱います。

## 依存関係

- READMEに記載の構成要素はRust、WebAssembly、WebGPUです。デモはWebGPUとBCテクスチャ圧縮に対応するデスクトップブラウザーを必要とし、配布サイトから420〜730 MBをダウンロードすると説明されています。

## 実行条件

- README記載のデモは https://sam-g-coder.github.io/SmartImposter-WebGPU/ 。ローカルではgh-pagesブランチを取得し、静的Webサーバーで配信します。READMEの例は `git clone --branch gh-pages --depth 1 https://github.com/SamG-Coder/SmartImposter-WebGPU site` と `python -m http.server --directory site 8000` です。16百万本の描画には386 MBのバッファーが必要とされ、WebGPUの既定上限128 MiBを超えるため、デモはデバイスのバッファー上限に応じた森林を提示すると記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- デスクトップブラウザーでデモURLを開きます。ローカル実行ではgh-pagesブランチを取得して静的Webサーバーで配信し、ページを開きます。操作はドラッグで視点変更、W/A/S/Dで移動、Q/Eで下降・上昇、Shiftで高速移動、1〜6でベンチマーク視点、Pでカメラパス、HでヘルプとREADMEに記載されています。

## 変更履歴

- 2027-01-01: 初回登録
