---
name: "blenderwright"
genre: "mcp-server"
url: "https://github.com/HoldMyBeer-gg/blenderwright"
repo: "HoldMyBeer-gg/blenderwright"
stars: 267
forks: 28
open_issues: 0
size_kb: 41028
language: "Python"
created: "2026-03-22"
updated: "2026-11-23"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/51mplicity/status/2124212578746352062"]
fetched_at: "2026-12-26T16:21:28.937050+00:00"
---

# blenderwright

## 出来ること

- READMEによると、ClaudeなどのAIアシスタントからMCP経由でBlenderを操作し、モデリング、シーン設定、アニメーション、レンダリングなどを行える。モデリング、メッシュ編集、マテリアル、シェーダーノード、照明、カメラ、リギング、UV、ジオメトリノードなどを扱うツールを備える。作者は、専門プロンプトやワークフロー、ビジュアルフィードバック、メッシュ品質分析で3D制作を支援すると説明している。

## 目的・背景

- READMEでは、自然言語でBlenderの制作作業を操作できるMCPサーバーとして紹介されている。掲載されている制作例や効果の説明は作者による報告であり、独立した実測結果ではない。

## 依存関係

- Blender内の拡張機能はPython標準ライブラリとbpyのみを使い、Blender内へのpipインストールは不要とREADMEに記載。MCPサーバーはuvx blenderwrightで起動でき、uvがない場合の選択肢としてpip install blenderwrightも記載されている。

## 実行条件

- READMEではBlender 5.2 LTSを対象とし、Blender 5.1以前は非対応と明記。Blenderに拡張機能をインストールして有効化し、3D ViewportのNパネルからサーバーを開始したうえで、Claude CodeなどのMCPクライアントを接続する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの手順に従い、uvx blenderwrightでMCPサーバーを起動できる状態にする。2. GitHub ReleasesからBlender拡張機能のzipを取得し、Blender 5.2 LTSのPreferences > Get Extensions > Install from Diskからインストールして有効化する。3. 3D ViewportでNパネルのblenderwrightタブを開き、Start Serverを押す。4. Claude Codeでは claude mcp add blenderwright -- uvx blenderwright を実行して接続する。

## 変更履歴

- 2026-12-26: 初回登録
