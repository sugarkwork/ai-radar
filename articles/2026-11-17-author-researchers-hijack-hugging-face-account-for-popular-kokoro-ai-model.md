---
name: "Researchers hijack Hugging Face account for popular Kokoro AI model"
genre: "article"
url: "https://www.bleepingcomputer.com/news/security/researchers-hijack-hugging-face-account-for-popular-kokoro-ai-model/"
published: "2026-11-17"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/sgegaed/status/2123360489539289166"]
fetched_at: "2026-12-25T01:16:24.067348+00:00"
---

# Researchers hijack Hugging Face account for popular Kokoro AI model

## テーマ

- Kokoro音声合成モデルのHugging Faceアカウントをめぐるサプライチェーンリスク。自動取得するモデルのリビジョン管理にも関係する。

## 著者の主張

- Bill Toulasの記事によると、研究者Alon Hertzらは公開DONATE.mdに記載されたドメインを登録し、パスワードリセットでアカウントを取得した。研究者は重みを変更して入力文と異なる音声を出す試験を行い、改変した重みはローカルでのみ試験したと述べている。

## 裏取り・注意点

- Hugging Face公式文書では、既定でmainから取得し、revisionに完全なコミットハッシュを指定できる。検証済みコミットを固定すれば、その後のブランチ更新による差し替えを避けられる。固定先自体の安全性は別途確認が必要。記事は改変試験の結果を研究者の報告として伝えており、独立実測は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- BleepingComputer（Bill Toulas、2026-11-17）https://www.bleepingcomputer.com/news/security/researchers-hijack-hugging-face-account-for-popular-kokoro-ai-model/ ／ 研究者本人の記事 https://medium.com/@alonhertz1/one-click-from-180-million-downloads-taking-over-the-hugging-face-account-behind-an-ai-model-ac61c16305b7 ／ Hugging Face公式取得ガイド https://huggingface.co/docs/huggingface_hub/en/guides/download

## 変更履歴

- 2026-12-25: 初回登録
