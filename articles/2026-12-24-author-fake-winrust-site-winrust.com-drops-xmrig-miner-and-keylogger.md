---
name: "Fake WinRust site winrust.com drops XMRig miner and keylogger"
genre: "article"
url: "https://hol.org/blog/winrust-fake-site-malware"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "検出指標や感染事例はHOL記事およびリポジトリissueの利用者報告に基づく。独立した実機検証は確認していない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/studio_yebisu/status/2136298789443170742"]
fetched_at: "2026-12-25T14:13:17.675404+00:00"
---

# Fake WinRust site winrust.com drops XMRig miner and keylogger

## テーマ

- WinRustを装う winrust.com の偽配布物について、感染事例、マルウェアの挙動、Windows上に残る痕跡と対処方法をまとめたHOLの調査記事。

## 著者の主張

- 記事は、偽インストーラーが管理者権限で実行された後にPowerShellスクリプトを取得し、情報窃取、キーロギング、クリップボード操作、暗号資産マイニング等を行うファイルや永続化タスクを配置したと報告している。感染後に本物のWinRust実行ファイルをダウンロードして囮として置く事例も記載。検出の手がかりとして C:\Windows\SystemHealth\Update 内のファイル、SysCheck2／SysCheckX タスク、Windows Defenderの除外設定、通信先と偽ドロッパーのSHA-256を挙げ、確認と対処の手順を説明している。

## 裏取り・注意点

- WinRust公式READMEは winrust.com が開発者のサイトではないこと、実行ファイルはGitHub Releasesから取得することを明記。公式リポジトリのissueには、複数の利用者が winrust.com 経由の感染や端末上の痕跡を報告し、ある事例ではDownloads内の実行ファイルが正規リリースと同じSHA-256だったと記録している。これらは公式リポジトリの侵害を示すものではない。本文の感染分析・検出手順は記事および利用者報告に基づく情報で、独立した実機検証は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- HOLの調査記事: https://hol.org/blog/winrust-fake-site-malware
WinRust公式README: https://github.com/HuhDept/WinRust
WinRust公式リポジトリ issue #480: https://github.com/HuhDept/WinRust/issues/480

## 変更履歴

- 2026-12-25: 初回登録
