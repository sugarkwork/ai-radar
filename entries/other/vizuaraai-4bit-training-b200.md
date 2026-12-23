---
name: "4-bit training, tested on one NVIDIA B200"
genre: "other"
url: "https://github.com/VizuaraAI/4bit-training-b200"
flags: ["unverified"]
risk_notes: "unverified：実用・再現性は独立確認していない。測定値は作者の報告。多くの条件は1 seedのみで、複数GPUは未検証。ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
repo: "VizuaraAI/4bit-training-b200"
stars: 5
forks: 0
open_issues: 0
size_kb: 57
language: "Python"
created: "2026-11-15"
updated: "2026-11-15"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2122843382825279969"]
fetched_at: "2026-12-23T10:10:57.679822+00:00"
---

# 4-bit training, tested on one NVIDIA B200

## 出来ること

- PyTorchからcuBLASLtのBF16・FP8・NVFP4行列積を呼び出し、4ビット順伝播と8ビット逆伝播を使う学習を試せる。作者はTinyStories上の学習時間・検証損失をresults/のJSONに記録している。

## 目的・背景

- Thinking Machines Labの4ビット学習手法を単一B200で試した実装。逆伝播はテンソル単位のFP8スケールを使い、元記事のMXFP8とは異なる。

## 依存関係

- READMEではModal、PyTorch、CUDAのnvcc、cuBLASLtを使用。ローカルではランチャーのみ動作する。

## 実行条件

- B200にアクセス可能なModalアカウントが必要。READMEの実験は単一GPU。ライセンス条件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の順に実行する。
```bash
pip install modal
python3 mo.py modal deploy train.py
python3 mo.py call prep
python3 mo.py modal deploy real.py
export FOURBIT_APP=fourbit-real
python3 mo.py call probe
python3 mo.py spawn train_real arm=nvfp4 d=4096 steps=2000 lr=0.0002
```

## 変更履歴

- 2026-12-23: 初回登録
