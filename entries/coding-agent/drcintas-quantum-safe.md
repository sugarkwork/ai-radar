---
name: "quantum-safe"
genre: "coding-agent"
url: "https://github.com/DrCintas/quantum-safe"
flags: ["unverified"]
risk_notes: "README記載の機能・対応バージョン情報は作者による説明。独立した実機検証は未確認。"
repo: "DrCintas/quantum-safe"
stars: 339
forks: 65
open_issues: 3
size_kb: 2809
language: "Python"
created: "2026-12-05"
updated: "2026-12-07"
archived: false
license: "MIT"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2130263746555556219"]
fetched_at: "2027-01-02T02:11:23.936727+00:00"
---

# quantum-safe

## 出来ること

- 既存コードベースの暗号利用を調べ、耐量子暗号への移行候補を優先付けし、変更・検証・報告するAgent Skill。READMEによると、同梱スキャナーはRSA、ECDH/X25519/DH、ECDSA/EdDSA/DSA、旧式暗号・ハッシュ、TLS/SSH設定、暗号依存関係、リポジトリ内の鍵素材を調査する。鍵素材は秘密を表示せずPEMラベルだけを報告すると説明されている。単体利用できるPythonスキャナーと、TLSハンドシェイク確認用スクリプトも含む。

## 目的・背景

- READMEでは、アプリや既存データを壊さずに耐量子暗号へ移行する支援ツールとして説明されている。移行順序、旧形式との互換性、未対応箇所の記録を重視し、認証や監査、保証を提供するものではないとしている。

## 依存関係

- スキャナーはPython 3.9以降、標準ライブラリのみとREADMEに記載。TLS確認スクリプトはローカルにOpenSSL 3.5以降が必要と記載されている。Skillの利用にはAgent Skillsを読み込めるエージェントが必要と説明されている。

## 実行条件

- READMEにはClaude Codeのプラグインまたは手動導入、ClaudeアプリへのSkillアップロード、Agent Skills対応エージェントでの利用方法が記載されている。スキャナーはリポジトリを対象に実行し、TLS確認スクリプトは対象サーバー名を指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude CodeではREADME記載の手順でマーケットプレイスを追加し、`quantum-safe`をインストールする。手動導入の場合はSkillフォルダーをユーザーまたはプロジェクトのskillsディレクトリへ配置する。プロジェクト内で「Make this app quantum-safe.」などと依頼する。スキャナー単体は `python3 skills/quantum-safe/scripts/pqc_scan.py /path/to/repo` で実行できる。

## 変更履歴

- 2027-01-02: 初回登録
