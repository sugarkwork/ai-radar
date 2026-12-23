---
name: "Nuke 用ノード Generation Fill：Mac 上の FLUX.2 [klein] 4B によるインペインティング"
genre: "article"
url: "https://vfx-desk.com/articles/yt-och67qi2cue"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。README はマスク外の画素が完全に一致すると説明する一方、記事では作者が作例でわずかな変化を報告したと記載している。完全一致の適用条件は未確定。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/VFXDESK/status/2135416483081834732"]
fetched_at: "2026-12-23T22:24:03.380764+00:00"
---

# Nuke 用ノード Generation Fill：Mac 上の FLUX.2 [klein] 4B によるインペインティング

## テーマ

- VFX DESK の Deep Dive。Jibreel the VFX Guy が公開した Nuke 用ノード Generation Fill の導入と利用方法を紹介する記事。Apple Silicon Mac の MLX 上で FLUX.2 [klein] 4B を利用する構成。

## 著者の主張

- 記事は作者のREADMEと動画の自動字幕に基づき、人物消去や雪の追加の作例を紹介する。公式READMEの手順では、リリースのZIPを展開してホームフォルダへ移し、setup.sh を実行後、Nukeを再起動する。画像とマットをノードの各入力につなぎ、完成時に見せたい場面を入力して Generate を押す。色空間、ステップ数、シード、出力先を設定できる。ACES選択時はACES2065-1で出力するとREADMEは説明する。

## 裏取り・注意点

- 公式READMEを確認。Apple Silicon、macOS、Python 3.10以上が条件で、32GB以上のメモリと約50GBの空きを推奨。開発環境はNuke 17.0v1。初回セットアップ時に依存関係とモデルを取得する。コードはGPL-3.0。READMEの2048×1080・5ステップ・約90秒はM4 Max 64GBでの作者参考値で、2560×1440の時間は見積もり。記事によれば動画ではマスク外の微小な変化も報告されている。処理は再生ヘッドの1フレーム単位で、連番の時間的一貫性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事 https://vfx-desk.com/articles/yt-och67qi2cue （2026-12-18）。作者の公式README https://github.com/jibreeltheVFXguy/Generation_Fill_Nuke 。記事が参照する作者の動画 https://youtu.be/OcH67qi2cuE 。

## 変更履歴

- 2026-12-23: 初回登録
