---
name: "oil-cover"
genre: "coding-agent"
url: "https://github.com/oil-oil/oil-cover"
repo: "oil-oil/oil-cover"
license: "unknown"
stars: 364
language: "Python"
created: "2026-06-25"
updated: "2026-12-11"
forks: 43
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 7
size_kb: 6694
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明と手順に基づく登録です。生成品質や実用性は独立検証していません。スクリプトモードはZenMuxアカウントとAPIキーが必要で、候補フレーム・字幕・プロンプトを設定済みサービスへ送信するとREADMEに記載されています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/SenorEmperor/status/2130584479031042240"]
fetched_at: "2026-12-29T02:54:36.577973+00:00"
---

# oil-cover

## 出来ること

- 動画や画像から、タイトルを含むカバー画像を作成するSkillです。READMEによると、動画の候補フレームをローカルで選別してから多モーダルモデルで選び、動画全体はアップロードしません。標準では3:4、4:3、16:9の画角を生成し、画角を指定して実行することもできます。スクリプトモードとAgent自主実行モードがあります。

## 目的・背景

- 実際の画面内容を使い、明瞭なタイトルとすっきりした構図を備えた動画カバーを作成することを目指すとREADMEに記載されています。生成品質や効果は独立検証していません。

## 依存関係

- スクリプトモードはPython 3.9以上、動画抽出用ffmpeg、ZenMuxアカウントとAPIキーが必要です。Agent自主実行モードは画像生成ツールを備えたAgentが必要で、ZenMuxキーは不要とREADMEに記載されています。

## 実行条件

- 対応するSkillインストーラーで `npx skills add oil-oil/oil-cover` を実行して導入します。スクリプトモードでは動画または画像のパスとタイトルを指定して `scripts/generate_oil_cover.py` を実行します。ZenMuxキーは環境変数または設定ファイルから読み込めます。Agent自主実行モードでは `references/agent-native-flow.md` の手順に従います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add oil-oil/oil-cover` で導入します。
2. スクリプトモードはZenMuxキーを設定し、`python3 "<Skill絶対ディレクトリ>/scripts/generate_oil_cover.py" --video "<動画パス>" --title "<タイトル>"` を実行します。画像入力では `--image` を使います。
3. Agent自主実行モードは画像生成ツールを備えたAgentでSkillを使い、READMEが案内する `references/agent-native-flow.md` のSOPに従います。

## 変更履歴

- 2026-12-29: 初回登録
