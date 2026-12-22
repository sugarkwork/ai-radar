---
name: "DawDreamer"
genre: "tts-audio"
url: "https://github.com/DBraun/DawDreamer"
repo: "DBraun/DawDreamer"
stars: 1392
forks: 105
open_issues: 50
size_kb: 509262
language: "C++"
created: "2020-08-03"
updated: "2026-11-01"
archived: false
license: "GPL-3.0"
commits_30d: 0
commits_90d: 4
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135089419841396938"]
fetched_at: "2026-12-22T00:15:07.314729+00:00"
---

# DawDreamer

## 出来ること

- Pythonから複数チャンネルの音声処理グラフを構成し、再生・レンダリングできます。READMEはFaustエフェクトやポリフォニック音源、VST音源・エフェクト、MIDI再生、時間伸縮、ピッチ変更、パラメータ自動化、複数プロセッサの同時レンダリングなどを挙げています。

## 目的・背景

- READMEでは、DawDreamerをPython向けのDAW機能を備えた音声処理フレームワークとして紹介しています。

## 依存関係

- READMEはJUCEを基盤とし、Pythonインターフェースにnanobindを使うと説明しています。ライセンス欄ではJUCE、nanobind、Libsamplerate、Rubber Band Library、Steinberg VST2/3、FAUSTの各ライセンス遵守にも言及しています。

## 実行条件

- README記載の要件は、64-bit Python 3.11〜3.14です。macOSは11.0以降でApple SiliconまたはIntel、Windowsはx86_64、Linuxはx86_64またはaarch64。インストール例は `pip install dawdreamer` です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`dawdreamer` と `scipy.io.wavfile` を読み込み、`daw.RenderEngine(44100, 512)` を作成します。FaustプロセッサにDSP文字列を設定し、`engine.load_graph` でグラフを読み込んでからパラメータを設定し、`engine.render(4., beats=True)` を実行します。`engine.get_audio()` で音声を取得し、`wavfile.write` でWAVとして保存します。READMEにはVST音源とエフェクトをグラフに接続してレンダリングする例もあります。JAX等とのLLVM初期化競合回避策として、READMEは `dawdreamer` をそれらより先にimportするよう案内しています。

## 変更履歴

- 2026-12-22: 初回登録
