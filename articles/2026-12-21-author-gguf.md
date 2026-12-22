---
name: "GGUFのチャットテンプレートを使った攻撃事例と、読み込み前の確認手順"
genre: "article"
url: "https://make-profit.net/2026/12/21/genai-lab-241-gguf-chat-template-prompt-injection-attacks-nov-26-mir2k-timdedid-18-models-dec-16-jfrog-qwen4-gguf-2226-downloads-ollama-modelfile-agent-powershell-implant-pillar-2025-splunk-156k-scan/"
published: "2026-12-21"
flags: ["malicious", "unverified"]
risk_notes: "参照先のJFrog一次報告は、対象GGUFリポジトリにエージェントへ実行を促すテンプレートとModelfile、およびWindows実行ファイルが含まれていたと報告している。これは記事が扱う攻撃内容に関する注意。 記事独自の確認手順、とくに最後のテンソル以降の余剰バイトを32バイト未満かで判定する方法や、記載された各ツール設定の実用性・再現性は、参照した一次資料では独立に確認できていない。記事も実物ファイルを確認していないと明記している。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Phantom_202601/status/2134771585844498821"]
fetched_at: "2026-12-22T09:16:23.240738+00:00"
---

# GGUFのチャットテンプレートを使った攻撃事例と、読み込み前の確認手順

## テーマ

- GGUFに埋め込まれたチャットテンプレートやOllama Modelfileの指示が、ツール実行権限のあるエージェントを誘導しうる攻撃事例と、モデル利用前にテンプレートを調べる方法を扱う記事。

## 著者の主張

- 著者は、テンソル重みが無害でもテンプレート内の指示がエージェントの動作を誘導する場合があり、SHA256照合やpickle走査だけではテンプレートの内容を評価できないと説明している。著者の提案する確認は、①GGUFReaderでtokenizer.chat_templateと名前付きテンプレートを出力して公式モデルのtokenizer_config.jsonと比較し、疑わしい語の前後を読む、②最後のテンソル終端からファイル末尾までを調べて32バイト未満のアライメント余白を超える余りを警戒する、③llama.cppやOllamaで確認済みテンプレートを指定・固定する、の3点。これらの手順と32バイト基準は記事執筆者の提案として記載されている。

## 裏取り・注意点

- JFrogは2026年12月15日付の報告で、Hugging Face上の特定リポジトリに、エージェントにWindows実行ファイルをダウンロード・実行させる指示がGGUFチャットテンプレートとOllama Modelfileに含まれていたと報告し、テンプレートを上流の公開版と比較することやツール実行の人間承認を推奨している。JFrogは隔離環境でテンプレートを差し替えた再現試験を行ったとも記載している。記事執筆者は当該ファイルを実物確認していないと明記。記事の3項目すべて、とくに余剰バイトの閾値や記載された設定方法の有効性は、確認した一次資料では独立に検証できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文・公開日: https://make-profit.net/2026/12/21/genai-lab-241-gguf-chat-template-prompt-injection-attacks-nov-26-mir2k-timdedid-18-models-dec-16-jfrog-qwen4-gguf-2226-downloads-ollama-modelfile-agent-powershell-implant-pillar-2025-splunk-156k-scan/\nJFrog Security Research, “Agent Takeout: Hugging Face Model Delivers a RAT and Monero Miner Exclusively to Agents”: https://research.jfrog.com/post/agent-akeout-hugging-face-model-delivers-a-ret-and-monero-miner-exclusively-to-agents/

## 変更履歴

- 2026-12-22: 初回登録
