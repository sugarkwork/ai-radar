---
name: "Muse Video Replica Skill"
genre: "video-gen"
url: "https://github.com/Jasper1277/muse-video-replica"
repo: "Jasper1277/muse-video-replica"
license: "MIT"
stars: 205
language: "unknown"
created: "2026-12-13"
updated: "2026-12-13"
forks: 31
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 23
archived: false
flags: ["unverified"]
risk_notes: "READMEは、対応範囲を10秒前後の少人数動画などに限定し、長い複雑な群舞や大段の普通話口播などを対象外としている。Museの仕様値は変化し得るとREADME自身が述べており、利用前の再確認が必要。README記載の効果・境界・手順は独立実測していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/iskunzhenbai/status/2136542745884021135"]
fetched_at: "2026-12-27T07:18:34.156992+00:00"
---

# Muse Video Replica Skill

## 出来ること

- 参考短動画をffprobe/ffmpegで解析し、画角・長さ・フレームレート・カット点・音声トラックを確認したうえで、構図や座標、動きの指示を整理し、Meta Muse Video向けのI2VまたはT2Vプロンプト案、必要に応じて首帧生成用プロンプト、終検チェックリストを作る手順を提供する。READMEの説明によると、成片のずれに対して一部の区間だけを修正する指示例も含む。

## 目的・背景

- 動画を大規模言語モデルにそのまま渡した際の抽象的な要約を、カメラや物理の指示に置き換え、測定した秒数・座標・BPMをプロンプト作成に使うことを意図したskill。効果や再現性は独立確認していない。

## 依存関係

- 必須依存としてffmpeg/ffprobeを記載。yt-dlpはX/YouTubeから原動画を取得する場合の任意依存。READMEは抖音の動画について、Cookie確認によりコマンドラインから直接取得できず、手動でMP4保存するよう記載している。

## 実行条件

- Claude Code、Codex、またはSKILL.md対応Agentではskillディレクトリへ配置して使用する。READMEの想定用途は、原動画を手元に用意でき、ローカルでffmpegを実行できる場合の、10秒前後の少人数動画。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- skillディレクトリへリポジトリを配置し、原動画のパスを指定して「用 muse-video-replica 拆这条：/path/to/source.mp4」の形式で依頼する。生成結果を確認し、ずれがあれば原動画・生成動画・問題箇所を指定した定向返工指令を使う。README記載のコマンドや手順の実用性は独立確認していない。

## 変更履歴

- 2026-12-27: 初回登録
