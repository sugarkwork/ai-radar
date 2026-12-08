---
name: "Scaling Git at OpenAI"
genre: "article"
url: "https://openai.com/index/scaling-git-at-openai/"
published: "2026-11-02"
flags: ["unverified"]
risk_notes: "性能値、信頼性、導入結果はOpenAIによる自社環境での報告で、独立した検証ではない。記事はPandoの汎用配布手順や外部組織での再現性を示していない。"
type: "article"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/DevKazu42/status/2120123199752954233"]
fetched_at: "2026-12-08T04:40:39.002677+00:00"
---

# Scaling Git at OpenAI

## テーマ

- OpenAIのモノレポ向けGitバックエンド「Pando」の設計と導入。Gitプロトコルと既存のGitワークフローを維持しながら、ブランチごとの書き込み並列化とpackの再利用による読み取り拡張を説明する。

## 著者の主張

- 著者らは、Pandoの本番環境でmedian push latencyを約5分の1にし、1日あたり約1ペタバイトのGitデータを配信していると報告する。また、Pandoの導入後にmedian push latencyを約80%減らし、マージ信頼性を改善したと述べる。これらはOpenAIの環境についての著者報告。

## 裏取り・注意点

- 記事は、push時にpackをblob storageへ保存し、メタデータ上でref versionを記録してref pointerを更新する仕組み、fetch時のpack選択、バックグラウンドcompactionを説明する。導入は既存ソース管理へのread/write-through proxyから始め、内部Git CLI wrapperで段階的にクライアントを移行したと記載。Pandoを一般利用者向けに配布・導入する手順や、第三者環境での検証結果は記事に示されていない。記事の整合性モデルでは、同一refの更新は直列化される一方、複数ブランチを読むと異なる時点の状態を観測する場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- OpenAI公式技術記事「Scaling Git at OpenAI」。公開日: 2026-11-02。https://openai.com/index/scaling-git-at-openai/

## 変更履歴

- 2026-12-08: 初回登録
