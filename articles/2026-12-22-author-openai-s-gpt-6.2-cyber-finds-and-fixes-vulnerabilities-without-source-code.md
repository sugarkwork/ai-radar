---
name: "OpenAI’s GPT-6.2 Cyber finds and fixes vulnerabilities without source code"
genre: "article"
url: "https://www.helpnetsecurity.com/2026/12/22/openai-gpt-6-2-cyber/"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "ベンチマーク値、脆弱性の発見例、実機でのパッチ検証はOpenAIの発表に基づく報告で、独立した再現・実測は確認していない。記事はニュース解説であり、再現可能な一連の操作手順や対象機器の詳細は掲載していない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/tetumemo/status/2135556017324966177"]
fetched_at: "2026-12-23T04:34:39.667592+00:00"
---

# OpenAI’s GPT-6.2 Cyber finds and fixes vulnerabilities without source code

## テーマ

- GPT-6.2 Cyberによる脆弱性発見、コンパイル済みソフトウェアやファームウェアのバイナリ解析・パッチ、修正の検証、および限定提供の概要。

## 著者の主張

- Help Net Securityの記事は、OpenAIの評価として、ExploitBench PlusでGPT-6.2 Cyberが82.7%、Gemini Titaniumが63.5%、Mythos 5.2が36.5%だったと紹介する。また、ソースコードなしでバイナリを解析・修正でき、ルーターファームウェアへのパッチを実機で検証した事例や、脅威モデルと研究目的の説明から脆弱性・修正案を導いた事例を報じている。これらはOpenAIの報告内容として記載する。

## 裏取り・注意点

- OpenAIの発表は、ExploitBench PlusがChrome rendererで既知の脆弱性を用いた任意コード実行を評価すること、バイナリやファームウェアの解析・修正、実機またはエミュレーターでの検証例を説明している。記事のベンチマーク値や事例の独立再現は確認していない。記事自体には、環境・対象機器を含む再現手順はない。GPT-6.2 Cyberは選別されたDaybreak Red利用者向けとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://www.helpnetsecurity.com/2026/12/22/openai-gpt-6-2-cyber/
OpenAI発表: https://openai.com/index/introducing-gpt-6-2-cyber/

## 変更履歴

- 2026-12-23: 初回登録
