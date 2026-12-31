---
name: "pi-listen"
genre: "coding-agent"
url: "https://github.com/codexstar69/pi-listen"
repo: "codexstar69/pi-listen"
license: "MIT"
language: "TypeScript"
created: "2026-03-12"
updated: "2026-10-27"
forks: 18
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 144305
archived: false
flags: ["unverified"]
risk_notes: "ローカルモデルの精度・速度評価、WER、Deepgramの無料クレジット利用期間はREADME記載の説明で、独立した測定や条件確認はありません。Deepgramの無料クレジットは期間限定の案内として記載されています。"
stars: 82
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138530750399955089"]
fetched_at: "2026-12-31T18:50:05.600683+00:00"
---

# pi-listen

## 出来ること

- Pi coding agent向けの押しながら話す音声入力拡張。READMEによると、Deepgram経由のクラウド文字起こしと、ローカル音声モデルによるオフライン文字起こしを選べます。SPACE長押し、またはCtrl+Shift+Vで録音し、文字起こし結果をエディターに入力します。READMEにはTTS機能や音声モデル設定画面も記載されています。

## 目的・背景

- READMEでは、Piへの入力を音声で行い、入力方法や文字起こしバックエンドを設定パネルから選べる拡張として紹介されています。クラウド方式は発話中のストリーミング、ローカル方式は録音終了後のバッチ処理と説明されています。

## 依存関係

- 音声キャプチャにはSoX、ffmpeg、Linuxのarecordを検出して利用するとREADMEにあります。Deepgramを使う場合はAPIキーが必要です。ローカル方式ではモデルを初回利用時にダウンロードすると記載されています。

## 実行条件

- Pi内で拡張を使います。README記載の音声キャプチャ対応環境はmacOS、Linux、Windows（SoXまたはffmpeg）、またはLinux（arecord）です。Deepgram方式はインターネット接続とAPIキーが必要。ローカル方式はモデルのダウンロード後はインターネット不要とされています。

対応言語: Deepgram方式はREADMEで56以上の言語と記載。ローカル方式はモデル依存で1〜57言語。個別例としてSenseVoice Smallは中国語、英語、日本語、韓国語、広東語に対応するとREADMEに記載。（出典: https://github.com/codexstar69/pi-listen）
日本語対応: READMEのモデル一覧ではSenseVoice Smallが日本語（ja）を含むと記載。これは当該ローカルモデルでの対応説明で、他のモデルへの対応を示すものではありません。（出典: https://github.com/codexstar69/pi-listen）

## 最短手順

- 通常のターミナルで `pi install npm:@codexstar/pi-listen` を実行して拡張を導入します。Pi内で `/voice-settings` を開き、DeepgramまたはLocalを選択します。Deepgram方式ではAPIキーを設定し、Local方式ではモデルを選択します。録音はSPACEを1.2秒以上押して行い、離すと確定します。

## 変更履歴

- 2026-12-31: 初回登録
