---
name: "Beyond Pixels: Grounding Video World Models with State-Centric Information"
genre: "article"
url: "https://kyutai.org/beyondpixels/"
published: "2026-12-07"
flags: []
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2130248527372534087"]
fetched_at: "2027-01-02T01:52:28.107398+00:00"
---

# Beyond Pixels: Grounding Video World Models with State-Centric Information

## テーマ

- ゲーム状態を動画と併せて学習・生成に使うworld modelについて、Rocket ScienceのRocket League系カーサッカーとViZDoomを対象に、動画のみのモデル、状態遷移と描画を分けるモデル、動画・状態のdual-streamモデルを比較するKyutaiの研究紹介記事。

## 著者の主張

- 著者らは、Rocket Scienceの状態データは117個の数値で表現でき、状態遷移の学習には31Mパラメータのモデルでも大規模モデルに近い予測性能が得られたと報告している。dual-streamモデルでは動画と状態がcross-attentionで情報交換し、状態付きクリップが学習データの10%でも、全件に状態ラベルを付けた場合に近い結果になったと述べる。また、ルールベースのRoLeSynthで方策の偏りを抑えたり、MAGNET/HOVERのような追加アクションを含む軌跡を合成したりする方法を紹介している。これらは記事・著者による研究結果の説明であり、独立した再現確認ではない。

## 裏取り・注意点

- 記事は追加結果と定性的サンプルを示し、詳細はプレプリントを参照する構成。公式GitHub READMEではモデル構成、指標、実行環境、依存関係、データ生成・再現手順へのリンクを確認できる。コードはMIT、モデルとデータはCC BY-NC-SA 4.0とREADMEに記載され、Rocket Leagueコンテンツの商用利用にはEpic Gamesの別途許可が必要とされる。記事内の性能値は著者らの報告であり、本登録では独立実測していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Kyutai公式記事: https://kyutai.org/beyondpixels/ ; 公式GitHub README: https://github.com/kyutai-labs/beyondpixels

## 変更履歴

- 2027-01-02: 初回登録
