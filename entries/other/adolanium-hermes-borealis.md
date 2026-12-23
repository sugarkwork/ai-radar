---
name: "Borealis"
genre: "other"
url: "https://github.com/Adolanium/hermes-borealis"
repo: "Adolanium/hermes-borealis"
stars: 64
forks: 8
open_issues: 0
size_kb: 4988
language: "JavaScript"
created: "2026-11-13"
updated: "2026-12-08"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 21
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2122902662765060205"]
fetched_at: "2026-12-23T13:12:03.723114+00:00"
---

# Borealis

## 出来ること

- Hermes Desktopの背景に動く点描風の風景を表示するテーマ。READMEによると、ダークモードでは山並み、湖面の反射、オーロラ、時計から算出した月相を描画する。ライトモードではピンクと青緑の二色刷り風になる。WebGLが使えない場合は配色のみ表示する。CLI/TUI向けには静止画を含む borealis-cli スキンもある。

## 目的・背景

- Hermes Desktopの外観を変更するコミュニティテーマ。作者によると、会話中は背景の濃度を下げ、文字の読みやすさを維持する。OSの動きを減らす設定にも対応する。

## 依存関係

- Desktop版はHermes Desktop 0.22.2以降が必要。動く風景の表示にはWebGLを使用する。READMEによると、画像・フォントの追加取得やネットワーク要求は不要。

## 実行条件

- Desktopの新旧両インターフェースに対応するとREADMEに記載。プラグインはインストール直後には無効。CLI/TUIのスキンとDesktopは選択中のスキンを共有するため、CLI側で切り替えるとDesktopの風景表示が消える場合がある。OS別の対応範囲は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Hermes Desktopで Hermes Market → Plugins を開く。旧画面では Capabilities → Plugins。
2. Install from Git に https://github.com/Adolanium/hermes-borealis を入力し、Review repository からインストールする。
3. Plugins一覧でBorealisを有効化する。
4. メッセージ欄に `/skin borealis` と入力する。
標準テーマへ戻すには `/skin nous`。削除はPlugins一覧または `hermes plugins remove hermes-borealis`。

## 変更履歴

- 2026-12-23: 初回登録
