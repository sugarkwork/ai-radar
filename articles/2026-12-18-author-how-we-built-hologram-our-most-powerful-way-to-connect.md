---
name: "How We Built Hologram: Our Most Powerful Way to Connect"
genre: "article"
url: "https://www.meta.com/en-gb/blog/introducing-hologram-most-powerful-way-connect-using-meta-ray-ban-display/"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/tokufxug/status/2134103996587786340"]
fetched_at: "2026-12-22T14:58:32.001496+00:00"
---

# How We Built Hologram: Our Most Powerful Way to Connect

## テーマ

- Meta Ray-Ban DisplayのWhatsApp通話向けアバター生成技術。音声、IMU由来の頭部姿勢、本人の参照動画を使う拡散Transformerと、低遅延推論の構成を解説する。

## 著者の主張

- Metaによると、教師・生徒蒸留で拡散を2ステップにし、先読みなしで4フレームずつ生成する。頭部姿勢の抽出にはflow matchingで学習した残差CNNを使用する。4秒の参照クリップ11本を順次選び、KVキャッシュを更新する。C++推論とPyTorch AOTInductorによる事前コンパイルを採用し、H100で4フレームの生成に約80 msかかると報告している。

## 裏取り・注意点

- unverified。実用性・再現性は未確認。速度、画質、プライバシー上の説明はMetaの報告。記事には学習データ、モデル重み、再現用コードの配布手順は示されていない。初期提供は米国のEarly Accessと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Meta公式ブログ、2026年12月18日。https://www.meta.com/en-gb/blog/introducing-hologram-most-powerful-way-connect-using-meta-ray-ban-display/

## 変更履歴

- 2026-12-22: 初回登録
