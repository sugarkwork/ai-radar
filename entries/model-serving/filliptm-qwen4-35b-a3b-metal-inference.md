---
name: "Qwen4-35B-A3B Metal 4 Inference Engine"
genre: "model-serving"
url: "https://github.com/filliptm/qwen4-35b-a3b-metal-inference"
repo: "filliptm/qwen4-35b-a3b-metal-inference"
license: "unknown"
stars: 13
language: "Objective-C++"
created: "2026-12-12"
updated: "2026-12-12"
forks: 2
open_issues: 0
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 17
size_kb: 3353
archived: false
flags: ["unverified"]
risk_notes: "README掲載の速度・品質評価は作者側の報告で、独立検証は未確認。READMEにはMITバッジがある一方、取得済みリポジトリ情報のライセンス値はunknown。ライセンス本文は確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Machinedelusion/status/2131896882926612553"]
fetched_at: "2026-12-27T06:48:25.387165+00:00"
---

# Qwen4-35B-A3B Metal 4 Inference Engine

## 出来ること

- READMEでは、Apple Silicon上でQwen4-35B-A3Bを推論するC++20／Objective-C++／Metal 4.0 NAXエンジンを説明している。M1〜M4ではMetal 3.0へ自動フォールバックすると記載。MLXおよびllama.cppバックエンドも任意で利用できるとしている。

## 目的・背景

- Apple Silicon向けにMetal 4 NAXを使う推論エンジンとして公開されている。READMEはM5 Max上の速度や評価結果を掲載しているが、これらはREADME記載の作者側ベンチマーク報告。

## 依存関係

- READMEのビルド手順はXcode Command Line ToolsとCMakeを使用。混合Q3チェックポイント生成の任意手順ではrequirements.txtからPython依存関係をインストールする。モデル重みとDFlash 2 drafterは同梱されず、README記載のHugging Faceリポジトリから別途取得する手順。

## 実行条件

- README記載ではmacOS 15以降がMetal 3に必要で、M5以降のMetal 4.0 NAXにはmacOS 26以降が必要。対象ハードウェアはApple Silicon M1〜M5+。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに従い、`cmake -S metal4_engine -B metal4_engine/build -DCMAKE_BUILD_TYPE=Release`で構成し、`cmake --build metal4_engine/build -j --target qwen4-metal4 test_m4_moe_parity test_m4_moe_q3_parity test_m4_tree_verify`でビルドする。重み取得後、`python3 scripts/launch.py --engine metal4 --port 8089`で起動する。

## 変更履歴

- 2026-12-27: 初回登録
