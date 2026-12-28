---
name: "Magenta RealTime 3: A Full-Duplex Live Accompaniment Model"
genre: "article"
url: "https://magenta.withgoogle.com/magenta-realtime-3"
published: "2026-12-08"
flags: []
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/Machinedelusion/status/2131073205292966366"]
fetched_at: "2026-12-28T00:10:38.341324+00:00"
---

# Magenta RealTime 3: A Full-Duplex Live Accompaniment Model

## テーマ

- Magenta RealTime 3（MRT3）の全二重 audio-to-audio ライブ伴奏モデルについて、連続音声入力への追従、スタイル・役割制御、同期のための先読み、学習方法、ローカル推論の設計を解説するGoogle Magenta Teamの記事。

## 著者の主張

- 記事によると、MRT3は入力音声を連続処理し、ハーモニーやリズムの変化に合わせて演奏しながら、テキストまたは音声によるスタイル指定と役割指定に従う。同期のため出力を320 ms先読みする因果オフセットを学習し、役割トークン、デコーダへのノイズ注入、Distance-Aware Dropoutを用いて、入力を聞きつつ補完的なパートを生成するよう訓練したという。著者はApple Silicon上のC++/MLXストリーミングエンジンで、40 msごとに1フレームを処理できると説明している。

## 裏取り・注意点

- 記事本文で確認できる技術説明と数値は著者による報告であり、ここでは独立した実機検証や再現性確認をしていない。役割トークン、320 msの因果オフセット、Distance-Aware Dropout、固定サイズのスライディングウィンドウKVキャッシュ、8-bit量子化など、記事に記載された設計情報を技術的な手がかりとして扱う。実用時の品質や環境ごとの性能は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Google Magenta Team「Magenta RealTime 3: A Full-Duplex Live Accompaniment Model」

## 変更履歴

- 2026-12-28: 初回登録
