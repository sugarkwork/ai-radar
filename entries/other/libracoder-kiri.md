---
name: "Kiri"
genre: "other"
url: "https://github.com/libracoder/kiri"
repo: "libracoder/kiri"
license: "Apache-2.0"
stars: 18373
language: "Rust"
created: "2026-11-02"
updated: "2026-12-18"
forks: 918
open_issues: 120
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 20358
archived: false
flags: ["unverified"]
risk_notes: "Docker DesktopやOrbStackとの速度・軽さの比較値、Kubernetesの起動時間などはREADME上の作者の説明であり、独立した実測として確認していない。WindowsはWSL 2が必要。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/RoundtableSpace/status/2121932475102544163"]
fetched_at: "2026-12-18T21:12:33.166499+00:00"
---

# Kiri

## 出来ること

- 公式READMEでは、KiriをDocker Engine APIを話すコンテナランタイムとして説明し、Docker CLI、Compose、buildxでの利用を挙げている。コンテナ、イメージ、ネットワーク、ボリューム、ビルドに加え、単一ノードKubernetes、Linuxマシン、ポート共有などの機能を列挙。作者はDocker Desktopより高速・軽量と述べているが、比較値は独立検証されていない。

## 目的・背景

- READMEは、Docker Desktopの起動が遅くアイドル時に重いことを背景として挙げ、Rust製の軽量な代替を目指すと説明している。

## 依存関係

- OS・環境要件として、macOS 12.3以降、Windows 10/11ではWSL 2、またはLinuxを記載。

## 実行条件

- macOSはApple siliconまたはIntel、Windowsはx86-64またはArmとWSL 2が対象。LinuxはUbuntu、Fedoraなどを記載。具体的なインストーラーはOSに応じて.dmg、.msi、.deb/.rpm、またはNix flake。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOSでは `brew install --cask libracoder/kiri/kiri` でデスクトップアプリを導入する方法をREADMEが示す。配布ページからOS対応のインストーラーを取得する方法も記載。初回起動後、Docker CLIで `docker --context kiri run --rm alpine echo hello` を実行する。READMEにはheadless CLIとdaemonのHomebrew導入手順もある。

## 変更履歴

- 2026-12-18: 初回登録
