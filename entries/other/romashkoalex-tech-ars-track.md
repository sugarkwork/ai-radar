---
name: "AR:S_Track"
genre: "other"
url: "https://github.com/romashkoalex-tech/ars-track"
repo: "romashkoalex-tech/ars-track"
license: "unknown"
stars: 10
language: "Python"
created: "2026-12-02"
updated: "2026-12-02"
forks: 1
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 11006
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは確認できない。SAM 3.1の重みにはMetaへのアクセスが必要とREADMEに記載されているが、利用条件の詳細はここでは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132702198119514623"]
fetched_at: "2026-12-26T10:59:17.503644+00:00"
---

# AR:S_Track

## 出来ること

- READMEによると、COLMAPによるカメラ解決、移動物体のマスク、カメラ姿勢の短い欠損の補完、フレームごとの再投影誤差確認、平面トラッキング、マット作成、3DGS/2DGS再構成、メッシュ再構成をノードグラフで扱う。OpenEXRにはRGB、A、Z、coverage、normals、3D positionsおよび任意のfeature channelsを出力でき、16-bit PNGマット、STMaps、カメラ、ジオメトリも出力できると記載されている。これらはREADMEの機能説明であり、独立した実機検証結果ではない。

## 目的・背景

- READMEでは、ショットの取り込み、カメラ解決、シーン再構成から、マット・ジオメトリ・レンダーパスの出力までを一つのノードグラフで行うローカルVFXアプリと説明している。

## 依存関係

- ソース実行時のSetup.ps1はPython 3.12、COLMAP、FFmpeg、利用可能な再構成バックエンドを含むローカル環境を準備するとREADMEに記載。スプラットバックエンドはgsplat（NVIDIA CUDA）、Spirula（Vulkan）、Brush（wgpu）。SAM 3.1はMetaのモデル重みへのアクセスが必要。

## 実行条件

- READMEに記載されたプレビュー版はWindows x64向け。リリースからsetup EXEと付属BINをすべて同じフォルダーに保存し、元のファイル名を保ってEXEを実行する。ソースからはWindows x64上でPowerShellからSetup.ps1を実行し、その後Start ARS_Track.cmdを起動する手順が記載されている。

対応言語: READMEは英語版ユーザーガイドを案内し、インターフェース設定でEnglishを選べると記載。ロシア語版ガイドも案内されているが、READMEだけではインターフェースの対応言語一覧は確定できない。（出典: https://github.com/romashkoalex-tech/ars-track）
日本語対応: READMEでは日本語インターフェースまたは日本語での入出力対応を確認できないため不明。（出典: https://github.com/romashkoalex-tech/ars-track）

## 最短手順

- Windows x64のプレビュー利用では、README記載のv2027リリースからsetup EXEとすべての付属BINを同じフォルダーに保存し、名前を変えずにEXEを実行する。ソースから使う場合は `powershell -NoProfile -ExecutionPolicy Bypass -File .\Setup.ps1` の後に `& '.\Start ARS_Track.cmd'` を実行する。起動後はFile → Import video…で動画を開き、グラフでTabを押してノードを追加し、ポートを接続してRun nodeを押す。

## 変更履歴

- 2026-12-26: 初回登録
