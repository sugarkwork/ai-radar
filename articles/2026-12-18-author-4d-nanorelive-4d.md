---
name: "4D再構成ツール NanoRelive、撮影済みの動画を4Dガウシアンにして、カメラの動きと再生時刻を後から別々に変えられる"
genre: "article"
url: "https://vfx-desk.com/articles/nanorelive"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "実用・再現性は未確認。仕上げモデルの基礎重みに適用される利用条件は確定できない。Hugging Face の LICENSE は今回取得できなかった。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/VFXDESK/status/2135254486692385028"]
fetched_at: "2026-12-23T22:48:47.867660+00:00"
---

# 4D再構成ツール NanoRelive、撮影済みの動画を4Dガウシアンにして、カメラの動きと再生時刻を後から別々に変えられる

## テーマ

- 撮影済み動画を4Dガウシアンの場面に変換し、視点と記録済みの再生時刻を独立に操作する手法を紹介する記事。配布元のREADMEに沿ってローカル実行とブラウザビューアの使い方を解説する。

## 著者の主張

- 記事は、猫の跳躍を止めて仮想カメラを回す作例や物体編集を紹介する。READMEでは、重みを配置して `python -m nanorelive.viewer --weights weights` を実行し、表示されたアドレスをWebGPU対応ブラウザで開く。ビューアガイドは録画とMP4書き出しを扱う。仕上げモデルは新たに見える領域を補うと説明されている。記事が紹介する速度は著者らのH100測定で、準備済み場面の描画43.29 FPS、場面準備込み15.43 FPS。モデル読み込みと動画入出力は計測外。

## 裏取り・注意点

- 公式READMEでは動画再生処理にBF16対応NVIDIA GPUが必要。記載の導入例はLinux、Python 3.11、CUDA 12.4で、Git、curl、C++コンパイラ、nvccも必要。場面構築だけならCPU実行例がある。短いSDR動画から始めることを推奨し、デモ出力は音声なし832×480。大きな視点移動では補完を誤る可能性がある。コードはApache-2.0で、重みや素材には別条件がある。非商用条件は記事が場面構築用重みについて報告している。実機動作と記事の性能値は独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事：https://vfx-desk.com/articles/nanorelive
公式README：https://github.com/fanegg/NanoRelive
操作ガイド：https://github.com/fanegg/NanoRelive/blob/main/docs/replay.md
第三者ライセンス：https://github.com/fanegg/NanoRelive/blob/main/THIRD_PARTY_LICENSES.md

## 変更履歴

- 2026-12-23: 初回登録
