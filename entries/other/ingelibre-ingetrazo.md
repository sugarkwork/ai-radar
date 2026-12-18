---
name: "IngeTrazo"
genre: "other"
url: "https://github.com/ingelibre/ingetrazo"
repo: "ingelibre/ingetrazo"
license: "GPL-3.0"
language: "Python"
archived: false
flags: ["unverified"]
risk_notes: "投稿者は地理参照サイト上での作図、ベースマップタイル、地形、測量点、写真測量メッシュの読み込みを説明しているが、提供されたREADME部分ではこれらを確認できない。実用・再現性は独立確認していない。"
stars: 1771
forks: 292
open_issues: 457
size_kb: 130468
created: "2026-06-06"
updated: "2026-12-18"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/dextune/status/2121906062630732166"]
fetched_at: "2026-12-18T13:27:43.856405+00:00"
---

# IngeTrazo

## 出来ること

- 公式READMEによると、フリーフォームの3Dモデリング、押し出し・くぼみ・段差・貫通穴などのPush/Pull、ソリッド操作、IFCクラスのタグ付けとIFC数量の出力に対応する。READMEは`.skp`の読み込み、STL・OBJ・COLLADA・glTF/GLBの入出力も説明している。投稿者はベースマップ、地形、測量点、写真測量メッシュを挙げているが、提供されたREADME部分では確認できない。

## 目的・背景

- READMEは、建築・エンジニアリングや3Dデザイン向けに、手描きのような操作感の3Dモデラーを提供する目的を説明している。BIMタグ付けを通じてモデルから数量拾い・予算作成へつなぐ構想も記載されている。

## 依存関係

- READMEによると、Python、Qt、`.skp`リーダーは配布物に含まれ、追加インストールは不要。Linux版FlatpakではREADME記載のリポジトリ追加・インストール・起動コマンドを使用する。

## 実行条件

- READMEはLinux、Windows、macOSを対象として記載している。macOSはApple Silicon（M1以降）。macOSではアプリが未署名のため初回起動時に右クリックしてOpenする手順が案内されている。macOS版ではDWG読み込みに対応しない旨も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux x86_64のFlatpak手順（README記載）:
```bash
flatpak remote-add --user --if-not-exists ingetrazo https://ingetrazo.com/ingetrazo.flatpakrepo
flatpak install --user ingetrazo com.ingetrazo.IngeTrazo
flatpak run com.ingetrazo.IngeTrazo
```
Windowsは最新リリースのセットアップインストーラーまたはportable ZIP、macOSはApple Silicon向けDMGを取得してApplicationsへドラッグする手順がREADMEに記載されている。

## 変更履歴

- 2026-12-18: 初回登録
