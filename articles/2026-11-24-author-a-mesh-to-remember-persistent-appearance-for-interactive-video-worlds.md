---
name: "A Mesh to Remember: Persistent Appearance for Interactive Video Worlds"
genre: "article"
url: "https://research.nvidia.com/labs/sil/projects/m2r/"
published: "2026-11-24"
flags: ["unverified"]
risk_notes: "40 FPS、長時間ロールアウトのGPUメモリ、再訪・複数エージェント間の一貫性に関する数値・効果は著者らの論文・プロジェクトページの報告で、独立実測ではない。一般環境での実用性・再現性は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131403637121253813"]
fetched_at: "2026-12-27T16:02:09.675341+00:00"
---

# A Mesh to Remember: Persistent Appearance for Interactive Video Worlds

## テーマ

- M2R（Mesh to Remember）は、初期フレームと粗い非テクスチャメッシュを条件に動画を生成し、生成した特徴を対応するメッシュ面のメモリに保存して、面が再び見えたときに読み出す因果型動画レンダラー。オブジェクト座標系で面セルを管理するため、移動物体や別エージェントの再訪にも同じ外観を引き継ぐ設計を扱う。

## 著者の主張

- 著者らは、合成データのみで学習し、実室内スキャンやコーディングエージェントが作成した世界へゼロショット転移すると報告。720pで40 FPS、8,001フレームのロールアウトでGPUメモリ45 GiB未満とし、再訪・移動物体・複数エージェントの評価で一貫性が向上したと述べている。これらは著者らの報告値・評価結果。

## 裏取り・注意点

- プロジェクトページのMethodには、各ピクセルをオブジェクト座標系の面セルへ割り当て、各チャンク後に可視セルを最もよく覆うトークンを記録し、セルごとに最初と最新のトークンを保持する手順が記載されている。学習では再訪を含むロールアウトを使い、過去全体を参照する凍結教師で、1チャンク窓と面メモリを使う学生を監督する。ページは研究紹介と動画例であり、一般利用向けの実装・セットアップ手順や独立した再現確認は示していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- NVIDIA Researchのプロジェクトページ（方式・手順・著者らの評価報告）: https://research.nvidia.com/labs/sil/projects/m2r/。arXiv記録では2026-11-24提出と確認できる: https://arxiv.org/abs/2611.32445。

## 変更履歴

- 2026-12-27: 初回登録
