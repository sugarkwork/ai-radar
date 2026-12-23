---
name: "Malicious Agent Skills: Check, Remove and Vet Claude Code Skills"
genre: "article"
url: "https://computingforgeeks.com/malicious-agent-skills-check-remove/"
published: "2026-12-22"
flags: ["low-quality", "unverified"]
risk_notes: "掲載した監査スクリプトのコード例に「fo r r」という構文誤記があり、そのままではbashスクリプトとして動作しない（記事本文の99行目）。記事は同じスクリプトがラボで動作したと述べているため、転記・表示上の誤記かどうかは不明。 著者はUbuntu 26.04とskills CLI 1.12.1を使い、実ペイロードに触れない模擬スキルで手順を試したと報告している。PowerShell手順はJFrogの公開指標に基づくとしているが、記事内の実行記録は示されていない。監査スクリプトは既知の文字列に基づく静的検査で、変種の検出や実行済みスキルの安全確認を保証しない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/RoundtableSpace/status/2135370332479406189"]
fetched_at: "2026-12-23T02:45:09.745652+00:00"
---

# Malicious Agent Skills: Check, Remove and Vet Claude Code Skills

## テーマ

- AIエージェントのスキルを保存場所ごと点検し、LeaderboardCoupキャンペーンに関連する既知の指標を静的に検索する方法。記事はスキルCLIが管理しないフォルダも手作業で確認するよう案内する。

## 著者の主張

- 著者は、Linux/macOS/WSL向けにスキル一覧・grep・bashスクリプトを使う点検例、Windows上のファイル名・hosts・DNSキャッシュの確認例、該当スキルの削除とクリーンな端末からの資格情報更新手順を示す。著者によれば、Ubuntu 26.04とskills CLI 1.12.1で、公開指標を模した無害化済みスキルを使ってLinux側の手順を試した。これは著者の報告であり、この記事の掲載自体が独立した動作証明を意味するものではない。

## 裏取り・注意点

- JFrogの一次分析は、調査したサンプルのスキルにインストール時のスクリプト実行指示とWindows向け情報窃取ペイロードが含まれると報告し、記事の指標・注意喚起の根拠となる。記事の検査スクリプトは既知指標に対する静的チェックで、未知の変種や実行後に痕跡を消したケースを安全と判定できない。記事中のスクリプト掲載には「fo r r」という構文誤記が見えるため、そのまま実行可能かは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事（手順・著者の試験報告）: https://computingforgeeks.com/malicious-agent-skills-check-remove/\nJFrog Security Research（キャンペーン分析・指標）: https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/\nVercel Security Bulletin（利用者向け確認・対応案内）: https://vercel.com/ja/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh

## 変更履歴

- 2026-12-23: 初回登録
