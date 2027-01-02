---
name: "Basalt Mistral 5"
genre: "model-serving"
url: "https://github.com/mtaelp/basalt-mistral-5"
repo: "mtaelp/basalt-mistral-5"
license: "MIT"
stars: 0
language: "C++"
created: "2026-12-18"
updated: "2026-12-31"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 89029
archived: false
flags: ["unverified"]
risk_notes: "添付READMEはmainブランチの内容と明記されていますが、候補リポジトリはmtaelp/basalt-mistral-5であり、README内の手順例やリンク先はjesdga95/basaltを指しています。候補リポジトリ固有の配布物、ライセンス、対応条件やREADMEとの一致は、この添付本文だけでは確認できません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2139293124132278627"]
fetched_at: "2027-01-02T10:28:00.315387+00:00"
---

# Basalt Mistral 5

## 出来ること

- 添付READMEは、Basaltを大規模言語モデルのローカル推論エンジンと説明し、Mistral 5 Nanoなどを対応モデルとして列挙しています。NVIDIA Blackwell GPUで動作し、OpenAIおよびAnthropic API互換のサーバーを提供すると記載されています。

## 目的・背景

- READMEには、Blackwell GPU上でMoEモデルの専門家部分をシステムRAMに置いて推論する構成や、複数GPUの利用が説明されています。

## 依存関係

- README記載の要件は、NVIDIA Blackwell GPU、x64 LinuxまたはWindows 10 1903以降、あるいは対応するBlackwell Arm64環境です。ネイティブ実行にはCUDA 13 cuBLASが必要です。ソースビルドにはCUDA 13 Toolkit、CMake、LinuxではGCC 13以降、WindowsではMSVC 19.44以降などが必要とされています。

## 実行条件

- READMEは、x64環境ではNVIDIAドライバーR580以降、Linux Arm64ではR580以降、Windows Arm64ではR616以降を要求しています。Linuxのプリビルト版はglibc 2.38とGLIBCXX_3.4.32を要し、Ubuntu 22.04では動作しないと説明されています。候補リポジトリ固有の条件かどうかは添付READMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付READMEの例では、リリースを取得して展開し、uv syncでPython環境を準備した後、モデルパックをダウンロードして設定ファイルを作成し、basalt config check、basalt serve --configでサーバーを起動します。例示されている手順はREADME内でjesdga95/basaltを参照しており、候補リポジトリでの再現性は確認できません。

## 変更履歴

- 2027-01-02: 初回登録
