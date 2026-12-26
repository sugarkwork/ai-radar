---
name: "Firing Order"
genre: "other"
url: "https://github.com/Meenic/firing-order"
repo: "Meenic/firing-order"
license: "MIT"
stars: 443
language: "C++"
created: "2026-12-23"
updated: "2026-12-25"
forks: 77
open_issues: 4
commits_30d: 34
commit_cadence: "daily"
commits_90d: 34
size_kb: 6059
archived: false
flags: ["unverified"]
risk_notes: "物理モデルは「信じられる音」を目指した簡略化で、工学的な精度を目的としていないとREADMEに記載。独立した動作確認はしていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/TiagerBao/status/2136780134724366454"]
fetched_at: "2026-12-26T12:07:50.985198+00:00"
---

# Firing Order

## 出来ること

- 端末上で複数種類のエンジンを操作し、燃焼、シリンダー圧力、排気管内の圧力波などをシミュレートして音を合成する。アクセル、ブレーキ、クラッチ、変速、マイク位置を操作でき、WAV録音やエンジン別の音声レンダリングにも対応。READMEではV8、V10、V12、ロータリー、航空機エンジンなどを例示している。

## 目的・背景

- 録音サンプルを再生する方式ではなく、C++でエンジン音をリアルタイム合成するプロジェクト。READMEによると、物理モデルは簡略化されており、工学的精度ではなく、もっともらしい音を目指している。

## 依存関係

- READMEは第三者ライブラリ不要と説明している。LinuxではALSA（libasound.so.2）が必要。ビルドにはCMakeまたは各OS向けのC++コンパイラを利用できる。

## 実行条件

- README記載の配布版要件は、Windows 64-bit Intel/AMD、macOS 11以降（Apple SiliconまたはIntel）、Linux x86-64（Ubuntu 22.04またはDebian 12以降）。端末ウィンドウは80×24以上。Linux/macOSではキー解放イベントを報告する端末が推奨され、READMEはkitty、Ghostty、footを例示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: ReleasesからOS向けファイルを取得して展開し、プログラムのフォルダーで端末を開いて `./firing-order` を実行する（WindowsのCommand Promptでは `firing-order`）。自動変速は `G`、アクセルは `W`。WAV書き出しは `R`、コマンドラインレンダリング例は `./firing-order --render 6 v10.wav 30`。

## 変更履歴

- 2026-12-26: 初回登録
