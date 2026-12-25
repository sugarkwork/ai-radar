---
name: "3D Icons"
genre: "coding-agent"
url: "https://github.com/Jaksenc/3d-icons"
repo: "Jaksenc/3d-icons"
license: "MIT"
stars: 6
language: "Python"
created: "2026-12-14"
updated: "2026-12-14"
forks: 1
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 9496
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/CY160909/status/2133322778707476792"]
fetched_at: "2026-12-25T12:01:39.943218+00:00"
---

# 3D Icons

## 出来ること

- 編集可能な`.mjs`のThree.jsシーンからミニチュア3Dアイコンを作成し、共有の`icons.json`でカメラ、照明、配色、出力サイズを設定する。ローカルレンダラーで透過画像を書き出し、ライト・色付き・ダーク背景やテキストの横に並べたギャラリーで表示を確認できる。READMEではPNG、WebP、AVIFの出力例を案内している。

## 目的・背景

- アイコン一式の見た目を揃え、既存アイコンに合わせた追加や、共通設定の変更による再レンダリングを行うためのエージェントスキル。READMEは、自動監査で視覚的な欠陥を見逃すことがあるため、ギャラリーでの目視確認も案内している。

## 依存関係

- README記載のローカルレンダラーのセットアップでは、Python環境にPillow、NumPy、Playwrightをインストールし、Playwright経由でChromiumを導入する。スキル導入の`npx`コマンドにはNode.jsが必要。レンダリングはPlaywrightに含まれるランタイムを使うため、別途Node.jsのインストールは不要と説明されている。

## 実行条件

- READMEではPython 3.12でレンダラーをテストしたと記載。macOSまたはLinux向けのエージェントなし実行例を掲載し、ローカルレンダラーはChromium上でWebGL2を使いオフライン実行すると説明している。インストール先のエージェントはClaude Code、Codex、Cursor。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Skills CLIを使う場合は`npx skills add Jaksenc/3d-icons -g`で全体に導入し、プロジェクト内だけなら`-g`を省く。続いてPython環境で`python3 -m pip install Pillow numpy playwright`、`python3 -m playwright install chromium`を実行する。追加の実行例とCLIの説明はREADMEの案内を参照。

## 変更履歴

- 2026-12-25: 初回登録
