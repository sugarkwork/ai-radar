---
name: "生成AI研究室(102) MiniMax H3を「アプリ1本」で動かすFreeVideo"
genre: "video-gen"
url: "https://make-profit.net/2026/11/17/genai-lab-102-freevideo-minimax-h3-standalone-app-8gb-vram-16gb-ram-windows-mac-linux-vdn-h3-8-step-int8-fp8-auto-rtx-5060-ti-16gb-486s-10s-1344x768-community-results-60-gpus-v0-6-1-apache-2/"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "記事の数値・利用者報告は記事執筆者による実機検証ではなく、公式資料とコミュニティ報告の紹介。FreeVideo自体の動作や性能は独立確認していない。記事は2026-11-17時点のv0.6.1を扱うため、現在のREADMEや仕様とは版が異なる可能性がある。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Phantom_202601/status/2122681699318513775"]
fetched_at: "2026-12-23T01:31:01.482188+00:00"
---

# 生成AI研究室(102) MiniMax H3を「アプリ1本」で動かすFreeVideo

## テーマ

- FreeVideoでMiniMax H3系の動画生成モデルVDN-H3をローカル実行する仕組みと、記事がまとめた導入・性能情報。記事はWindows、macOS、Linux向けのランチャー、8ステップVDN-H3、ハードウェアに応じた重み配置と精度選択を扱う。

## 著者の主張

- 著者は、FreeVideoがComfyUIや実行環境、モデルの導入をランチャーから行え、VDN-H3の重み配置と計算精度を機材に合わせて選ぶと説明している。RTX 5060 Ti 16GBで1344×768・10秒・2段サンプリングが486秒という値や、複数GPU・Macのコミュニティ報告も紹介する。これらの性能値は著者自身の測定ではない。

## 裏取り・注意点

- 対象記事は導入手順、実行計画の仕組み、計測条件と未確認事項を掲載している。照合したFreeVideo公式READMEも、Windowsで実行ファイルを起動してAutomatic installを選ぶ手順、モデルの初回取得、macOS Apple silicon preview、Linux AppImageまたはsetup.shによる導入を説明し、8ステップVDN-H3、ハードウェア適応、Apache-2.0のコードと別ライセンスのモデル重みを記載している。記事の486秒などは公式・利用者報告として区別され、実機での再現性は未確認。記事には画質差や日本語台詞の対応が資料に明記されない旨もある。READMEは現在の内容を確認したため、記事が扱うv0.6.1時点の細部と同一とは限らない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事（2026-11-17時点のFreeVideo v0.6.1についての記述）: https://make-profit.net/2026/11/17/genai-lab-102-freevideo-minimax-h3-standalone-app-8gb-vram-16gb-ram-windows-mac-linux-vdn-h3-8-step-int8-fp8-auto-rtx-5060-ti-16gb-486s-10s-1344x768-community-results-60-gpus-v0-6-1-apache-2/
公式FreeVideo README: https://github.com/FlashML-org/FreeVideo/blob/main/README.md
公式リポジトリ: https://github.com/FlashML-org/FreeVideo

## 変更履歴

- 2026-12-23: 初回登録
