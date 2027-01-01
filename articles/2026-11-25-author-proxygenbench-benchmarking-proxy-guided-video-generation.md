---
name: "ProxyGenBench: Benchmarking Proxy-Guided Video Generation"
genre: "article"
url: "https://2kxx.github.io/ProxyGenBench/"
published: "2026-11-25"
flags: ["unverified"]
risk_notes: "掲載されている評価結果は著者らの報告であり、独立再現は確認していない。研究対象の5つの動画生成器やベンチマーク結果を一般の制作環境へ適用できる範囲は、この資料だけでは確定できない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/cutetoxicguy/status/2126360414665539587"]
fetched_at: "2027-01-01T22:14:55.675466+00:00"
---

# ProxyGenBench: Benchmarking Proxy-Guided Video Generation

## テーマ

- アニメーション付き3Dブロックアウトなどの構造的なプロキシを使って動画生成を制御する方法を評価するベンチマーク。

## 著者の主張

- 著者らは、60シーン・312評価ケースで5つの動画生成器を評価し、構造の保持（Preserve）、不足内容の補完（Complete）、テキスト・画像・音声条件の対象への結び付け（Bind）を分けて測定したと説明している。プロキシの詳細度を上げると構造保持が改善する一方、補完が低下する場合があり、構造への追従だけでは条件の正しい結び付けを保証しないと報告している。

## 裏取り・注意点

- 公式プロジェクトページは、構造プロキシがシーン配置、動き、カメラ挙動、イベント順を示すと説明し、評価結果を論文報告値と明記している。arXivの論文要旨でも312ケース・60シーン・5生成器と同様の結論を確認した。数値や効果は著者らの報告であり、この確認では独立再現していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式プロジェクトページ: https://2kxx.github.io/ProxyGenBench/
arXiv論文: https://arxiv.org/abs/2611.34457

## 変更履歴

- 2027-01-01: 初回登録
