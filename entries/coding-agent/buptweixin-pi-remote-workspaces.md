---
name: "Pi Remote"
genre: "coding-agent"
url: "https://github.com/buptweixin/pi-remote-workspaces"
repo: "buptweixin/pi-remote-workspaces"
license: "MIT"
stars: 5
language: "TypeScript"
created: "2026-11-16"
updated: "2026-11-25"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 13
size_kb: 545
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2125122377369432463"]
fetched_at: "2026-12-28T00:22:20.849718+00:00"
---

# Pi Remote

## 出来ること

- SSHワークスペースを保存し、pi / pi-webではread、write、edit、bash、grep、find、lsなどのツールをリモート側へ振り分ける。ローカル確認用の読み取り専用ツールも提供する。SSH設定のHost aliasやIncludeを読み込み、ProxyJump、ProxyCommand、IdentityFile、ssh-agentなどシステムのOpenSSH設定を利用する。READMEによると、秘密鍵やパスワードを拡張がコピー・保存することはなく、SSH失敗時にローカル実行へフォールバックしない。

## 目的・背景

- Pi coding agent、pi-web、PI-DesktopからSSH先のファイルを読み書きし、プロジェクト検索やコマンド実行を行うためのリモートワークスペース。セッションごとにホストとディレクトリを割り当て、設定はセッション再開や再起動後も保持されるとREADMEに記載されている。

## 依存関係

- ローカル側はNode.js 22.19以降とシステムのsshクライアントが必要。リモート側はLinuxまたはmacOS、Python 3.8以降、bash（なければ /bin/sh にフォールバック）が必要。高速検索にはripgrepが推奨され、未導入時はgit ls-filesまたはPython検索へフォールバックする。Gitパネルにはリモート側のgitが必要。

## 実行条件

- 接続前に端末でSSH認証とホストフィンガープリントを確認し、信頼済みホスト鍵とSSH鍵またはssh-agent認証を準備する。拡張はBatchMode=yesを使い、SSH設定がaskの場合はStrictHostKeyChecking=yesを既定とする。パスワード入力、対話型MFA、初回のホスト鍵確認は端末で行う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `pi install npm:@arnowei/pi-remote-workspaces` で導入し、Piまたはpi-webを再起動する。会話で `/remote` を開き、SSH alias、リモートディレクトリ、ワークスペース名を指定して追加する。保存したワークスペースを選択するか `/remote use <id>` を実行し、接続を確認してから作業する。

## 変更履歴

- 2026-12-28: 初回登録
