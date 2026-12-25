---
name: "Brainmu Tokenizer (Brainmu0)"
genre: "other"
url: "https://github.com/BAAI-Brain-Inspired-Group/Brainmu0"
repo: "BAAI-Brain-Inspired-Group/Brainmu0"
license: "Apache-2.0"
stars: 24
language: "Jupyter Notebook"
created: "2026-05-20"
updated: "2026-08-17"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4293
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は人類・マカク・マウスを対象に挙げ、病院のfMRIなども例示している。対象リポジトリのREADMEは公開チェックポイントをマウス記録専用と明記し、対象モダリティとしてEEG/EMG、2光子カルシウム記録、Neuropixelsスパイク数を列挙している。READMEにMCPの記載がないことは、明示的な反証として扱っていない。 公開チェックポイントはマウス記録のみで学習されたとREADMEに記載。人間・サルなど他種や、READMEに列挙されていない記録技術への適用には独立検証が必要。チェックポイントはゲート付きで、Hugging Faceでアクセス申請と認証が必要。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/happy20250912/status/2136458352704000153"]
fetched_at: "2026-12-25T17:06:54.486960+00:00"
---

# Brainmu Tokenizer (Brainmu0)

## 出来ること

- マウスのEEG/EMG、2光子カルシウムΔF/Fまたはデコンボリューション済みイベント、ビン化したNeuropixelsスパイク数から離散トークンを抽出する。量子化または連続トークン特徴の取得、凍結特徴を使った小規模な分類・回帰ヘッドの学習、トークンからの信号再構成にも対応するとREADMEに記載されている。

## 目的・背景

- 異なるマウス神経記録を共通のマルチコードブック形式へ写像するトークナイザー。READMEでは、異なる装置・モダリティ・サンプリングレート間でデータを保管、索引付け、移動するための形式として説明している。

## 依存関係

- READMEのインストール例はローカルチェックアウトからの `pip install -e .`。公開データのデモとノートブックには `pip install -e '.[data,notebook]'` を案内。クイックスタート例ではPyTorchを使用する。

## 実行条件

- Python 3.10〜3.12対応。GPU推奨で、CPU推論も可能だが大幅に遅いとREADMEに記載。初回の `from_pretrained` 呼び出しはHugging Faceから約1.48 GBのBF16チェックポイントを取得する。モデルページはゲート付きで、アクセス申請後、認証済みセッションまたはHF_TOKENが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`torch` と `UniTok` を読み込み、`UniTok.from_pretrained("baai-brain/brainmu-tokenizer").eval().to(device)` でモデルを用意する。入力を `(batch, channels, time)` の浮動小数点テンソルとして `model.encode(x, modality="eeg")` に渡し、得た `indices`、`token_mask`、`grid_shape` を `model.decode(...)` に渡して再構成する。データ前処理では、ウィンドウ分割前に記録全体の各チャネルを正規化する例が示されている。

## 変更履歴

- 2026-12-25: 初回登録
