---
name: "chibi-runtime"
genre: "tts-audio"
url: "https://github.com/simulacra-inc/chibi-runtime"
repo: "simulacra-inc/chibi-runtime"
stars: 35
forks: 2
open_issues: 1
size_kb: 1101
language: "Rust"
created: "2026-11-24"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 22
commits_90d: 22
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/FumiShingai/status/2134625904349561077"]
fetched_at: "2026-12-20T23:51:11.931695+00:00"
---

# chibi-runtime

## 出来ること

- ブラウザやNode.jsでchibiの音声認識、音声合成、読み推定、言語モデルを実行できる。音声合成では標準のchibi-yomiに加え、GoogleのMecariや独自の読み推定器を指定できる。READMEの開発元測定では、Apple M5・Node.js 22の1,000文でMecariは30文字当たり3.1ms、182MB、chibi-yomiは8.2ms、77MB。音声合成時間は含まない。17,575文での音素一致率は92%と報告されているが、アクセントは比較されていない。

## 目的・背景

- Rust製のモデルをWebAssemblyとして配布し、推論をローカルで実行する。読み推定器を交換して速度とメモリ使用量を選択できる。モデル取得時にはネットワーク接続が必要。

## 依存関係

- npmパッケージとHugging Face上のモデル・辞書を使用する。Mecariは固定リビジョンの配布コピーからデモ用ビルドと29MBのモデルを取得する。独自配信ではbaseを指定できる。

## 実行条件

- ブラウザにはWebAssembly SIMDが必要。Node.js 22以降にも対応する。Mecariのビルドはnew Functionを使うため、CSPを設定する場合はunsafe-evalの許可が必要。応答性を保つためREADMEはWeb Workerでの実行を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npm install chibi-runtime を実行する。chibi-runtime/ttsからload、chibi-runtime/mecariからloadMecariをimportし、const speaker = await load("chibi-tts", { reader: await loadMecari() }); で読み推定器を指定する。speaker.speak("今日はいい天気ですね。", { voice: "mio" }) で音声データとサンプルレートを取得する。標準の読み推定器を使う場合はload("chibi-tts")を指定する。

## 変更履歴

- 2026-12-21: 初回登録
