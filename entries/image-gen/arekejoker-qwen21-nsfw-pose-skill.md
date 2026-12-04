---
name: "qwen21-nsfw-pose"
genre: "image-gen"
url: "https://github.com/Arekejoker/qwen21-nsfw-pose-skill"
repo: "Arekejoker/qwen21-nsfw-pose-skill"
license: "Apache-2.0"
stars: 4697
language: "Python"
created: "2026-10-13"
updated: "2026-10-26"
forks: 802
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 31
size_kb: 36986
archived: false
flags: ["unverified"]
risk_notes: "生成例の再現や性能の一部は作者・コミュニティの報告であり、独立検証ではない。Apple Siliconの速度・互換性は保守者未検証。NSFW LoRA、モデル、第三者素材には各配布元の利用条件が適用され、Apache-2.0の対象外。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Chenfacai0/status/2126671451218645404"]
fetched_at: "2026-11-28T18:30:27.881943+00:00"
---

# qwen21-nsfw-pose

## 出来ること

- ComfyUIとQwen-Image 2.1 int8を使う画像生成レシピ。READMEでは、テキストからの生成、既存画像の編集、3D人形の姿勢を参照した姿勢移行、VNCCS PoseStudioと136件の姿勢ライブラリからの姿勢指定という4経路を案内している。作者はCivitaiの作者サンプルを再現・検証したと記載しているが、これはREADME上の作者報告。

## 目的・背景

- Qwen-Image 2.1でNSFW・ポーズ画像を生成するための作者級プロンプト構成、LoRA、3D姿勢ライブラリ、VNCCSによる姿勢制御をまとめたレシピ。Claude Code、Codex、Cursor、OpenClawなどのエージェント技能としても、人が手動で使う手順としても説明されている。

## 依存関係

- ComfyUI、Qwen-Image 2.1 int8モデル一式、用途に応じたNSFW LoRAとVNCCS関連ノード・姿勢ライブラリを使用する。経路④はPlaywright/CDPで接続可能なデスクトップブラウザーも必要。READMEはモデル合計約16GB、ディスク約40GBを目安として挙げている。第三者のモデル、LoRA、姿勢素材はリポジトリのApache-2.0ライセンス対象外。

## 実行条件

- READMEの参考値では、最低構成はNVIDIA VRAM 12GBとRAM 32GB、推奨はVRAM 24GBとRAM 32–64GB。8GB VRAMではGGUF量子化版とオフロードを提案し、純CPU実行は非推奨。Linuxが最も簡単で、Windowsは基本スクリプトをネイティブ実行できるが全経路はWSL2推奨。Apple SiliconはM1以降向けの記述があるものの、保守者はMac実機で未検証と明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 依存物をREADME記載のinstall/setup.mdに従って用意し、まず `python3 scripts/doctor.py` でComfyUI接続、モデル・LoRA、VNCCSノード、姿勢ライブラリ、ブラウザーを確認する。全項目が揃ったらREADME掲載の `scripts/qwen_pose_test.py --mode t2i` コマンドに、提示されたプロンプト、seed、steps、CFG、sampler、scheduler、画像寸法、LoRAを指定して作者サンプルの再現を試す。READMEでは約5分と記載。

## 変更履歴

- 2026-12-04: 初回登録
