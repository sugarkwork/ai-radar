---
name: "jianying-editor-skill"
genre: "coding-agent"
url: "https://github.com/harveyzhang/jianying-editor-skill"
repo: "harveyzhang/jianying-editor-skill"
stars: 186
forks: 599
open_issues: 0
size_kb: 6564
language: "Python"
created: "2026-01-24"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/aloneyue1988/status/2135375895552815502"]
fetched_at: "2026-12-22T16:40:14.312448+00:00"
---

# jianying-editor-skill

## 出来ること

- READMEによると、自然言語の指示から剪映 / CapCutの編集可能な草稿工程を作成するAI Coding Agent向けSkill。複数トラックへの素材配置、Edge TTSのナレーションと字幕の整列、効果・トランジション・フィルター、キーフレーム、Web動效の録画取り込み、画面録画とクリック位置へのズーム、テンプレート複製、SRT字幕出力に対応すると説明されている。動画を完成品としてレンダリングする機能ではなく、最終レンダリングは剪映 / CapCutクライアントで行う。

## 目的・背景

- READMEは、編集可能な草稿工程をコードで組み立て、空のタイムラインからの素材配置や字幕合わせなどを支援する用途として説明している。投稿者は、粗編集や字幕合わせの手間を減らせると述べているが、効果の独立実測は確認していない。

## 依存関係

- READMEの導入手順はPython依存パッケージをrequirements.txtからインストールする方式。Web-to-Video録画にはPlaywrightとChromiumが必要。ffmpeg / ffprobeは未導入時にインストールを推奨すると記載されている。

## 実行条件

- README記載のPython対応範囲は3.10–3.12。WindowsとmacOSのデスクトップ版で明文草稿を生成できるとされ、WindowsのUI自動エクスポートは剪映5.9以下が対象。macOSはクライアントから手動でエクスポートする。macOS CapCutデスクトップ版対応は実験的。生成後にクライアントを再起動するか既存草稿を開閉して一覧を更新する手順が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順例（Codex / 汎用Agent Skills）: `git clone https://github.com/harveyzhang/jianying-editor-skill.git .agents/skills/jianying-editor` を実行し、Skillディレクトリで `pip install -r requirements.txt` を実行する。Web-to-Video録画を使う場合は `playwright install chromium` も実行する。仮想環境の利用が推奨されている。

## 変更履歴

- 2026-12-22: 初回登録
