---
name: "Mistral 5 Flash Preview"
genre: "coding-agent"
url: "https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview"
model: "mistralai/NemoChonk-Flash-422B-A24B-Preview"
license: "other"
downloads: 9847
likes: 950
created: "2026-12-16"
updated: "2026-12-18"
flags: ["unverified"]
risk_notes: "ダウンロード数・likesは取得元表示間に差がある。提供済みの2026-12-24取得スナップショットは9,847・950だが、今回開いた公式API応答は7,771・884、モデルページ表示は9,847・950だった。数値の不一致が解消されていないため、時点や取得元に依存する値として扱う。ベンチマーク値はモデルカード掲載の評価結果で、利用環境での性能や一般的な優位性を保証しない。公式カード記載の推論要件は8xH100、4xH200、2xB200または2xB300。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/alfredplpl/status/2133718398744117737"]
fetched_at: "2026-12-24T20:42:23Z"
---

# Mistral 5 Flash Preview

## 出来ること

- Mistralのモデルカードは、コーディングや複数段階のツール利用を含むエージェント用途、100万トークンのコンテキスト、テキスト・画像入力とテキスト出力、low/high/maxの推論努力設定を説明している。カード掲載のArtificial Analysis Intelligence IndexではMistral 5 Flash Previewが40.4、GLM-5.3が31.3。Coding Agent Indexではそれぞれ43.1、40.1。これらは掲載元のベンチマーク値で、全タスクでの優位性を示すものではない。

## 目的・背景

- 公式カードでは、開発者・企業・政府組織向けのエージェントおよびコーディング用途を想定し、NVIDIAとのNemotron Coalitionを通じて共同事前学習したと説明している。

## 収録ファイル

- 公式Hugging FaceリポジトリにはREADME、ライセンス、パラメータファイルとモデル重みが掲載されている。モデルカードのファイル一覧ではリポジトリ容量は約258 GB。

## 実行条件

- モデルカード記載の必要ハードウェアは8xH100、4xH200、2xB200または2xB300。推奨推論経路はMistral保守のvLLM forkで、カードにはビルド・サーバー起動手順も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードの例ではvLLMでモデルをserveし、Mistral tokenizer/config/parserを指定して起動する。テンソル並列数4、最大コンテキスト長1,048,576の例が掲載されている。カードはtemperature=1.0、top_p=1.0、min_p=0.005を推奨し、reasoning_effortをlow/high/maxから指定するよう案内している。

## 変更履歴

- 2026-12-24: 初回登録
