---
name: "Agent 沙箱横向实测：进程沙箱、gVisor 与 microVM 的性能对比"
genre: "article"
url: "https://www.agentconnect.md/zh/blog/agent-sandbox-microvm-benchmarks/"
published: "2026-12-20"
flags: ["unverified"]
risk_notes: "数值来自作者在单台嵌套虚拟化机器上的测试；除启动测试20次外，其余项目每项仅测2至3次并取中位数，未计算p99，也未在裸金属上验证。作者说明发布后只对脚本做了冒烟测试并复测部分项目，没有重跑完整实验。结果不一定适用于其他硬件与工作负载。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/OLDPANN/status/2137524757549682911"]
fetched_at: "2026-12-28T14:40:51.531464+00:00"
---

# Agent 沙箱横向实测：进程沙箱、gVisor 与 microVM 的性能对比

## テーマ

- 同一Linuxマシン上で11種類のサンドボックス構成を比較し、起動、システムコール、ファイルI/O、ネットワーク、停止・復帰、アイドル時メモリを測定した記事。特に、microVMのワークスペースでvirtiofs共有ディレクトリとゲスト専用ブロックデバイスを使った場合の小ファイル処理の差を扱う。

## 著者の主張

- 著者の測定では、microsandboxで2万個の小ファイルを展開する時間はvirtiofs共有ディレクトリで41.5秒、ゲスト専用ブロックデバイスで2.58秒だった。virtiofs利用時のmicroVM構成では12.7〜86.8秒。起動から短いコマンド実行、破棄までの所要時間は0.7〜5.9秒で、著者は測定範囲では起動よりワークスペースのストレージ方式が小ファイル処理に大きく影響したと述べる。gVisorは展開が2.04秒だった一方、git addとcommitは12.65秒。これらは記事の測定結果であり、他環境で独立確認された値ではない。

## 裏取り・注意点

- 記事記載の条件は、16 vCPU・62 GiBのUbuntu 24.04.4 KVMゲスト、nested virtualization有効、VMとコンテナは2 vCPU・2 GiB。テスト対象のバージョン、実行方法、各測定の回数、中央値の扱いも記事に記載されている。起動は20回、その他は2〜3回で中央値、p99と10台を超える並列実行は未測定。作者は裸金属ではmicroVMが速くなると予想するが、裸金属での再測定は未実施としている。公開スクリプトの環境準備はシステム全体へ依存パッケージを導入するため、作者はREADMEを先に読むよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- AgentConnectチーム「Agent 沙箱横向实测：进程沙箱、gVisor 与 microVM 的性能对比」https://www.agentconnect.md/zh/blog/agent-sandbox-microvm-benchmarks/

## 変更履歴

- 2026-12-28: 初回登録
