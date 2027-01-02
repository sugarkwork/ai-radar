---
name: "Twring"
genre: "agent-framework"
url: "https://github.com/saasagelabs/twring"
repo: "saasagelabs/twring"
license: "Apache-2.0"
stars: 34
language: "TypeScript"
created: "2026-11-03"
updated: "2027-01-02"
forks: 8
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 35950
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: GitHub APIのlicense値はApache-2.0だが、READMEではserver・relay・self-host kitをAGPL-3.0、app・computer tool・その他をApache-2.0としている。 API由来のlicense値 Apache-2.0 とREADMEの内訳が一致しない。READMEではserver・relay・self-host kitがAGPL-3.0、app・computer tool・その他がApache-2.0とされているため、利用対象ごとに確認が必要。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2139210181976244393"]
fetched_at: "2027-01-02T06:16:13.122503+00:00"
---

# Twring

## 出来ること

- READMEによると、Hermes、Claude Code、Codexなど既存エージェントとのライブ通話、通話中の割り込み、エージェントからの着信、音声またはタップによる承認に対応する。Twringは音声入出力と通話制御を担当し、エージェントのモデル・メモリ・ツールは接続先に残るという説明。

## 目的・背景

- 既に稼働しているエージェントをスマートフォンから呼び出し、作業完了時などにはエージェント側から着信できるようにするプロジェクト。機能説明と利用実績はREADME上の作者側の記載で、独立した動作検証ではない。

## 依存関係

- セルフホスト手順ではDockerを使う。音声プロバイダーとしてREADMEはDeepgram、Cartesia、xAIを挙げている。

## 実行条件

- セルフホストはインターネットから到達可能なLinuxマシンまたはVPSとDockerが必要。READMEのワンコマンド導入案内では、DeepgramまたはxAIの音声アカウントも必要とされる。アプリはiPhoneとAndroid向けと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- セルフホストの場合、LinuxマシンまたはVPSでREADME記載の `curl -fsSL https://twring.com/install.sh | sudo sh` を実行し、アプリで「More options, Use my own server」を選んで表示されたコードを読み取り、通話する。READMEはアプリ経由のサービス利用手順も案内している。

## 変更履歴

- 2027-01-02: 初回登録
