---
name: "LetRecovery"
genre: "other"
url: "https://github.com/NORMAL-EX/LetRecovery"
repo: "NORMAL-EX/LetRecovery"
license: "unknown"
stars: 4301
language: "Rust"
created: "2026-01-02"
updated: "2026-12-12"
forks: 440
open_issues: 6
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 16
size_kb: 31337
archived: false
flags: ["unverified"]
risk_notes: "商用利用は禁止されています。実際の再インストールやディスク操作の安全性・動作は独立検証していません。READMEはCIで実ディスクへの書き込みや再起動を行わず、隔離環境での別途検証が必要としています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2123323389758624057"]
fetched_at: "2026-12-24T22:21:47.155572+00:00"
---

# LetRecovery

## 出来ること

- 公式READMEによると、Windowsの再インストール、システムバックアップ、オンラインでのシステムイメージ取得、ドライバーのエクスポート・インポート、ブート修復などを提供します。WIM、ESD、SWM、GHO、ISO形式を扱い、デスクトップ環境とWinPEに対応すると説明されています。

## 目的・背景

- Windowsのインストールや保守に使う機能をまとめた、ソースコード公開のシステム再インストールツールです。READMEでは個人の学習・研究・非商用利用を許可し、商用利用を禁止しています。

## 依存関係

- READMEに記載された技術・構成要素はRust、tokio、aria2、wimlib / WIMGAPI / DISM、Ghostです。利用時の追加依存関係はREADMEの記述範囲で確認できません。

## 実行条件

- README記載の要件は、通常環境では64-bit Windows 7–11、WinPE環境ではプロジェクトの配布物に対応する64-bit WinPE、管理者権限、4GB以上の空きメモリです。UEFIまたはLegacy BIOSに対応するとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式Releasesから取得し、管理者として起動して「システムインストール」でローカルまたはオンラインのイメージを選択、対象パーティションを指定して開始します。インストールで対象パーティションがフォーマットされる可能性があるため、READMEは事前バックアップを求めています。

## 変更履歴

- 2026-12-24: 初回登録
