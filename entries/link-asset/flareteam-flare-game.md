---
name: "Flare: Empyrean Campaign"
genre: "link-asset"
url: "https://github.com/flareteam/flare-game"
flags: ["unverified"]
risk_notes: "アート・データの商用利用と再配布の具体的な条件、必要なクレジット表記、Blenderファイルの拡張子・対応版は、添付READMEだけでは確認できない。ゲームの翻訳状況は素材自体の対応言語を示すものではない。 GitHub APIでライセンスを確認できていません。"
repo: "flareteam/flare-game"
stars: 1380
forks: 288
open_issues: 71
size_kb: 1441838
language: "CMake"
created: "2012-09-17"
updated: "2026-12-28"
archived: false
license: "unknown"
commits_30d: 4
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/dextune/status/2125409140432576624"]
fetched_at: "2026-12-29T06:40:30.764988+00:00"
---

# Flare: Empyrean Campaign

## 出来ること

- ダークファンタジー風のシングルプレイヤー向け2DアクションRPGのゲームデータとアートを参照できる。READMEによると、art_srcにはアート生成に使ったBlenderファイルなどの原稿データが含まれる。

## 目的・背景

- FLAREエンジンを使ったゲームで、READMEによると、ゲームデータの多くはINI形式の設定ファイルを使い、マップはTiledで編集する。

## 依存関係

- ゲームを動かすにはFLAREエンジンを使う。READMEは、このリポジトリのゲームデータに対して最新版のエンジンを推奨している。

## 実行条件

- READMEにはWindowsとLinuxのユーザーmodディレクトリが記載されている。古いエンジンでは一部のゲーム要素が正しく動作しない可能性があるとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: Flare: Empyrean CampaignのアートとデータファイルはCC BY-SA 3.0で、後のバージョンも許可される。フォントは別ライセンス。（出典: https://github.com/flareteam/flare-game）
商用利用: Flare: Empyrean Campaignのアート・データは、別途指定のない限りCC BY-SA 3.0以降で、条件を守れば商用作品に利用できる。素材自体の販売・再配布も可能だが、原素材には同ライセンスを適用し、改変素材の配布には指定された同種または互換ライセンスを適用する。ライセンス本文またはURIの提供なども必要。（出典: https://github.com/flareteam/flare-game/blob/master/LICENSE.txt）
クレジット表記: CC BY-SA 3.0が適用される素材の配布・公衆への提供では、著作権表示を保持し、提供されている作者名、作品名、指定URIおよび改変の表示を媒体に応じて合理的に記載する必要がある。素材ごとの作者は公式Creditsを確認する。クレジット表示とは別に、ライセンス本文またはURIの提供も必要。（出典: https://github.com/flareteam/flare-game/blob/master/LICENSE.txt）
対応ファイル形式: ゲームデータにはINI形式の設定ファイルが使われ、READMEには画像・音声形式としてpng、oggが明記されている。公式Creditsには個別の3D素材としてart_src/icons/artifacts/book.blendも記載されている。Blenderの対応バージョンは確認できない。（出典: https://github.com/flareteam/flare-game/blob/master/README）

## 最短手順

- ゲームを試す場合、READMEが案内するDownloadsページからエンジンとゲームのバンドルを入手する。ソースから導入する場合はエンジンをビルドして一度起動し、指定されたmodをユーザーmodディレクトリにコピーして、設定画面のModsタブでfantasycoreとempyrean_campaignを有効にする。Blender原稿はリポジトリのart_srcを参照する。

## 変更履歴

- 2026-12-29: 初回登録
