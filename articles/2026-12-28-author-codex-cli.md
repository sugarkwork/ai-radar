---
name: "Codex CLIで選択モデルと応答モデルの指紋判定が異なるとする投稿者の検証報告"
genre: "article"
url: "https://github.com/openai/codex/issues/71355"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "実際のサーバー側ルーティングは独立確認されていない。投稿者の報告ではDubiasの指紋判定で3ラウンドともGPT-5.6 Lunaが1位となったが、同投稿はこの判定をサーバーログではない統計的推定と説明している。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/rS_alonewolf/status/2138489071471350006"]
fetched_at: "2026-12-31T23:41:14.710815+00:00"
---

# Codex CLIで選択モデルと応答モデルの指紋判定が異なるとする投稿者の検証報告

## テーマ

- Codex CLIでGPT-6.3 Astraを選択した際の応答モデル識別に関する投稿者の検証報告。

## 著者の主張

- 投稿者はChatGPT Plus、Windows 11、Codex CLI 0.180.0-alpha.5.1で、Dubias（lmfpd、参照バンク90モデル）を3ラウンド実行したと報告。各ラウンドでGPT-5.6 Lunaが99.923%、99.989%、99.626%の信頼度で1位となり、セッションログのmodel値はGPT-6.3 Astraだったとしている。再現手順として `fpd --codex-cli-path <codex.exe> -m gpt-6.3-astra -e low -n 3 --no-codex-strict-config` を示し、各サンプルで新規プロセスと空の一時ディレクトリを使い、3ラウンド×3サンプルを実施したと記載。

## 裏取り・注意点

- issue本文は指紋判定について「a statistical closed-set verdict, not a server log」と明記している。したがって、この報告は投稿者の検出結果と手順の記録であり、OpenAIのサーバー側ルーティングを独立に確認した証拠ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- GitHub issue #71355（投稿者 fafddsfsfsf、2026-12-28公開）。環境、手順、検出結果および判定上の限界は同issue本文に記載。

## 変更履歴

- 2027-01-01: 初回登録
