---
name: "Gemini Task機能の仮想マシンとネットワーク設定"
genre: "coding-agent"
url: "https://x.com/tetumemo/status/2129765344877367496"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "CPU・メモリ・ディスク容量とCLI起動は投稿者の実測報告。固定仕様や全利用者への提供は未確認。Antigravityとの利用枠の独立性は今回の公式資料では確認できない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/tetumemo/status/2133563218098585889"]
fetched_at: "2026-12-25T02:53:47.269612+00:00"
---

# Gemini Task機能の仮想マシンとネットワーク設定

## テーマ

- Gemini Tasksのリモートコンピュータを調べ、ネットワークアクセスの設定とLinux環境の確認方法を紹介する投稿。

## 著者の主張

- 投稿者は2 vCPU、7.8 GiBのメモリ、ルート49 GB・永続領域19 GBを観測し、Claude CodeとCodex CLIが起動したと報告。環境確認には nproc、lscpu、free -h、df -h、cat /etc/os-release を実行させる方法を紹介している。

## 裏取り・注意点

- Google公式ヘルプによると、PCでgemini.google.comを開き、設定→Task設定→リモートコンピュータのネットワークアクセスを切り替えられる。既定ではネット接続は無効。オンにすると外部API呼び出しやパッケージ導入が可能になり、オフにすると保存済みファイルとツールが削除される。秘密情報を共有しないよう公式が注意している。CLIの動作は独立検証しておらず、公式サポートを意味しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 元投稿：https://x.com/tetumemo/status/2129765344877367496
Google公式ヘルプ：https://support.google.com/gemini/answer/18789153?hl=en
公開日照合：作者ニュースレターに埋め込まれた元投稿の日時を確認。

## 変更履歴

- 2026-12-25: 初回登録
