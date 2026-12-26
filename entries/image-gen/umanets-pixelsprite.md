---
name: "pixelsprite"
genre: "image-gen"
url: "https://github.com/umanets/pixelsprite"
repo: "umanets/pixelsprite"
license: "Apache-2.0"
stars: 54
language: "Jupyter Notebook"
created: "2026-11-15"
updated: "2026-11-16"
forks: 7
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 13
size_kb: 3890
archived: false
flags: ["unverified"]
risk_notes: "コードはApache-2.0。モデル重みは別ライセンスのCC BY-NC 4.0で、非商用に限定される。READMEにある生成時間や機能説明は作者の記載であり、独立した再現確認はしていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132717298746351729"]
fetched_at: "2026-12-26T11:00:19.371239+00:00"
---

# pixelsprite

## 出来ること

- テキストのキャプションから16×16、24×24、32×32のスプライトを生成し、PNGと拡大スプライトシートを出力する。PNGシルエットを色付けする機能もある。CLI、Python API、ローカルWeb UIを提供。

## 目的・背景

- ピクセル単位で画像を予測する39.1Mパラメータの自己回帰Transformerによるスプライト生成。READMEでは、学習データに少ない属性の組み合わせ、ポーズやサイズ表現、英語に対応語がないロシア語・ウクライナ語表現などを制限として挙げている。

## 依存関係

- README記載の導入要件はPython 3.10以上、PyTorch 2.4以上。初回実行時にモデル重み（157 MB）と多言語テキストエンコーダ（約470 MB）をダウンロードする。

## 実行条件

- GPUは任意で、CPUでも実行可能。ブラウザ版はWebGPUまたはCPUで動くとREADMEに記載。24×24は独立した学習サイズではなく、32×32キャンバス中央のウィンドウとして生成する。

対応言語: キャプション入力は英語、ロシア語、ウクライナ語。（出典: https://github.com/umanets/pixelsprite）
日本語対応: 日本語キャプションへの対応はREADMEに記載がなく不明。（出典: https://github.com/umanets/pixelsprite）

## 最短手順

- `pip install "git+https://github.com/umanets/pixelsprite"` の後、`pixelsprite "frost sword"` を実行。サイズ・枚数・seedは `--size`、`--n`、`--seed` で指定できる。シルエットを使う場合は `--mask-file flask.png` を追加する。

## 変更履歴

- 2026-12-26: 初回登録
