---
name: "重い腰を上げてAIを勉強する - LocalLLMを立ち上げてSKILL.mdを作らせる"
genre: "article"
url: "https://zenn.dev/fujishu/articles/331aae2596d568"
published: "2026-12-28"
flags: []
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2137849093015879973"]
fetched_at: "2026-12-29T12:47:52.953780+00:00"
---

# 重い腰を上げてAIを勉強する - LocalLLMを立ち上げてSKILL.mdを作らせる

## テーマ

- Ollama、Open WebUI、Open TerminalをDocker Composeで組み合わせ、ローカルLLMでAgent Skillsを試すための環境構築記事。Taskfileを使い、共有スキルをClaude CodeとCodexのディレクトリからシンボリックリンクで参照する手順も紹介する。

## 著者の主張

- 著者はqwen3.5:4bで自作のskill-creatorを読み込ませてスキルを作成できたと報告している。また、8192のコンテキスト長ではファイル参照時に溢れやすく、32768への変更と機能の整理後に普通にチャットできるようになったという。Mermaid用スキルについては、Claude Codeとローカル環境の双方で試したと記している。

## 裏取り・注意点

- 記事にはCompose設定、Open WebUIからOpen Terminalへの接続、task setupとtask local-llm:upの手順がある。Composeの既定値はコンテキスト長16384、.envの例は32768で、後者にはFlash Attentionとq8_0キャッシュも指定されている。qwen3.5:9bは設定例の既定モデルであり、記事が試用を明記するのは4b。実用性・再現性は未確認で、必要な計算資源や結果は環境に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者の記事：https://zenn.dev/fujishu/articles/331aae2596d568
記事内で紹介されたリポジトリのREADME：https://github.com/fujitashuichi/learn-ai-prompts

## 変更履歴

- 2026-12-29: 初回登録
