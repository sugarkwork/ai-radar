---
name: "Omega"
genre: "agent-framework"
url: "https://github.com/future-agi/omega"
repo: "future-agi/omega"
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "READMEによるとWindows対応は部分的で、CIはサブエージェントのテストのみ（マージを止めない）。掲載デモはモデルをスクリプト上の代役で再現しており、実際のモデルを使った動作例ではない。投稿の機能説明を独立した実測結果とは扱わない。"
stars: 2956
forks: 105
open_issues: 85
size_kb: 181654
language: "TypeScript"
created: "2026-12-10"
updated: "2026-12-23"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2135630957202006101"]
fetched_at: "2026-12-23T17:44:05.532232+00:00"
---

# Omega

## 出来ること

- 公式READMEは、目標を与えたエージェントが作業を計画し、専門エージェントへ委任し、スケジュールやイベントに応じて動作し、クラッシュ後も継続できる長時間稼働のチーム向けフレームワークと説明している。自己改善は「verified outcomes」に基づくものとして説明されている。READMEの説明であり、ここでは独立した性能検証を示すものではない。

## 目的・背景

- 単発のリクエストと応答で終わるエージェントでは、数時間・数日続く作業、セッションをまたぐ記憶、専門家チームでの作業に足りない場合があるとして、長時間・継続稼働するエージェントチーム向けに設計されたとREADMEは説明している。

## 依存関係

- CLIのnpm導入にはNode.js 22.18.0以上が必要。READMEはPythonから利用する場合、`omega serve`で提供したエージェントを`omega-client`で呼び出す方法も案内している。

## 実行条件

- READMEによるとmacOSとLinuxで動作し、Linux x64はCIでテストされている。macOSにはCIジョブがない。Linuxではチャットシェルのサンドボックスに非特権ユーザー名前空間が必要で、Ubuntu 23.10以降では既定で制限される。Windows対応は部分的で、CIはサブエージェントのテストのみ。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.18.0以上の環境で、公式README記載のコマンドを実行する。
```bash
npm i -g @future-agi/omega
omega --version
```

## 変更履歴

- 2026-12-23: 初回登録
