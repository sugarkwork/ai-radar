---
name: "Fluid Speech Pro for Glade"
genre: "tts-audio"
url: "https://huggingface.co/coder543/fluid-speech-pro-glade"
model: "coder543/fluid-speech-pro-glade"
license: "cc-by-4.0"
downloads: 118
likes: 1
created: "2026-11-15"
updated: "2026-11-15"
flags: ["unverified"]
risk_notes: "README記載の性能・精度は配布者による報告で、独立した再測定は未確認。多言語の広範な精度評価ではないとREADMEにも記載がある。対応言語として列挙された25言語に日本語は含まれないが、日本語の非対応を明示する記述は確認できない。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ai_hakase_/status/2123040022672576928"]
fetched_at: "2026-12-24T05:26:11.327026+00:00"
---

# Fluid Speech Pro for Glade

## 出来ること

- Fluid Speech ProをApple Core AI向けに変換したGlade用の自動音声認識モデル。Cleanはフィラーや反復を除いた編集済み書き起こし、Verbatimはフィラーや反復を残した逐語書き起こしを行うと配布者が説明している。

## 目的・背景

- Fluid Speech ProをGladeで利用できる形式に変換した配布物。READMEによると、NVIDIA Parakeet TDT 0.6B v3とMoondream Parakeet Ultraを基盤とし、元チェックポイントの25言語に対応する。元モデルの公開者による承認を受けた変換ではないと記載されている。

## 収録ファイル

- `clean/`と`verbatim/`の各モデル一式（各806.4 MB）、LICENSE、NOTICE、README.mdを掲載。リポジトリ全体は1.61 GBと表示されている。

## 実行条件

- 物理Apple silicon端末上のGladeが必要で、README記載のOS条件はiOS 27またはmacOS 27。入力はモノラル16 kHz。Gladeがファイル読み込み、チャンク分割、バッチ処理、結果順序の管理、後処理を担う。

対応言語: 配布者が元チェックポイント由来として列挙する25言語: 英語、ブルガリア語、クロアチア語、チェコ語、デンマーク語、オランダ語、エストニア語、フィンランド語、フランス語、ドイツ語、ギリシャ語、ハンガリー語、イタリア語、ラトビア語、リトアニア語、マルタ語、ポーランド語、ポルトガル語、ルーマニア語、スロバキア語、スロベニア語、スペイン語、スウェーデン語、ロシア語、ウクライナ語。日本語は一覧にないが、非対応との明示は確認できない。（出典: https://huggingface.co/coder543/fluid-speech-pro-glade/raw/main/README.md）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEのSwift例では`Glade`を読み込み、`ParakeetModelBundle(directory:)`でモデル一式を開き、`STTRecordingTranscriber(runtime:)`を作成して`transcribe(fileURL:)`を呼び出す。CleanまたはVerbatimのどちらか一方の完全なディレクトリを用意する。READMEには1,095.320125秒の音声を使った配布者の測定例もあるが、記載結果はその測定条件での報告であり、一般的な速度・精度の保証ではない。

## 変更履歴

- 2026-12-24: 初回登録
