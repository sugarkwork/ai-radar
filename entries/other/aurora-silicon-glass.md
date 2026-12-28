---
name: "Glass"
genre: "other"
url: "https://github.com/aurora-silicon/Glass"
repo: "aurora-silicon/Glass"
license: "unknown"
stars: 653
language: "C"
created: "2026-08-03"
updated: "2026-12-27"
forks: 41
open_issues: 47
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 24580
archived: false
flags: ["unverified"]
risk_notes: "READMEはGlassを実験的研究ソフトウェアと説明し、macOS 27.2/27.3のファームウェア基準、Windows Test Signingの必要性を記載しています。Windowsのクラッシュ、データ破損、復旧が必要になる可能性も警告しています。提供されたREADME本文では機種別対応表のM1/M4に関する部分を確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/shenxiankk/status/2130820037259022766"]
fetched_at: "2026-12-28T06:54:46.984120+00:00"
---

# Glass

## 出来ること

- READMEは、Apple Silicon Mac向けWindows 11 ARM64カーネルドライバー、AicHal、Borealis GPUスタック、関連ツールをプロジェクトの構成として説明しています。GPUスタックとしてVulkan 1.4、D3D12、D3D11、OpenGLを挙げています。機能やベンチマークはREADME上のプロジェクト説明であり、独立した実機検証結果としては扱っていません。

## 目的・背景

- Apple Silicon MacでWindows 11 ARM64を動かすためのオープンソースドライバーおよび関連ツール群です。READMEでは実験的研究ソフトウェアと位置づけています。

## 依存関係

- READMEはWindows Driver Kit（WDK）を使うビルドを案内しています。また、aurora-installerが各マシンのmacOSからファームウェアを抽出すると説明しています。完全な依存関係一覧は提供されたREADME本文から確認できません。

## 実行条件

- 対象はWindows 11 ARM64です。READMEはmacOS 27.2/27.3のファームウェア基準とWindows Test Signingを挙げています。機種別の対応表は提供されたREADME本文が途中で終わっているため、M1/M4を含む全機種の対応状況は確定できません。READMEはクラッシュ、データ破損、復旧が必要になる可能性を警告しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはGlassと関連リポジトリを指定ブランチから取得する手順を掲載しています。Glass、aura、mu、mesa、speakerguarddはunified-windowsブランチ、aurora-installerはmainブランチを指定しています。ビルドとテストの詳細はREADMEの「Build & Test」節を参照してください。Windows Test Signingの有効化も必要条件として記載されています。

## 変更履歴

- 2026-12-28: 初回登録
