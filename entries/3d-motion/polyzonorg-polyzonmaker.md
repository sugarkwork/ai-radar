---
name: "Polyzon Maker"
genre: "3d-motion"
url: "https://github.com/PolyzonOrg/PolyzonMaker"
repo: "PolyzonOrg/PolyzonMaker"
license: "MIT"
stars: 13
language: "TypeScript"
created: "2026-11-11"
updated: "2027-01-01"
forks: 1
open_issues: 1
commits_30d: 37
commit_cadence: "daily"
commits_90d: 100
size_kb: 7610
archived: false
flags: ["unverified"]
risk_notes: "AIモデルごとにライセンスが異なり、README記載の地域制限や非商用条件がある。利用するモデルの条件を個別に確認すること。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2126541600423915868"]
fetched_at: "2027-01-02T06:44:31.702048+00:00"
---

# Polyzon Maker

## 出来ること

- 写真または文章から3Dモデルを生成し、複数写真からの形状再構成、写真内の部位ごとの生成、印刷向けの形状確認と寸法設定に対応するとREADMEは説明している。STL/3MFで保存でき、複数のスライサーを開ける。READMEには、101種類の印刷用ツール、CAD/OpenSCAD、MCP経由のAIエージェント連携も記載されている。

## 目的・背景

- READMEによると、3D生成モデルをローカルコンピューターで実行し、生成形状を確認して3Dプリント用に準備するアプリ。利用者が選んだモデルの重みを必要時に取得し、アプリ側ではアカウントやサブスクリプションを要求しないとしている。

## 依存関係

- デスクトップアプリはTauri 2、Svelte 5、Rustコアで構成される。AIモデルは作者からHugging Face経由で取得するとREADMEに記載。モデルごとにライセンスが異なる。

## 実行条件

- README記載の配布対象はWindows 10/11 x64、macOS 12以降（Apple Silicon/Intel）、Linux x64。Windows/LinuxではモデルごとのGPU・CPU対応状況に差があり、READMEに記載の実行確認状況もモデルと環境によって異なる。Linuxの.debにはlibwebkit2gtk-4.1-0が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHubのReleasesから対象OSのインストーラーを取得して起動し、アプリ内でモデルを選んで写真または文章から生成する。生成物を印刷用に確認・寸法設定し、STLまたは3MFで保存する。ソースからビルドする場合はREADME記載の手順でリポジトリを取得し、apps/desktopでmacOS/Linuxはsh build.sh、WindowsはBUILD.cmdを実行する。

## 変更履歴

- 2027-01-02: 初回登録
