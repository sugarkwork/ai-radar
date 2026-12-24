---
name: "Claude Video"
genre: "video-gen"
url: "https://github.com/AgriciDaniel/claude-video"
repo: "AgriciDaniel/claude-video"
license: "MIT"
stars: 44
language: "Python"
created: "2026-03-31"
updated: "2026-04-06"
forks: 17
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1483
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/X1Kafadzhy/status/2123137414768042128"]
fetched_at: "2026-12-24T11:16:22.159747+00:00"
---

# Claude Video

## 出来ること

- READMEでは、Claude Codeから動画のトリミング・分割・結合・速度変更・クロップ・オーバーレイ・手ぶれ補正・トランジション、H.264/H.265/AV1/VP9/ProResへの変換、Whisperによる音声認識と字幕生成、FFprobeによる解析、Veo 3.xによる動画生成、Gemini・FLUX.2・Stable Diffusionによる画像生成を挙げている。また、ストック映像を使ったプロモ動画、縦型ショート動画化、音声処理、画質補正、各プラットフォーム向け書き出しも記載されている。これらはREADMEの機能説明であり、独立した動作検証結果ではない。

## 目的・背景

- 動画の編集、変換、字幕付け、解析、生成、プロモーション動画作成をターミナルから行う、Claude Code向けの動画制作スイートとして説明されている。

## 依存関係

- README記載の前提条件はFFmpeg 6.x以上とPython 3.10以上。Remotionのプロモーション動画パイプラインにはNode.js 18以上が必要で、NVIDIA GPUはNVENCによるハードウェアアクセラレーション用の任意条件。プロモーションパイプラインの設定例ではPixabay APIキーと、TTS用のGoogle AI APIキーも示されている。

## 実行条件

- Linux/macOSはリポジトリをcloneしてbash install.shを実行する手順。WindowsはPowerShellでclone後、skillsを%USERPROFILE%\.claude\skills\へ手動コピーする手順が示されている。起動例はclaudeを実行してから/videoコマンドを使う方法。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのLinux/macOS向け手順は、`git clone https://github.com/AgriciDaniel/claude-video.git`、`cd claude-video`、`bash install.sh`。Windowsではclone後にskillsを指定ディレクトリへ手動コピーする。

## 変更履歴

- 2026-12-24: 初回登録
