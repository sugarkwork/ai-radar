---
name: "ORRERY"
genre: "agent-framework"
url: "https://github.com/gyroid-eth/orrery"
flags: ["unverified"]
risk_notes: "ライセンスは提供メタデータでは不明。添付READMEの取得範囲に許諾条件の記載はない。 GitHub APIでライセンスを確認できていません。"
repo: "gyroid-eth/orrery"
stars: 27
forks: 4
open_issues: 31
size_kb: 257808
language: "Python"
created: "2026-09-29"
updated: "2026-12-25"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/shutoito/status/2136296121651839004"]
fetched_at: "2026-12-25T04:12:42.718690+00:00"
---

# ORRERY

## 出来ること

- Claude Code、Codex、Gemini、DeepSeek、OpenCode Go、Local LLMなどを同じ画面で扱う。複数エージェントへの一斉送信、親子間の仕事の委任、Peer Mailによる別コンピューターとの連携、会話途中のモデル切替を提供するとREADMEに記載。Readerで応答を読み、スマホから付箋への回答や途中指示ができる。DictationとConverseによる音声操作にも対応すると説明されている。

## 目的・背景

- 異なるCLIとコンピューターに分散するエージェントをまとめて操作し、ORRERY Mailで仕事や結果を受け渡すためのデスクトップ環境。作者はコンピューター間の通信に相互TLSと証明書ピン留めを使用し、メールだけの接続も選べると説明している。

## 依存関係

- エージェントごとのCLIとtmuxを使用する。複数コンピューターの接続にはペアリングとプライベートネットワークを使用し、READMEではTailscaleを例示。Androidアプリの要件は元投稿によるとAndroid 12以上とTailscale。

## 実行条件

- READMEはMac・Windows・Linuxを対象としている。クラウド推論を利用する構成ではCLIとtmuxが動けばGPUは不要と作者は説明。Local LLMをGPU搭載機に置く構成も例示。作者はMac 2台とWindows 1台の全6方向でペアリングを実機確認したと報告している。

対応言語: Converseの科学者50人の合成音声について日本語と英語を話すとREADMEに記載。音声認識の対応言語一覧は添付範囲にない。（出典: https://github.com/gyroid-eth/orrery）
日本語対応: Converseの科学者50人の声の発話言語として日本語を明記。（出典: https://github.com/gyroid-eth/orrery）

## 最短手順

- 1. 利用するエージェントのCLIとtmuxを準備する。
2. 一斉送信は入力欄で @ を入力して宛先を選ぶか、Agents一覧の Select → Message を使う。
3. 会話を切り替える際は上部のモデル名からプロバイダーを選び、入力欄の Next で引き継ぐやり取りの件数を確認して送信する。
4. 複数PCで使う場合はコンピューターをペアリングする。Peer Mailでは宛先に Name@machine を指定する。READMEのインストール開始節は添付範囲に含まれていない。

## 変更履歴

- 2026-12-25: 初回登録
