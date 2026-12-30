---
name: "NimbleChonk"
genre: "model-serving"
url: "https://github.com/hamb1y/nimblechonk"
repo: "hamb1y/nimblechonk"
license: "unknown"
language: "C++"
stars: 22
created: "2026-12-27"
updated: "2026-12-29"
forks: 1
open_issues: 3
commits_30d: 31
commit_cadence: "daily"
commits_90d: 31
size_kb: 17809
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能値・品質比較・キャッシュ効果は作者の報告で、独立検証は未確認。READMEはNVIDIA Blackwell向けにのみテスト・保守していると明記。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/rS_alonewolf/status/2138110576823881877"]
fetched_at: "2026-12-30T06:43:24.430431+00:00"
---

# NimbleChonk

## 出来ること

- Linux上でMistral 5 Nano 95B-A7B向けの推論エンジンとOpenAI互換サーバーを提供する。READMEには、16 GB GPUと30–32 GB RAMでの実行、画像入力を扱うCPUビジョン経路、コンソールとJSONテレメトリAPIが説明されている。最大213.4 tok/sなどの数値はREADME掲載の作者ベンチマーク。

## 目的・背景

- READMEによると、単一の16 GBコンシューマーGPUと30–32 GB RAMで、Mistral 5 Nano 95B-A7BのネイティブMXFP4を実行するためのLinux向けエンジン。キャッシュ、NVMeストリーミング、CPUビジョン処理などの設計意図も説明されている。

## 依存関係

- README記載の前提はg++、cmake、ninja、python3、git、liburing、libpng、libjpeg、libwebp、NVIDIAドライバー（libcuda.so.1）。ビルドにはNinjaを使用する。

## 実行条件

- READMEではLinux向け、NVIDIA Blackwellのみテスト・保守対象とされている。記載されたベンチ環境はRTX 5070 Ti 16 GB、Ryzen 9 9900X、30 GiB DDR5、NVMe SSD、Arch Linux。Ubuntu/Debian、Fedora、Archの依存パッケージ導入例も掲載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの導入例は `curl -fsSL https://raw.githubusercontent.com/hamb1y/nimblechonk/main/install.sh | bash`。導入後は `nimblechonk serve` でサーバーを起動、`nimblechonk run --image screenshot.png` で画像付きCLIチャット、`nimblechonk bench` でベンチマークを実行する。

## 変更履歴

- 2026-12-30: 初回登録
