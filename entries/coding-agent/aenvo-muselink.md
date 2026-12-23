---
name: "MuseLink"
genre: "coding-agent"
url: "https://github.com/Aenvo/MuseLink"
repo: "Aenvo/MuseLink"
license: "MIT"
stars: 908
language: "Rust"
created: "2026-11-24"
updated: "2026-12-22"
forks: 163
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 25592
archived: false
flags: ["unverified"]
risk_notes: "投稿者はTailscale Funnelの利用や高リスク操作の確認待ち時間を120秒と説明していますが、添付READMEでは120秒の失効条件を確認できません。投稿にある設定一式の実用性・再現性も未確認です。READMEはMuseLinkがMITライセンスであると記載していますが、添付範囲にLICENSE本文はありません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/0xGky/status/2134052587397885952"]
fetched_at: "2026-12-23T03:57:12.943173+00:00"
---

# MuseLink

## 出来ること

- 公式READMEによると、MuseLinkはMuseからローカルPC上のファイルを検索・読み書きし、任意で開発ツールやシェルコマンドを制限付きサンドボックス内で実行するデスクトップアプリです。接続経路としてTailscale Funnel（公開到達可能）、Tailscale Serve（Tailnet内限定）、Cloudflare名前付きトンネルを案内しています。コマンド実行は初期状態で無効で、利用者が有効化した場合も高リスク操作には承認が必要と説明されています。これらはREADMEに記載された機能説明であり、独立した実機検証結果ではありません。

## 目的・背景

- READMEでは、Museの公式カスタムコネクターを通じてローカルPCのファイル操作や、PC上のプログラミングAgentへのタスク依頼を可能にする拡張として説明されています。アカウント情報やログインセッションを保存・模倣せず、接続と権限を利用者が管理する設計だと作者は説明しています。

## 依存関係

- READMEのWindows導入説明ではWebView2が必要です。接続には選択した経路に応じてTailscaleまたはCloudflare名前付きトンネルを使います。コマンド実行のサンドボックス方式はOSごとに異なるとREADMEに記載されています。

## 実行条件

- READMEはWindows x64、Linux x64、macOS Universal（Apple SiliconおよびIntel）向け配布物を案内しています。Windows版はWebView2が必要です。macOSでは初回起動時にGatekeeperの許可が必要となる場合があり、READMEは未署名・未公証である旨も説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の範囲では、1) GitHub ReleasesからOSに合う配布物を入手して起動する、2) 「接続」でMuse用の専用トークンを作成し、操作範囲とフォルダーを設定する、3) Tailscale Funnel、Tailnet内限定のTailscale Serve、またはCloudflare名前付きトンネルから接続方式を選ぶ、4) コマンド実行が必要な場合だけ設定で有効化し、サンドボックスと承認を使う、という流れです。投稿者はWindowsポータブル版でmuse-connector.exeを起動しTailscale Funnelを使う手順を紹介していますが、投稿の120秒失効条件は添付READMEでは確認できません。

## 変更履歴

- 2026-12-23: 初回登録
