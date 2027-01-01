---
name: "Seeing to Drive on a Single Board: Attention-Free Depth for Onboard Robot Navigation"
genre: "article"
url: "https://itaim18.github.io/seeing-to-drive/"
published: "2026-11-24"
flags: ["unverified"]
risk_notes: "性能・効果の数値は著者らが記事と論文で報告した内容で、独立検証は未確認。実用時の再現性も未確認。シミュレーション環境や実機構成など、記事に記載された評価条件の範囲で読むこと。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/tokufxug/status/2126135865324015739"]
fetched_at: "2027-01-01T10:45:03.224462+00:00"
---

# Seeing to Drive on a Single Board: Attention-Free Depth for Onboard Robot Navigation

## テーマ

- Raspberry Pi 5とHailo-8L上で動かす、注意機構を使わない単眼深度推定と小型ローバーのナビゲーション。記事は、Depth Anything V2-LargeをResNet-34 U-Netへ蒸留する構成、床と障害物の接点から距離を求める幾何手法、地図作成・経路計画・SLAMを含むスタックを説明する。

## 著者の主張

- 著者らは、Hailo-8Lのint8処理で注意重みの一部が量子化ステップを下回る問題を測定し、注意機構を除いた蒸留モデルを採用したと説明。Pi 5上で27.1 FPS、int8出力とfloat出力の相関0.99993、シミュレーションの保持データでAbsRel 0.269を報告している。障害物距離は、物体が床に接する画像位置とカメラ高を使って推定し、ナビゲーションスタックをオンボード実行する構成を提示。数値と効果は著者らの報告である。

## 裏取り・注意点

- 記事に記載された手法、構成、数値、評価条件は著者らの説明として確認。著者らは、実走行の1,000点ではベンダーのDepth Anything V2-Smallと明確に区別できる差がなかったとし、シミュレーション結果と実走行結果を分けている。また、動画の一部フレームが学習データに含まれるためデモであって保持データ評価ではないこと、実走行データには正解深度がないこと、SLAMのスケール差が軌跡誤差に影響することも記事中で説明している。これらの主張と実装の再現性は独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者らの記事：https://itaim18.github.io/seeing-to-drive/\n論文の公開日・概要：https://arxiv.org/abs/2611.32718\n著者の公式リポジトリ（記事で案内されるコード）：https://github.com/itaim18/DANIEL

## 変更履歴

- 2027-01-01: 初回登録
