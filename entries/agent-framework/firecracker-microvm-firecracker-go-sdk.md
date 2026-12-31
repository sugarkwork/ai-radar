---
name: "firecracker-go-sdk"
genre: "agent-framework"
url: "https://github.com/firecracker-microvm/firecracker-go-sdk"
repo: "firecracker-microvm/firecracker-go-sdk"
license: "Apache-2.0"
stars: 680
language: "Go"
created: "2018-11-10"
updated: "2026-11-10"
forks: 170
open_issues: 53
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 1340
archived: true
flags: ["unverified"]
risk_notes: "READMEによると、2026年11月10日以降は非保守で、firecracker-containerdの終了に伴いSDKも非推奨となっている。投稿にあるBedrock AgentCore、Lambda MicroVMs、Firecrackerの性能値との関係は、添付READMEでは確認できない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/stretchcloud/status/2138287744514490416"]
fetched_at: "2026-12-31T09:33:34.416945+00:00"
---

# firecracker-go-sdk

## 出来ること

- READMEでは、Firecracker APIのOpenAPI生成クライアントを抽象化し、GoプログラムからFirecracker VMを操作するライブラリと説明されている。README記載のCNI例では、CNI設定を使ったネットワークインターフェースをVMに接続し、起動後にSDKのStaticConfigurationからネットワーク設定を参照する。

## 目的・背景

- READMEによると、当初の用途はfirecracker-containerdとの連携であり、同プロジェクトの終了に伴ってSDKも非推奨となった。READMEは2026年11月10日時点で非保守と記している。

## 依存関係

- READMEのCNI例では、CNI設定ファイルとptp、host-local、firewall、tc-redirect-tapの各プラグインが必要。ptpとhost-localは例で使われているもので必須ではないとREADMEに記載されている。CNI構成のネットワークインターフェースを使うには、SDK実行環境にLinuxのCAP_SYS_ADMINおよびCAP_NET_ADMINが必要。

## 実行条件

- ビルドにはGo 1.23以降とGo modulesが必要。FirecrackerはLinux tapデバイスのみをサポートするとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのCNI例では、/etc/cni/conf.d/fcnet.conflistにnameがfcnetのCNIネットワークリストを置き、必要なCNIプラグインを/opt/cni/binに配置する。Go SDKのMachineにNetworkInterfaceを設定し、CNIConfigurationのNetworkNameをfcnet、IfNameをveth0にする。VMのStart成功後、NetworkInterfaces[0].StaticConfiguration.IPConfiguration.IPAddrから例示されたIP設定を参照できる。

## 変更履歴

- 2026-12-31: 初回登録
