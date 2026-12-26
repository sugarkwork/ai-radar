---
name: "Coda-DaVinci: Reimagining Video Generation with Code2Video"
genre: "article"
url: "https://coda-davinci.github.io/"
published: "2026-11-19"
flags: []
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2123907740724519329"]
fetched_at: "2026-12-26T05:32:34.732751+00:00"
---

# Coda-DaVinci: Reimagining Video Generation with Code2Video

## テーマ

- coding agentが作る実行可能な3Dシーンを動画生成のガイドに使うCode2Videoについて、いつ3D modelingを使い、対象ごとにどの粒度でproxyを作り、何を動画モデルに任せるかを扱う研究。公式ページでは、比較動画を同じタイムスタンプから再生し、利用可能な3D proxyも見られるとしている。

## 著者の主張

- 著者らは、明示的な構造制御が必要なタスクでは3Dシーンを使い、自然な身体動作が優先されproxyの利点が小さい場合は直接生成を選ぶ方針を説明している。環境・物体には構造化した形状を使い、人間のproxyは粗くして細かな動きを動画モデルに任せる。proxyを確認したcoding agentが、対象の外観や動作をproxy entityに結び付けるプロンプトを書く。著者らの実験では粗いproxyは動きの自然さ、中程度の形状粒度はシーン一貫性に有利で、Blenderは診断用subsetでThree.jsより高いスコアを約2倍のagent token costで得たと報告している。これらは論文・プロジェクトページ上の著者報告であり、個別環境での再現を確認したものではない。

## 裏取り・注意点

- 公式プロジェクトページは、比較対象の動画合成にSeedance 2.5を使用したと記載し、12ケースの比較、proxy表示、評価指標を案内している。arXivの論文ページでは2026-11-19提出、2026-11-25改訂のv2を確認。公式ページに示された結果や手法の説明は著者の報告として扱う。実装リポジトリはページからリンクされているが、本登録対象はプロジェクト記事。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式プロジェクトページ: https://coda-davinci.github.io/\narXiv論文ページ: https://arxiv.org/abs/2611.26595

## 変更履歴

- 2026-12-26: 初回登録
