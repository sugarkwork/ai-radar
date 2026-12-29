---
name: "Weave-8B (Research Preview v0.1)"
genre: "other"
url: "https://huggingface.co/eltokh7/weave-8b-v0.1"
flags: ["unverified"]
risk_notes: "Hugging Faceの対象ページは取得できず、ファイル一覧を直接確認できなかった。公式READMEは約2.2秒をGPU 1基での200項目の全ペア判定として報告しているが、取得できた箇所ではGPU型番やニュース記事を使った測定条件は確認できない。日本語を含む入力テキストの対応言語は不明。"
model: "eltokh7/weave-8b-v0.1"
downloads: 0
likes: 17
created: "2026-12-28"
updated: "2026-12-28"
license: "cc-by-nc-4.0"
type: "model"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/rS_alonewolf/status/2137760529191997753"]
fetched_at: "2026-12-29T10:04:19Z"
---

# Weave-8B (Research Preview v0.1)

## 出来ること

- 複数のテキスト間の関係を行列として推定する8Bモデル。公式READMEは重複・グループ判定のsame、対応付けのlink、順位付けのorder、方向付き関係のedge、賛否関係のstanceを説明している。

## 目的・背景

- テキストを個別の組み合わせごとに判定する代わりに、集合全体の関係をまとめて扱う設計。公式資料は短い項目約200件または長文約7件を目安としている。200項目の19,900組をGPU 1基で約2.2秒とする数値は作者側の報告であり、独立実測ではない。

## 収録ファイル

- 公式モデルカードによると、単体で利用できるBF16統合済み重みは約14.2 GiB。推論時にPEFTは不要と説明されている。モデルのライセンスはCC BY-NC 4.0で、非商用条件がある。

## 実行条件

- 公式READMEはNVIDIA GPUならVRAM 24 GB以上、Apple Silicon Macならユニファイドメモリ32 GB以上を案内している。プロジェクト設定はPython 3.10以上とPyTorchなどの依存関係を指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順ではGitHubリポジトリからパッケージを導入し、PythonでWeave.from_pretrainedに対象モデルIDを指定して読み込む。テキスト群と判定基準またはラベル付き例を渡し、sameなどの操作を選択する。fastは1回、deepは2回の推論を行うと説明されている。

## 変更履歴

- 2026-12-29: 初回登録
