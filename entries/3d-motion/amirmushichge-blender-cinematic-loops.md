---
name: "Blender Cinematic Loops"
genre: "3d-motion"
url: "https://github.com/amirmushichge/blender-cinematic-loops"
repo: "amirmushichge/blender-cinematic-loops"
license: "unknown"
stars: 108
language: "Python"
created: "2026-12-12"
updated: "2026-12-12"
forks: 13
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 7184
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順・機能は独立した実機検証をしていない。レンダリング時間とメモリ使用量はシーンおよびハードウェアに依存する。リポジトリのライセンスはAPI上unknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/0xluffy_eth/status/2136026846332608801"]
fetched_at: "2026-12-24T19:17:37.977587+00:00"
---

# Blender Cinematic Loops

## 出来ること

- CodexからBlenderのショット演出、シームレスなループ制作、制作過程の提示を支援するスキル。READMEは、タイミング、シルエット、カメラ移動、接地、ループ境界の演出資料、Cyclesの実行例、カメラリグ、再開可能なレンダリング、動画検査、深度を考慮したトラッキング、仕上げと納品確認を案内している。

## 目的・背景

- Blenderでの映像制作を、演出からレンダリング、仕上げまで一貫して進めるためのCodexスキル。README掲載の映像はワークフローの例であり、別のキネティック彫刻の作例とは別に、車のシーン、元モデル、サウンドトラックは配布物に含まれないと説明されている。

## 依存関係

- READMEの例ではBlender 5.2、Python 3、FFmpegおよびffprobeを使用する。Blenderアドオンは不要と記載されている。

## 実行条件

- PowerShellコマンドを使用する。手動セットアップではスキルZIPをプロジェクトの`.agents/skills/`へ展開し、スクリプトと参照資料を同じフォルダに保持して新しいプロジェクトセッションを開始するよう案内している。レンダリング時間とメモリ使用量はシーンとハードウェアに依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのセットアッププロンプトをCodexに渡し、Blender、Python 3、FFmpeg、ffprobeの有無を確認する。必要なものをインストールする前に不足項目を知らせるよう指示する。その後、作りたいショットを依頼し、最終レンダリング前に低解像度のモーションテストを確認する手順例がある。

## 変更履歴

- 2026-12-24: 初回登録
