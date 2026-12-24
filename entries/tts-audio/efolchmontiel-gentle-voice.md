---
name: "Gentle Voice"
genre: "tts-audio"
url: "https://github.com/efolchmontiel/gentle-voice"
repo: "efolchmontiel/gentle-voice"
stars: 7
forks: 2
open_issues: 0
size_kb: 2064
language: "TypeScript"
created: "2026-10-19"
updated: "2026-10-29"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 72
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2123310342616862854"]
fetched_at: "2026-12-24T22:27:15.152740+00:00"
---

# Gentle Voice

## 出来ること

- Piでマイク入力、音声認識、返答の読み上げを使う会話用パッケージです。会話、ディクテーション、読み上げ専用の3モードがREADMEに記載されています。

## 目的・背景

- 音声でPiと会話し、Piの返答を音声で聞くためのパッケージです。音声処理はローカルで行うとREADMEが説明しています。

## 依存関係

- Pi Coding Agentで単独利用できます。Gentle Shellは必須ではありません。Gentle Shell利用時は、プロフィールに`voice-ai`ロールとモデルを設定できます。

## 実行条件

- README記載の要件はNode.js 22.19以上。テスト済み音声経路はLinux x64とPipeWireで、WindowsとmacOSは非対応とされています。音声認識にはWhisper、会話モードの音声検出にはSileroとsherpa-onnx、読み上げには音声エンジンが使われます。

対応言語: README記載では音声入力・読み上げともスペイン語と英語。auto、es、enの選択肢があり、autoではWhisperが各ターンの言語を検出します。（出典: https://github.com/efolchmontiel/gentle-voice）
日本語対応: READMEに明記された音声入力・読み上げ対応はスペイン語と英語で、日本語対応の記載はありません。日本語対応の有無はREADMEから確認できません。（出典: https://github.com/efolchmontiel/gentle-voice）

## 最短手順

- Pi Coding Agentで`pi install npm:gentle-voice`を実行し、ホストを再起動します。初回起動で利用モードを選び、必要な音声コンポーネントを案内に従ってセットアップします。音声の開始は`Ctrl+Alt+Space`または`/gentle-voice converse on`です。

## 変更履歴

- 2026-12-24: 初回登録
