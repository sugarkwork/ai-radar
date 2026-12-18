---
name: "OpenUSD"
genre: "3d-motion"
url: "https://github.com/PixarAnimationStudios/OpenUSD"
flags: ["unverified"]
risk_notes: "APIの測定値ではライセンスがunknown。利用条件は確認できていない。対応言語・日本語対応もREADMEに記載がなく不明。 GitHub APIでライセンスを確認できていません。"
repo: "PixarAnimationStudios/OpenUSD"
stars: 7734
forks: 1495
open_issues: 1008
size_kb: 316241
language: "C++"
created: "2016-05-06"
updated: "2026-12-16"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/0xclayo/status/2121916191987929594"]
fetched_at: "2026-12-18T18:14:02.717269+00:00"
---

# OpenUSD

## 出来ること

- 公式READMEによると、Universal Scene Description（USD）は、グラフィックスアプリ間で受け渡すための、時間サンプル付きシーン記述を作成・読み込み・ストリーミングするシステム。

## 目的・背景

- 公式READMEは、効率的でスケーラブルなシーン記述システムとして説明している。投稿にある「20 free repos」や「Opus 5.5」向けという説明は、このREADMEでは確認できない。

## 依存関係

- 基本ビルドの依存関係はC/C++コンパイラ、CMake、Intel TBB。README記載のデフォルトビルドにはOpenSubdivも必要。PythonバインディングにはPython、usdviewにはPythonバインディング、PySide6、PyOpenGLが必要。追加コンポーネントの依存関係はビルド時に無効化できる場合がある。

## 実行条件

- READMEではLinux、macOS、Windowsでビルド・テスト・サポートされると説明。iOS・visionOS向けライブラリやWebAssembly向けビルドも可能。Windowsはx64またはARM64で、ARM64ECは非対応。Windows ARM64ではPySideの不足によりusdviewは非対応。明示的にテストされたバージョンはVERSIONS.mdを参照するよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの基本手順：1) C++コンパイラとCMakeを用意する。Pythonバインディングやテスト、usdviewを使う場合は追加要件も確認する。2) `git clone https://github.com/PixarAnimationStudios/OpenUSD` で取得する。3) Linux・macOSでは `python OpenUSD/build_scripts/build_usd.py /path/to/my_usd_install_dir`、Windowsでは適切なVisual Studio Native Tools Command Promptから `python OpenUSD\build_scripts\build_usd.py "C:\path\to\my_usd_install_dir"` を実行する。READMEは、ソース取得先へのインストールは未テストとしている。ビルド後はスクリプトが示す環境変数を設定し、サンプルアセットでusdviewを起動する。

## 変更履歴

- 2026-12-18: 初回登録
