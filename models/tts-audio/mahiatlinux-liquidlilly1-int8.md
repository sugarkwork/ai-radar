---
name: "LiquidLilly1-INT8"
genre: "tts-audio"
url: "https://huggingface.co/mahiatlinux/LiquidLilly1-INT8"
model: "mahiatlinux/LiquidLilly1-INT8"
license: "other"
flags: ["unverified"]
risk_notes: "モデル個別の利用規約はHugging Faceから取得できず詳細不明。対応自然言語は一次資料で確認できず不明。"
downloads: 0
likes: 3
created: "2026-12-19"
updated: "2026-12-20"
type: "model"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/mapte_fireball/status/2134644742927622309"]
fetched_at: "2026-12-20T21:48:22Z"
---

# LiquidLilly1-INT8

## 出来ること

- 作者のREADMEによると、音声入力と再生済み音声を80msごとに処理し、発話中の割り込みに対応する。独立した文字起こしサービスは使用しない。短い挨拶の取りこぼし、質問の反復、語尾の欠落が起こり得る。

## 目的・背景

- LFM3-Audio-2BとCaramel-2を組み合わせた実験段階のローカル音声対話モデル。作者はRTX 5060 Tiでウォームアップ後のサーバーVRAMをINT8版5.2 GiB、通常版6.9 GiBと報告している。

## 収録ファイル

- READMEによるとINT8チェックポイントは統合済み対話アダプターと量子化済み重みを含む。聴覚エンコーダー、語彙出力、割り込み分類器、音声モデルは元の精度を保持する。個別ファイル一覧は取得できなかった。

## 実行条件

- Python 3.13、uv。Linux x86-64ではbfloat16対応NVIDIA GPUとCUDA 13対応ドライバー。MacではApple Silicon、macOS 15以降、native arm64 PythonとMLX。Intel MacとRosetta上のPythonは非対応。初期セットアップ後はオフライン実行可能と作者は説明している。コードはMIT、Caramel-2推論移植部分はApache 2.0。モデル規約は別途確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順は、リポジトリを取得して `uv sync --frozen --no-dev` を実行し、`.venv/bin/python -m liquidlilly.fetch --quantize int8` で取得、`.venv/bin/python -m liquidlilly --quantize int8` で起動する。同じ端末のブラウザーで `127.0.0.1:8765` を開き、Start callからマイクを許可する。

## 変更履歴

- 2026-12-20: 初回登録
