---
name: "VRM Avatar Factory"
genre: "coding-agent"
url: "https://github.com/baitouwuya/vrm-avatar-factory-skill"
repo: "baitouwuya/vrm-avatar-factory-skill"
license: "unknown"
stars: 5
language: "Python"
created: "2026-11-27"
updated: "2026-12-02"
forks: 0
open_issues: 0
commits_30d: 28
commit_cadence: "daily"
commits_90d: 28
size_kb: 19627
archived: false
flags: ["unverified"]
risk_notes: "README内の実機成果・品質効果の主張は独立検証していない。Stage 4のWarudo録画はWindowsのみ。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/xueyu1125/status/2131732407040823400"]
fetched_at: "2026-12-27T11:17:51.271313+00:00"
---

# VRM Avatar Factory

## 出来ること

- READMEによると、既存VRMの衣装変更や2Dキャラクター立ち絵からのVRM 1.0制作を、AIコーディングエージェント向けの段階的な手順・スクリプトで支援する。記載された工程には、Tripoによるモジュール生成、Blenderでのフィット・ウェイト調整、SpringBone物理、MToonルック開発、Fresh-Import QAが含まれる。Warudoでの録画工程も案内されている。機能や成果の記述はリポジトリ作者による説明。

## 目的・背景

- VRM制作の工程、繰り返し適用する処理、失敗しやすい箇所の手順を、AIコーディングエージェント向けのスキルと工程別資料にまとめることを目的としている。READMEでは、既存のVRMを使うreoutfit経路と、VRoidから始めるfull_new経路を案内している。

## 依存関係

- README記載の必須要素は、Blender 4.2+ / 5.x、VRM Add-on for Blender、Python 3.11+（Pillow / NumPy）、Node.js 20+、tripo-cli、Tripo API Key。VRoid Studioとvrm-ctlは新規作成経路で任意、WarudoとFFmpeg / ffprobeはStage 4の録画で任意。WarudoはWindowsのみと記載。

## 実行条件

- READMEではWindows・macOS・Linuxを主要ツールの対応OSとして挙げ、完全な端から端までの体験にはWindows 10/11を推奨している。macOSではWarudoが動作しないためStage 4の実機録画はできないが、Stage 0–3のVRM出力は実行可能と説明。既存VRMの衣装変更ではVRoid Studioとvrm-ctlは不要。Blender、VRoid Studio、Warudoは自動ダウンロードされず、利用者自身で導入する。

対応言語: READMEには簡体字中国語、英語、日本語のREADME版へのリンクがある。これはREADMEの記述言語であり、エージェントが入力・出力に使える自然言語の対応範囲は確認できない。（出典: https://github.com/baitouwuya/vrm-avatar-factory-skill）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例は `npx skills add baitouwuya/vrm-avatar-factory-skill`。手動導入ではリポジトリの `skills/vrm-avatar-factory/` を各エージェントのスキルディレクトリへコピーまたはリンクする。環境確認は `python skills/vrm-avatar-factory/scripts/env_check.py`、既存VRM経路の依存導入ガイドは `python skills/vrm-avatar-factory/scripts/env_check.py --route reoutfit --bootstrap`。READMEはbootstrapが一部依存を静かにインストールすると説明しているため、実行前に内容と環境を確認すること。

## 変更履歴

- 2026-12-27: 初回登録
