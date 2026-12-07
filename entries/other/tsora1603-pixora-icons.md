---
name: "pixora-icons"
genre: "other"
url: "https://github.com/tsora1603/pixora-icons"
repo: "tsora1603/pixora-icons"
license: "CC-BY-4.0"
stars: 278
language: "Python"
created: "2026-02-17"
updated: "2026-12-03"
forks: 17
open_issues: 12
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 100
size_kb: 15536
archived: false
flags: ["unverified"]
risk_notes: "Pixora Accentについて、作者はvibe-codedであり、エラーや視覚的な不整合が生じる可能性があると記載しています。他のレンダラーでは選択したアクセントカラーではなくベージュのフォールバックが表示される場合があります。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/dextune/status/2120854119418409473"]
fetched_at: "2026-12-07T06:45:06.089608+00:00"
---

# pixora-icons

## 出来ること

- Linuxデスクトップ向けのピクセル風アイコンテーマです。Pixoraは固定色、Pixora Darkは同じアートワークにダークテーマ向けフォールバックを使います。Pixora Accentはフォルダーの本体部分をKDEのアクセントカラーに合わせ、グリフは形状と細部を保ちながらその色の暗い色合いで表示するとREADMEが説明しています。

## 目的・背景

- READMEによると、アーカイブ済みの16ビットアイコンテーマの系譜を引き継ぎ、元のアプリのアイコンを認識しやすい状態に保ちながらピクセルアートのスタイルを加えることを目指しています。

## 依存関係

- READMEには、Dolphinを既定のファイルマネージャーとして使い、QT_QPA_PLATFORMTHEME=qt6ctを設定している場合はqt6ct-kdeのインストールが必要との注意があります。

## 実行条件

- Pixora AccentはKDE Plasma 6アプリケーションのうち、KDEの色スキーム対応SVGローダーを使うものを対象としています。READMEではQt 6.8.2とKIconThemes 6.13.0でテストしたと記載しています。他のレンダラーでは選択したアクセントカラーの代わりにベージュのフォールバックが表示される場合があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Arch Linuxでは、README記載のいずれかのAURヘルパーで `paru -S pixora-icons-git` または `yay -S pixora-icons-git` を実行します。手動導入ではリポジトリをcloneし、`scripts` ディレクトリで `./install.sh` を実行します。Pixora Accentを選ぶには、KDEの「システム設定 → 色とテーマ → アイコン」でPixora Accentを選び、「色とテーマ → 色」でアクセントカラーを選択して適用します。

## 変更履歴

- 2026-12-07: 初回登録
