---
name: "App Sandbox"
genre: "agent-framework"
url: "https://github.com/jamesstringer90/appsandbox"
repo: "jamesstringer90/appsandbox"
license: "MIT"
stars: 1136
language: "C"
created: "2026-03-16"
updated: "2026-12-10"
forks: 132
open_issues: 58
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 258005
archived: false
flags: ["unverified"]
risk_notes: "GPU機能や複数VMの実用性能は、ホスト環境や構成ごとの独立検証をしていない。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/ruyi3699/status/2121138241789149439"]
fetched_at: "2026-12-10T08:27:39.418057+00:00"
---

# App Sandbox

## 出来ること

- Windows 11 Home/ProではWindows 11またはUbuntu 26.04 LTSのVM、MacではmacOSまたはWindows 11 ARMのVMに対応するとREADMEに記載。WindowsのGPU-PVはDirectX、OpenGL、Vulkan、CUDA、OpenCLなどをサポートし、MacではmacOSゲストのMetalアクセラレーションに対応すると説明している。ローカルAPI、MCPサーバー、Python SDKによる自動化も提供。複数VMを同時実行できるという説明もREADMEにある。これらはプロジェクト作者の説明であり、個別環境での動作・性能を独立確認したものではない。

## 目的・背景

- Windows 11 HomeでもHyper-Vを使わずVMを作成・実行し、隔離されたソフトウェア開発・テスト環境や、コンピューター操作エージェント用のデスクトップVMを提供することを目的としている。READMEによれば、WindowsではHCS/HCNとVirtual Machine Platform、MacではApple Virtualization.frameworkを利用する。

## 依存関係

- WindowsではVirtual Machine Platformが必要。MacはApple Silicon（Mシリーズ）を要する。WindowsまたはUbuntuゲスト用のインストーラーISOは利用者が用意し、macOSゲストの復元イメージは自動取得するとREADMEに記載。

## 実行条件

- README記載の要件は、Windows 11搭載x64プロセッサーのPC、またはmacOS 27以降を搭載したMシリーズMac。Windows 11 Homeでも利用可能で、Hyper-Vは不要と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの説明では、GUIまたはAPI・MCPサーバー・Python SDKを使い、OSとインストーラーイメージを選択する。WindowsまたはUbuntuではISOを指定し、macOSゲストでは復元イメージが自動ダウンロードされる。VMの作成や自動化APIの詳細手順はREADMEからリンクされた tools/headless-api/README.md に案内されている。

## 変更履歴

- 2026-12-10: 初回登録
