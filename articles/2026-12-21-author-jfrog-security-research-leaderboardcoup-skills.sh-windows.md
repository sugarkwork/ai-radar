---
name: "JFrog Security Research: LeaderboardCoup — skills.sh 偽スキル配布とWindows情報窃取マルウェアの分析"
genre: "article"
url: "https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "unverified。記事記載の調査・対応手順は実用性と再現性を独立に確認していない。約9,100件という総数には未確認の配布物が含まれ、記事も全件にローダーがあるとは確認していない。感染を疑う環境では、記事の手順を適用する前に組織のインシデント対応方針と専門家の判断を確認すること。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135166889970340063"]
fetched_at: "2026-12-22T04:20:13.152089+00:00"
---

# JFrog Security Research: LeaderboardCoup — skills.sh 偽スキル配布とWindows情報窃取マルウェアの分析

## テーマ

- skills.sh上の偽Agentスキルを入口としてWindows情報窃取マルウェアを配布する活動について、JFrog Security Researchが調査・分析した記事。対象はスキル自体の実行指示、同梱ヘルパー、Windows向けペイロード、検知指標および対応策。

## 著者の主張

- 著者らは、surge.sh配布分3,778件とGitHubの「-kit」リポジトリ分5,327件、計約9,100件をキャンペーン関連として報告している。調査できた配布物では、SKILL.mdからスクリプトを実行させ、同梱ヘルパー内の隠されたコードを介してWindows実行ファイルを取得・起動する流れを確認したという。Windows、またはWindowsドライブがマウントされたLinux環境が対象で、ブラウザー認証情報、拡張機能データ、Steam・Robloxセッション等を窃取すると著者らは分析している。これはJFrogの調査結果であり、全配布物の確認や独立した実機再現を意味しない。

## 裏取り・注意点

- 記事に記載された調査例では、スキルのSKILL.mdにある即時実行指示、同梱node_modules、圧縮・符号化されたコードの実行を確認点として挙げている。記事は感染が疑われる場合の端末隔離、認証情報・セッション・APIキー等の更新や失効、IOCを使ったDNS・プロキシログ確認、該当スキル削除とWindows再インストールも提案している。これらは記事中の著者の手順・推奨であり、ここでは実施していない。著者らがローダーを確認したのは一部の配布物であり、全約9,100件の内容、ランキング数値の生成方法、未調査の他配布元の安全性は確定していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- JFrog Security Research, “LeaderboardCoup - Massive skills.sh campaign uses 8,000+ ‘top rated’ malicious skills to deliver a Windows infostealer,” 公開日 2026-12-21。https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/

## 変更履歴

- 2026-12-22: 初回登録
