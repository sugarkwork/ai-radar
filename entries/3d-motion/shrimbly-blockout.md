---
name: "Blockout"
genre: "3d-motion"
url: "https://github.com/shrimbly/blockout"
repo: "shrimbly/blockout"
license: "MIT"
stars: 192
language: "JavaScript"
created: "2026-11-11"
updated: "2026-12-14"
forks: 20
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 70817
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131939664713961682"]
fetched_at: "2026-12-27T05:48:57.754117+00:00"
---

# Blockout

## 出来ること

- READMEによると、Claude CodeまたはCodexにチャットでショットを指示し、簡易形状と人物で3Dセットを作成、カメラをキー設定し、ショットを編集できます。カメラ移動プリセット、イージング、音楽の配置に対応し、全ショットを順番に含むMP4を書き出します。任意でComfyUIワークフローをタイムラインに合わせ、カメラ移動から時間指定プロンプトを作成してレンダリングできます。

## 目的・背景

- 生成動画モデル向けのリファレンス動画を、会話ベースで作成・編集するためのthree.jsキャンバスです。READMEはSeedance、Veo、Klingなどへの入力用途を案内しています。

## 依存関係

- README記載の手動セットアップではNode.js 20以上が必要です。ブラウザーはChrome、EdgeまたはSafari 17以降。ComfyUIレンダリングは任意で、Comfy Cloudまたは自前のComfyUIを利用すると説明されています。

## 実行条件

- Claude Codeではマーケットプレイスプラグインを導入して`/blockout:start`を実行する手順があります。Codex利用またはプラグインなしの場合はリポジトリをcloneし、`npm install`後に`node bin/canvas.mjs up`を実行してブラウザーで開く手順がREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codex等で使う場合、README記載の手順は `git clone https://github.com/shrimbly/blockout && cd blockout`、`npm install`、`node bin/canvas.mjs up` の順です。その後、フォルダー内でClaude CodeまたはCodexを起動し、作りたいシーンを指示します。Claude Codeプラグイン利用時は、マーケットプレイス追加・プラグイン導入後に`/blockout:start a lighthouse on a cliff, slow orbit`のように指示します。

## 変更履歴

- 2026-12-27: 初回登録
