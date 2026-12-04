---
name: "Gorden Super PPT Skills"
genre: "prompt-design"
url: "https://github.com/GordenSun/GordenSuperPPTSkills"
repo: "GordenSun/GordenSuperPPTSkills"
license: "unknown"
stars: 2339
language: "Python"
created: "2026-06-07"
updated: "2026-06-07"
forks: 197
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 19531
archived: false
flags: ["unverified"]
risk_notes: "README声称转换结果“完全可编辑”，并称转换一张图片约消耗Plus订阅5小时额度的10%；这些效果和额度数据未独立验证。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/AIExplorerTim/status/2120366417157697769"]
fetched_at: "2026-12-01T09:50:25.420576+00:00"
---

# Gorden Super PPT Skills

## 出来ること

- READMEによると、3つの独立したCodexスキルを提供します。GordenImagePPTGenはテーマや内容から各ページのPNGと画像型PPTXを生成し、GordenImage2PPTXは画像を背景・骨格・アイコン・テキストの層に分けて編集可能なPPTXに変換し、GordenSuperPPTSkillは前の2つを順に実行します。

## 目的・背景

- PPTの画像を生成し、それをPPTX内で背景・フレーム・アイコンや装飾・テキストとして配置する流れをREADMEで説明しています。変換後の編集可能性は作者の説明であり、独立した動作確認結果ではありません。

## 依存関係

- README記載のPython依存パッケージはpython-pptx、Pillow、NumPyです。画像生成バックエンドは実行時に解決され、READMEではCodexの組み込みimagegenを挙げています。

## 実行条件

- READMEではCodex専用と説明し、GPTの画像生成・視覚解析能力を使うとしています。GordenSuperPPTSkillは他の2スキルにも依存します。README記載の推奨はGPT 5.5、推論強度「中」です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内は、GitHubリポジトリをCodexに渡してスキルをインストールし、用途に応じてGordenImagePPTGenまたはGordenImage2PPTXを指定して依頼する手順です。依存パッケージは `pip3 install python-pptx pillow numpy` で導入するとしています。

## 変更履歴

- 2026-12-04: 初回登録
