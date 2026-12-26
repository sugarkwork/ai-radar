---
name: "Glassvoice"
genre: "tts-audio"
url: "https://github.com/nicholaslocascio/glassvoice"
repo: "nicholaslocascio/glassvoice"
license: "MIT"
stars: 40
language: "Rust"
created: "2026-12-24"
updated: "2026-12-25"
forks: 6
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 120337
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・ベンチマーク・性能値は作者の説明で、独立検証はしていない。音声入力・生成の対応言語はREADMEでは英語（American voices）と説明されており、その他の言語は不明。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/nagi_aiwatch/status/2136699767262790067"]
fetched_at: "2026-12-26T17:05:27.381097+00:00"
---

# Glassvoice

## 出来ること

- READMEによると、ブラウザー上で英語テキストを音声合成し、4種類のAmerican speakersまたは物理モデルによるwhisperを選択できる。声道・声帯のパラメーター調整、リアルタイムの声道物理演奏、録音または音声ファイルからの声の変換機能も記載されている。これらは作者の説明で、独立検証はしていない。

## 目的・背景

- 声道の空気流、声帯振動、共鳴などを物理シミュレーションで扱い、ニューラルネットワークが音声波形ではなく筋肉軌道を予測する構成。READMEは、小規模なモデルと56分の音声データで学習できる理由として、この物理モデルによる事前構造を挙げている。説明と数値は作者の主張。

## 依存関係

- README記載の構成はRust、WebAssembly、静的なweb/配下のファイル。ソースからニューラルWASMエンジンを再ビルドする手順ではRust toolchainとwasm32-unknown-unknownターゲットを使う。

## 実行条件

- README記載では、ローカル実行にGit、Python 3のHTTPサーバー、Chrome・Safari・Firefoxのいずれかを使用する。ブラウザーで動作し、サーバーやGPUは不要と作者は説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語対応はREADMEに記載がなく不明。（出典: https://github.com/nicholaslocascio/glassvoice）

## 最短手順

- ```bash
git clone https://github.com/nicholaslocascio/glassvoice.git
cd glassvoice/web
python3 -m http.server 8000
```
その後、READMEの案内に従ってブラウザーからローカルサーバーを開く。

## 変更履歴

- 2026-12-26: 初回登録
