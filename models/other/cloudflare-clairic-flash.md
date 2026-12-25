---
name: "Clairic Flash"
genre: "other"
url: "https://huggingface.co/Cloudflare/clairic-flash"
model: "Cloudflare/clairic-flash"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "ローカル版の画像・PDFは合計4枚／ページまで。Workers AI版の公式文書には別の上限が記載されているため、利用形態ごとの仕様を確認すること。日本語の対応範囲は公式モデルカードでは明示されていない。"
downloads: 2787
likes: 109
created: "2026-11-12"
updated: "2026-11-18"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/mapte_fireball/status/2123378162906357903"]
fetched_at: "2026-12-25T02:45:40Z"
---

# Clairic Flash

## 出来ること

- 文章・JSON・画像・PDFを入力し、指定したフィールドの型に沿って値を抽出できる。数値、日付、真偽値、リスト、オブジェクトなどに対応し、数値推定や予測系列の出力も扱う。公式カードによれば、抽出結果には信頼度やnull確率が付く。テキスト内で一意に一致する根拠には文字位置が付く。

## 目的・背景

- 請求書や領収書などの非構造化資料から、項目ごとに型を指定して情報を取り出す用途向けの9B系マルチモーダルモデル。Cloudflareは27B版と比較して軽量な選択肢として公開している。ベースモデルは公式カードによるとQwen3.5-9B。

## 収録ファイル

- モデル重みとconfig、型付き出力用のclair_head.safetensorsと設定、clairic_model.pyなどの読み込み・推論用モジュール、Tokenizer／Processor、requirements.txt、LICENSEを収録。ライセンスはApache-2.0。

## 実行条件

- 公式ローカル手順はPython 3.11以降、PyTorch、Transformers、xgrammarとrequirements.txt記載の依存パッケージを使用。公式コード例ではCUDAを指定する。ローカル入力は画像とPDFページを合わせて4まで、埋め込み入力は各4 MiB・合計8 MiBまで。リモートのメディアURLは受け付けない。必要VRAMの下限は公式カードに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードに従い依存パッケージを導入し、huggingface_hub.snapshot_downloadでCloudflare/clairic-flashを取得する。配布ディレクトリからload_release_modelでモデルとprocessorを読み込み、systemoneにstateとfieldsを渡す。例えば請求書の発行元をtext、合計をnumber、発行日をdateとして指定する。返却されたanswersのほか、truncatedや各回答の完全性を確認する。推定にはminとmax、予測にはさらにhorizonとintervalを指定する。

## 変更履歴

- 2026-12-25: 初回登録
