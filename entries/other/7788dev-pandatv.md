---
name: "Panda"
genre: "other"
url: "https://github.com/7788dev/PandaTv"
flags: ["unverified"]
risk_notes: "READMEはプレーヤーの機能と外部线路の設定方法を説明していますが、作品の配信権、各线路の提供元・継続性、作品の視聴可否は確認できません。DRPY线路は実行可能なスクリプトを含むため、READMEも導入前の出所確認を案内しています。"
repo: "7788dev/PandaTv"
stars: 1545
forks: 150
open_issues: 2
size_kb: 949194
language: "TypeScript"
created: "2026-11-19"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/Manorgw/status/2134702620656718164"]
fetched_at: "2026-12-21T01:55:49.307301+00:00"
---

# Panda

## 出来ること

- 公式READMEによると、デスクトップ、スマートフォン、タブレット、テレビ向けの影音プレーヤー。线路の自動検出と手動切替、画質切替、HLS広告セグメントのフィルター、イントロ・エンディングのスキップ、弹幕表示、收藏、視聴進度のローカル保存に対応すると説明されています。桌面版は片名・拼音・拼音首字母で検索できると記載されています。これらはREADMEの機能説明であり、個別の线路や作品での再生結果を独立確認したものではありません。

## 目的・背景

- READMEでは、複数のOS・端末で使えるオープンソース影音プレーヤーとして紹介されています。Pandaアカウント登録なしで、收藏や視聴進度などを端末内に保存すると説明されています。

## 依存関係

- ソースからのビルドにはNode.js 24とnpmを使用するとREADMEに記載。AndroidビルドはJDK 21、Android SDK Platform 37、Build Tools 37.0.0、iOS/iPadOSビルドはmacOS、Xcode 16+、XcodeGenも必要とされています。

## 実行条件

- README記載の配布対象はWindows、macOS、Linux、Android 7.0+、iOS/iPadOS 15.0+、Android TV 5.1+。iOS/iPadOS向けは未署名IPAのため、自署名またはAltStore・SideStore等でのサイドロードが必要と説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 配布版はGitHub ReleasesのAssetsから端末に合うパッケージを選び、READMEの表にある方法でインストールします。DRPY线路を追加する場合、桌面・スマートフォン・タブレットでは「设置 → 线路 → 管理 → 添加」からDRPY线路を選び、`.js`ファイルをアップロードするか、スクリプトを直接返すHTTPS URLを入力します。導入前にスクリプトがアクセスするドメインを確認するようREADMEが注意しています。

## 変更履歴

- 2026-12-21: 初回登録
