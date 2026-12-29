---
name: "BlenderXAlpha-3DGenSkill"
genre: "mcp-server"
url: "https://github.com/ig-shadow-walker/BlenderXAlpha-3DGenSkill"
repo: "ig-shadow-walker/BlenderXAlpha-3DGenSkill"
license: "MIT"
stars: 35
language: "JavaScript"
created: "2026-07-07"
updated: "2026-07-21"
forks: 2
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 121
archived: false
flags: ["unverified"]
risk_notes: "生成・配置、費用見積もり、精錬機能などの効果はREADMEの説明に基づく作者の主張で、添付README内にデモはなく独立実測は未確認。READMEが参照するSKILL.mdの具体的手順本文は添付範囲にない。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2130384421836722347"]
fetched_at: "2026-12-29T00:52:03.772763+00:00"
---

# BlenderXAlpha-3DGenSkill

## 出来ること

- READMEによると、テキスト・画像・複数視点画像からの3D生成、既存ライブラリ素材の再利用、同一モデルの複製、Blenderプリミティブの利用、既存シーンを考慮した配置、任意のリグ・リトポロジー・UV展開・再テクスチャ・パーツ分割に対応する。Alpha3Dが既定で、TripoまたはMeshyも選択可能と説明されている。これらの機能説明は作者による記載で、添付README内で独立実測は確認できない。

## 目的・背景

- MCP対応コーディングエージェントから3D生成サービスと稼働中のBlenderをつなぎ、シーンの計画、生成費用の提示、利用者の確認後のモデル生成・取り込み・配置を行うことを目的とする。生成サービス側がモデル生成と任意の精錬を行い、Blender MCPブリッジが実行中のBlenderでbpyコードを実行する構成とREADMEに記載されている。

## 依存関係

- README記載の前提は、ローカルで動作するMCP対応エージェント（Claude Code、Cursor、OpenAI Codex CLI）、Alpha3DまたはTripoまたはMeshyのアカウントとMCPコネクタ、Blender MCPブリッジのアドオン、およびBlender 4.xまたは5.x。bpyコード実行ツールをMCP経由で公開するブリッジが必要とされる。

## 実行条件

- READMEでは、エージェントとBlenderを同じコンピューター上で動かし、Blenderを起動してブリッジを稼働させる構成を前提としている。完全なホスト型サンドボックスでローカルアクセスがない環境では動作しないと記載。生成にはプロバイダーのクレジットを使用し、費用確認後に承認して進めると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの概要手順：1) エージェント、3DプロバイダーのMCPコネクタ、Blender MCPブリッジを用意する。2) Blenderを開いてブリッジを起動する。3) エージェントにシーンと必要な素材を依頼する。4) 提示された素材一覧と費用を確認して承認する。5) 生成済みモデルが順次Blenderへ取り込まれ、配置される。READMEは詳細な手順をskills/alpha-scene-gen/SKILL.mdに案内しているが、その本文は添付されていない。

## 変更履歴

- 2026-12-29: 初回登録
