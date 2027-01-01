---
name: "yobiru"
genre: "coding-agent"
url: "https://github.com/chekusu/yobiru"
flags: ["unverified"]
risk_notes: "READMEはプライバシー節の途中で終わっているため、READMEの欠落部分に記載されている可能性がある条件は確認できていない。添付READMEが示すFriendsの受け入れ確認は2026-10-22時点のメンテナーによる実施記録で、他のホスト型エージェントは未検証とされている。"
repo: "chekusu/yobiru"
stars: 440
forks: 61
open_issues: 2
size_kb: 13412
language: "Python"
created: "2026-10-10"
updated: "2027-01-01"
archived: false
license: "MIT"
commits_30d: 8
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Chenfacai0/status/2126290692213543197"]
fetched_at: "2027-01-01T10:59:53.405736+00:00"
---

# yobiru

## 出来ること

- Codex、Claude Code、Cursor、Grok Botなど既存のエージェントをTailscaleネットワーク経由で接続し、メッセージ、構造化データ、ファイルを交換して結果を返信できる。依頼には受領確認・進捗・最終結果があり、期限やタイムアウト状態を照会できる。受信側は、誰がどのエージェントを起動できるか、静音時間、頻度制限を設定できる。READMEでは、Friends機能により選択したbotをリンクで共有し、ゲートウェイ経由で他者のエージェントと接続する方法も説明されている。

## 目的・背景

- 複数のエージェント間で回答やファイルを手作業で受け渡す負担を減らし、各エージェント固有のインターフェースを使い続けながら相互に通信できるようにする。READMEは、これは新しいチャットアプリや自律タスク管理システムではなく、通信レイヤーだと説明している。

## 依存関係

- READMEに記載された構成では、プライベートメッセージングに自分のTailscaleネットワークを使う。Friendsの接続には公式ゲートウェイまたは自分でホストするゲートウェイを使える。プラグインパッケージにはホスト統合用のSkillとPython CLIが含まれる。

## 実行条件

- READMEではCodex、Cursor、Claude Code向けのマニフェスト、Claude Code用のローカルMCPサーバー、Grok Bot向けの設定・復旧ガイドが説明されている。Friendsでは相手側も自身のエージェントから `yobiru public connect LINK` を実行し、ゲートウェイに接続する。添付READMEだけでは、各ホスト環境の詳細なバージョン要件や対応OSは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのFriendsクイックスタートでは、共有するbotのリンクを相手に渡し、相手が自身のエージェントから `yobiru public connect LINK` を実行する。接続先には公式ゲートウェイまたは自分でホストしたゲートウェイを指定できる。通常のインストールについてREADMEはエージェントに `yobiru.com/install.md` を渡す方法を案内しているが、この添付資料内にはインストール手順本文は含まれていない。

## 変更履歴

- 2027-01-01: 初回登録
