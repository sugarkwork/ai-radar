---
name: "kukkiri"
genre: "video-gen"
url: "https://github.com/treehog2/kukkiri"
repo: "treehog2/kukkiri"
license: "GPL-3.0"
stars: 1243
language: "Python"
created: "2026-10-03"
updated: "2026-12-25"
forks: 103
open_issues: 30
commits_30d: 37
commit_cadence: "daily"
commits_90d: 63
size_kb: 28755
archived: false
flags: ["unverified"]
risk_notes: "READMEではベータ版とされている。復元画面はモザイクで失われた情報の回収ではなく、AIによる生成結果。READMEの入力文が途中で切れているため、末尾の制限事項は確認できていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/bkdgiffug/status/2136930048385196205"]
fetched_at: "2026-12-27T04:27:34.415697+00:00"
---

# kukkiri

## 出来ること

- 動画の各フレームからモザイク領域を検出し、シーン内で追跡して、AI生成画面で置き換えた動画を書き出す。出力には元動画の音声を含める。複数動画やフォルダの連続処理、NVIDIA GPUでの中断後の再開、ComfyUIノードも案内されている。モザイクを追加する機能もある。

## 目的・背景

- モザイクで隠された領域をAI生成画面で補うツール。READMEはベータ版と明記し、生成結果は元の情報を取り戻したものではない点に注意が必要。

## 依存関係

- README記載の主な要件は、対応GPUとドライバー、pip利用時のPython 3.10以上とPATH上のffmpeg。Windowsインストーラーにはffmpeg等が含まれる。LinuxのDocker手順ではNVIDIA Container Toolkitとドライバー580以上を指定。対応GPUの詳細やモデルごとのメモリ要件はREADMEを参照。

## 実行条件

- READMEではNVIDIA GTX 16シリーズ／RTX 20シリーズ以降（compute capability 7.5以上、ドライバー580以上）、一部AMD GPU、または実験的なApple Silicon Macを案内。Windowsはインストーラー、Linuxはinstall.shまたはDocker、MacはPython環境から導入する手順がある。モデルの初回利用時に重みをダウンロードする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linuxでは `git clone https://github.com/treehog2/kukkiri && cd kukkiri` の後に `./install.sh`。基本実行例は `kukkiri restore input.mp4 -o restored.mp4`。モデル指定は `--model kiyo-ltx-v1.2`、複数動画・フォルダは `kukkiri restore movies/ extra.mkv -o restored/`。READMEによるとNVIDIA GPUでは15分以上の動画を分割処理し、中断後は同じコマンドを再実行すると最後に完了した部分から続行する。

## 変更履歴

- 2026-12-27: 初回登録
