---
name: "AniCraft"
genre: "other"
url: "https://github.com/storytold/anicraft"
repo: "storytold/anicraft"
license: "Apache-2.0"
stars: 703
language: "Rust"
created: "2026-10-14"
updated: "2026-12-21"
forks: 302
open_issues: 321
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 18942
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: Xの投稿はライセンスを特定の一つとしていませんが、READMEのライセンスバッジはMIT OR Apache-2.0と記載しています。GitHub APIの測定値はApache-2.0を示しています。 READMEはearly alphaと説明し、本番のアニメーション制作にはまだ適さないとしています。投稿ではWindowsを検証済みとしていますが、READMEにはmacOS、Windows、Linux、FreeBSD、WebAssemblyで動作すると記載されており、各環境での独立した動作確認結果は確認していません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122313750879375454"]
fetched_at: "2026-12-21T23:35:59.075586+00:00"
---

# AniCraft

## 出来ること

- READMEは、ステージ、描画ツール、レイヤー、キーフレーム、クラシック／シェイプトゥイーン、オニオンスキンを備える2Dベクターアニメーション編集ソフトと説明しています。Adobe Animate形式（.fla、.xfl、XFLフォルダー）を開き、SVGを読み込めます。PNG、GIF、SVGフレーム、スプライトシート、Lottie、WebM/MP4への出力に対応するとしています。WebM/MP4出力には利用者自身のffmpegが必要です。UI、CLI、JSON-linesチャンネル、MCPサーバーから同じエンジンを操作できるとREADMEに記載されています。

## 目的・背景

- READMEは、Adobe Animateのオープンソースのクリーンルーム再実装として、Rustで作られた2Dベクターアニメーションスタジオと位置づけています。プロジェクトの状態はearly alphaと明記されています。

## 依存関係

- READMEが明示する依存関係は、WebM/MP4出力に使う利用者側のffmpegです。ほかのビルド依存関係は、提供されたREADME本文からは確認できません。

## 実行条件

- READMEはmacOS、Windows、Linux、FreeBSDでのネイティブ実行と、WebAssemblyによるブラウザー実行を記載しています。投稿者はWindowsを検証済みと述べていますが、これは投稿者の記述であり、独立した動作確認ではありません。READMEは本番のアニメーション制作にはまだ適さないとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEには、Rustのプロジェクトを起動する例として `cargo run` が示されています。また、サンプルアニメーションをGIFに書き出すCLI例は `anicraft-cli gif --sample --out sample.gif --scale 0.5` です。

## 変更履歴

- 2026-12-22: 初回登録
