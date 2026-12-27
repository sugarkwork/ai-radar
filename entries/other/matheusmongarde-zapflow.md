---
name: "ZapFlow OS"
genre: "other"
url: "https://github.com/matheusmongarde/zapflow"
repo: "matheusmongarde/zapflow"
license: "MIT"
stars: 907
language: "JavaScript"
created: "2026-12-02"
updated: "2026-12-17"
forks: 265
open_issues: 4
commits_30d: 22
commit_cadence: "daily"
commits_90d: 22
size_kb: 7858
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "READMEは導入前の「Pedágio」として、WhatsAppグループ参加、Xアカウントのフォロー、別プロジェクトへのスター付与などを列挙している。 一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TheArthiAI/status/2131672644047315325"]
fetched_at: "2026-12-27T10:50:55.406197+00:00"
---

# ZapFlow OS

## 出来ること

- READMEでは、WhatsAppの問い合わせ対応、販売ファネル、Pix決済、予定管理、AIエージェントをまとめたCRMとして説明されている。複数の事業・拠点、チーム内の役割や権限、複数のWhatsApp番号にも対応すると記載。これらはREADME上の機能説明であり、独立した動作確認はしていない。

## 目的・背景

- WhatsAppを使う事業者向けに、顧客対応や営業、決済、予定などの業務を一つのアプリにまとめることを目的としている。READMEは無料・オープンソースでPCまたはVPS上で動かせると説明している。

## 依存関係

- READMEにはNode.js 22.13以上とReact 19の表示がある。

## 実行条件

- READMEの手順はMac/LinuxとWindowsを対象としている。Node.jsがない場合は導入スクリプトがインストールし、古い場合は更新するとREADMEに記載。VPSで使う場合はHTTPS対応ドメインを使うよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Mac/Linux: `git clone https://github.com/matheusmongarde/zapflow.git`、`cd zapflow`、`./instalar.sh`、`npm start`。Windows PowerShell: 同じリポジトリをcloneして移動後、`powershell -ExecutionPolicy Bypass -File instalar.ps1`、`npm start`。起動後はREADME記載のローカルアドレスを開いてオンボーディングを進める。

## 変更履歴

- 2026-12-27: 初回登録
