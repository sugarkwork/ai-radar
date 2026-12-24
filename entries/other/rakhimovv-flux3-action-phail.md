---
name: "FLUX 3 Action for PhAIL"
genre: "other"
url: "https://github.com/rakhimovv/flux3-action-phail"
repo: "rakhimovv/flux3-action-phail"
license: "Apache-2.0"
stars: 0
language: "Python"
created: "2026-12-20"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 364
archived: false
flags: ["unverified"]
risk_notes: "手順と性能・実行結果はREADMEの記述に基づく。独立した動作確認や再現性の確認はしていない。READMEは4フレーム比較について、MolmoSpacesでは+10.30ポイント、RoboLabでは−3.04ポイントと報告しており、効果は評価環境で異なる。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/OLDPANN/status/2135748140922028279"]
fetched_at: "2026-12-24T02:48:26.055864+00:00"
---

# FLUX 3 Action for PhAIL

## 出来ること

- READMEには、FLUX 3 Action DROIDポリシーが元モデルの8個の未来動画潜在表現のうち位置1、3、5、7の4個を予測し、応答ごとに32個のロボットコマンドを出力するとある。また、Linux上でのネイティブ起動、合成リクエストの確認、練習用シーンの評価、アブレーション比較の手順を掲載している。

## 目的・背景

- Team TがNebius × Positronic Physical AI Competitionに提出した微調整済みFLUX 3 Action DROIDポリシーのコード、チェックポイント書き出し物、再現用スクリプトを公開するリポジトリ。READMEは、シミュレーション評価と実機評価の結果が異なりうることを踏まえ、評価比較や再現手順を案内している。

## 依存関係

- README記載のLinuxネイティブ起動には、x86-64 Linux、CPython 3.12.16、GNU tar、crane、Hugging Face CLI、対応するNVIDIA GPU、ダウンロード済み重みなどが必要。重み・圧縮レイヤー・展開後ランタイム用に約50 GBの空き容量を挙げている。

## 実行条件

- READMEのネイティブ起動例はLinux向けで、サーバーをポート8000で起動し、別ターミナルから合成リクエストを確認する構成。READMEはH100での実行を記載し、別のネイティブRTX PRO 6000 Blackwell実行も報告している。これらの実行結果はREADME著者側の報告であり、独立検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで、README記載の手順に従いチェックポイントを取得してSHA-256を確認し、ネイティブサーバーを起動する。

```bash
hf download rusrakhimov/flux3-action-droid-phail --include 'ht-6300/*' --local-dir weights &&
  (cd weights/ht-6300 && sed -n 's| ht6300/| |p' ../../image/weights/SHA256SUMS | sha256sum --strict -c -) &&
  python3.12 image/run_native.py --work "$HOME/phail-runtime" --checkpoint "$PWD/weights/ht-6300"
```

サーバーがポート8000で待ち受けたら、別ターミナルで確認する。

```bash
python3.12 image/run_native.py --work "$HOME/phail-runtime" --check-request
```

READMEでは、チェックサム確認で3行の`OK`、リクエスト確認で`PASS: synthetic request returned 32 finite commands`が表示されるとしている。

## 変更履歴

- 2026-12-24: 初回登録
