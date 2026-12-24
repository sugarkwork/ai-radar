---
name: "Muse Pocket"
genre: "other"
url: "https://github.com/viticci/muse-pocket"
repo: "viticci/muse-pocket"
license: "Apache-2.0"
stars: 63
language: "C"
created: "2026-10-02"
updated: "2026-10-02"
forks: 11
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1189
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、物理機で確認されたのはSSD1677搭載リーダーで、UC8179・UC8279のパネルドライバーは実機未確認。画面のテキストはASCIIフォントで、アクセント付き文字や絵文字は「?」になる。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/WillyK09174840/status/2136101347883897247"]
fetched_at: "2026-12-24T15:30:59.769085+00:00"
---

# Muse Pocket

## 出来ること

- Xteink X4 ProにMuseのキャラクター画像、名前、短いステータス、バッテリー残量を電子ペーパー表示する。明るさ、色味、リフレッシュ速度、向き、スリープを設定できる。Museがガジェットのコマンドを呼び出して表示を更新する。

## 目的・背景

- 使っていないXteink X4 ProをMuse用の小型電子ペーパーコンパニオンとして使うコミュニティプロジェクト。XteinkまたはMetaの公式製品ではない。

## 依存関係

- Xteink X4 Pro、導入済みのCrossPoint 1.6.5 for X4 Pro、microSDカード、Wi-Fiまたはカードへのファイル転送手段、Museアプリ、Developer mode、自分で取得するMuse SDK token、ESP-IDF 6.0.1搭載のビルド用コンピューターが必要。Muse pairingにはGadget SDK Termsへの同意も必要。

## 実行条件

- 一般のX4およびX3は異なるハードウェアのため対象外。READMEはSSD1677搭載の物理リーダーでMuse pairing、キャラクター・ステータス表示、設定を確認したと記載。UC8179とUC8279のパネルドライバーは含まれプローブされるが、プロジェクトによる実機確認はない。画面テキストはASCIIフォントで、アクセント付き文字と絵文字は「?」になる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. docs/build.mdに従いビルドし、トークンをローカルで個人用コピーへ追加する。2. docs/install.mdに従いインストールしてペアリングする。CrossPointを別のファームウェアスロットに残し、復帰手順を確認する。3. Museアプリでアクセスを確認し、Wi-Fiを選択した後、Museにキャラクター描画とステータス更新を依頼する。ファームウェアには個人のトークンが含まれるため、秘密に保ち、issueやreleaseに添付しない。

## 変更履歴

- 2026-12-24: 初回登録
