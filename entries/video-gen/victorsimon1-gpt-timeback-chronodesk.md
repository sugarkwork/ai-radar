---
name: "GPT TimeBack ChronoDesk"
genre: "video-gen"
url: "https://github.com/VictorSimon1/gpt-timeback-chronodesk"
repo: "VictorSimon1/gpt-timeback-chronodesk"
license: "MIT"
stars: 1
language: "Python"
created: "2026-12-27"
updated: "2026-12-27"
forks: 0
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 44909
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・手順は独立した実行検証を行っていない。Linux/Windowsでは中国語対応フォントの設定が必要。MITはコードに適用され、素材やブランド表示などはNOTICE.mdの別条件を確認する必要がある。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137484147266568330"]
fetched_at: "2026-12-28T15:16:58.618188+00:00"
---

# GPT TimeBack ChronoDesk

## 出来ること

- Markdownの表でチャット、AIの返信、ファイル、マウス・キーボード操作、配楽、効果音、台詞を秒単位のタイムラインにまとめ、デスクトップ劇の動画を生成する。画面はXP、Windows 7/10/11とChatGPT、Claude、Geminiの構成を設定でき、READMEでは出力を1280×720、30fps、SRT字幕付きとしている。Codex SkillとしてもPythonスクリプト単体でも利用できる。

## 目的・背景

- デスクトップ画面を舞台にした短編動画を、タイムラインと設定で構成・更新するためのプロジェクト。READMEの唯一のシリーズ例は第3話で、次話は未作成と記載されている。

## 依存関係

- README記載の実行要件はPython 3.11以上、FFmpeg（libx264、AACを含む）、ffprobe。依存パッケージはrequirements.txtからインストールする。LinuxまたはWindowsではCJK_FONTに中国語対応フォントファイルを指定し、必要に応じてFONT_INDEXで簡体字中国語のフォントを選ぶ。

## 実行条件

- リポジトリを取得して仮想環境を作成し、requirements.txtをインストール後、リポジトリ直下で `python scripts/series.py check examples/series/episodes/E003` と `python scripts/series.py render examples/series/episodes/E003` を実行する。READMEによると同梱の5件の事前生成台詞・効果音を使う例は、モデル、アカウント、APIキーなしで実行できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをクローンし、Python 3.11以上、FFmpeg、ffprobeを準備する。
2. `python -m pip install -r requirements.txt` を実行する。
3. `python scripts/series.py check examples/series/episodes/E003` で例を確認する。
4. `python scripts/series.py render examples/series/episodes/E003` でレンダリングする。
5. 新しいシリーズは `cp -R examples/series ../my-series` と `python scripts/series.py new ../my-series 4 "待定"` で作成し、劇本とaudio.jsonを編集してcheck、board、renderを実行する。

## 変更履歴

- 2026-12-28: 初回登録
