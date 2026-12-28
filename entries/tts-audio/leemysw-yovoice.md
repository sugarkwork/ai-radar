---
name: "YoVoice"
genre: "tts-audio"
url: "https://github.com/leemysw/yovoice"
repo: "leemysw/yovoice"
license: "Apache-2.0"
stars: 2663
language: "TypeScript"
created: "2026-09-15"
updated: "2026-12-28"
forks: 227
open_issues: 6
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 31288
archived: false
flags: ["unverified"]
risk_notes: "READMEは100%ローカル実行、クラウドAPI不使用などをうたっているが、ここでは実機検証していない。利用可能な自然言語入力は機能やモデルごとに異なる可能性があり、READMEの12言語表記はUI言語の対応を示す。モデル別の言語対応条件はREADME抜粋だけでは確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/achxvi/status/2137571782639099968"]
fetched_at: "2026-12-28T17:18:33.480431+00:00"
---

# YoVoice

## 出来ること

- READMEによると、音声合成、参照音声による音声クローニング、音声デザイン、感情・話し方の調整、台詞単位の動画・字幕吹き替え、音声認識と字幕書き出し、楽曲・インスト生成、ステム分離、MIDI化、General MIDIによるスコア再生と書き出しに対応する。CLIとAgent Skill、CursorおよびClaude Code向けのMCPサーバーも案内されている。

## 目的・背景

- READMEは、macOS・Windows・Linux上で動くローカル優先の音声・音楽制作スタジオとして紹介し、ローカルGPU/CPUでの実行とクラウドAPI呼び出しなしを説明している。これらはREADME上の説明で、独立した実測結果ではない。

## 依存関係

- READMEは音声処理基盤としてaudio.cpp v0.9.9を挙げ、Windows向けにCUDA 12.4/13.3ランタイムを同梱する構成とmacOSのMetal対応を説明している。モデルはアプリ内またはCLIでダウンロードするとある。モデルごとの追加要件はREADME抜粋だけでは確認できない。

## 実行条件

- README記載の配布対象はmacOS 14以降（Apple Silicon）、Windows 10/11（x64）、Linux（x64）。LinuxのdebはDebian/Ubuntu向け。Windowsには通常版とNVIDIA GPU向けCUDA 12.4/13.3版があり、CUDA 13.3版は新しいドライバーが必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、GitHub Releasesまたは公式サイトからOSに合うパッケージを選び、macOSはDMGを開いてApplicationsへ移動、Windowsはセットアップ実行ファイルを起動、Debian/Ubuntuはdebをaptでインストールする。Linuxのtar.gz版は展開後にinstall.shを実行する。CLIとAgent Skillの詳細はREADMEがリンクするdocs/cli.mdを参照。

## 変更履歴

- 2026-12-28: 初回登録
