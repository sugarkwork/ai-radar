---
name: "Dust3D"
genre: "3d-motion"
url: "https://github.com/huxingyi/dust3d"
repo: "huxingyi/dust3d"
license: "MIT"
stars: 3816
language: "C++"
created: "2016-12-15"
updated: "2026-12-23"
forks: 293
open_issues: 12
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 25
size_kb: 153579
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/hsianghui/status/2138015616372219948"]
fetched_at: "2026-12-31T10:13:42.225683+00:00"
---

# Dust3D

## 出来ること

- 3Dモデルの作成に使える。READMEはゲーム用モデル、3Dプリント用モデルなどを用途に挙げ、リギング、プロシージャルアニメーション、UV展開、GLBおよびFBX形式への出力を記載している。

## 目的・背景

- READMEでは、3Dモデルを簡単に作成できるクロスプラットフォームのソフトウェアとして説明されている。

## 依存関係

- ソースからビルドする場合、Qt 6（推奨）またはQt 5とqtbase、qtsvg、qtmultimedia、およびC++17対応コンパイラが必要。READMEのOS別手順ではWindowsにQt Online InstallerとVisual Studio 2022、macOSにHomebrew経由のQtとXcode Command Line Tools、LinuxにQt開発パッケージを挙げている。

## 実行条件

- READMEはWindows、macOS、Linux向けのビルド手順を掲載している。WindowsではQt Creatorでdust3d/application内の.proファイルを開いてビルド・実行する。macOS/Linuxでは同ディレクトリでqmakeを実行し、makeでビルドする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のソースビルド手順は、リポジトリをcloneし、dust3d/applicationを対象にビルドする方法。WindowsはQt Creatorで.proファイルを開いて実行し、macOS/Linuxは同ディレクトリでqmake、続けてmakeを実行する。

## 変更履歴

- 2026-12-31: 初回登録
