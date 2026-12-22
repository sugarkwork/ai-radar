---
name: "ChatTTS"
genre: "tts-audio"
url: "https://github.com/2noise/ChatTTS"
flags: ["unverified"]
risk_notes: "公開モデルはCC BY-NC 4.0で、READMEは教育・研究目的に限定し、商用利用を避けるよう明記している。コードのAGPLv3+とは利用条件が異なる。"
repo: "2noise/ChatTTS"
stars: 40071
forks: 4245
open_issues: 62
size_kb: 10772
language: "Python"
created: "2024-05-27"
updated: "2026-04-10"
archived: false
license: "AGPL-3.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134152748258275532"]
fetched_at: "2026-12-22T14:16:01.413122+00:00"
---

# ChatTTS

## 出来ること

- 対話向けのテキスト読み上げ。作者によると、複数話者、笑い、間、相づちなどを制御できる。文単位の設定や特殊トークンを使った語単位の制御例がある。

## 目的・背景

- LLMアシスタントなどの会話場面向けに設計された音声合成モデル。公式リポジトリはアルゴリズム基盤とサンプルを提供する。

## 依存関係

- READMEの基本利用例はChatTTS、torch、torchaudioを使用する。リポジトリからの導入ではrequirements.txtをインストールする。

## 実行条件

- READMEのConda例はPython 3.11を使用する。vLLMの任意導入はLinux限定。TransformerEngineとFlashAttention-2については作者が導入を推奨していない。公開モデルには非商用の利用条件がある。

対応言語: 音声合成について英語と中国語を掲載。（出典: https://github.com/2noise/ChatTTS）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのPyPI導入例に従い `pip install ChatTTS` を実行する。Pythonで `import ChatTTS`、`chat = ChatTTS.Chat()`、`chat.load(compile=False)`、`wavs = chat.infer(["Hello."])` の順に呼ぶ。保存方法はREADMEのBasic Usageにあるtorchaudio.saveの例を参照。リポジトリを取得した場合はプロジェクト直下から `python examples/web/webui.py` または `python examples/cmd/run.py "Your text 1." "Your text 2."` で起動できると記載されている。

## 変更履歴

- 2026-12-22: 初回登録
