---
name: "cinematic-skills"
genre: "coding-agent"
url: "https://github.com/AustinZ21/cinematic-skills"
repo: "AustinZ21/cinematic-skills"
license: "MIT"
stars: 555
language: "Python"
created: "2026-11-12"
updated: "2026-11-13"
forks: 88
open_issues: 4
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 2042
archived: false
flags: ["unverified"]
risk_notes: "still-to-filmはREADMEでv0.1・進化中とされ、ロードマップには他作品でのテストが予定として記載されている。READMEに記された対応ツールや機能は作者の説明であり、独立した動作確認はしていない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2129923891623510067"]
fetched_at: "2027-01-02T10:03:23.606688+00:00"
---

# cinematic-skills

## 出来ること

- READMEによると、shot-directorはショット計画・記述・レビュー用のカメラ移動語彙やテンプレートを提供し、still-to-filmは静止画から映像を作るパイプラインを扱う。READMEは後者の工程として4倍アップスケール、単眼深度推定、WebGL深度視差カメラ、フレーム内の動き、Blender CG挿入、仕上げ、QAを列挙している。これらはREADME上の機能説明で、独立検証済みではない。

## 目的・背景

- 作者は、縦型SF短編HOMEの制作で得たカメラ指示や静止画からの映像制作の知見を、次の制作で再利用できるよう2つのエージェントスキルにまとめたと説明している。READMEではHOMEをAIコーディングエージェント、HyperFrames、Blenderで制作したとしている。

## 依存関係

- READMEによると、still-to-filmのスクリプト実行にはPython 3.10以降、PyTorch、Transformers、OpenCV、FFmpeg、HyperFrames用Node.js 18以降が必要。BlenderとNVIDIA GPUは任意と記載されている。

## 実行条件

- READMEは、SKILL.mdと参照資料、通常のPython・JavaScript・シェルスクリプトで構成され、スキル対応エージェントまたは対象ファイルを読めるエージェントでの利用を説明している。still-to-filmの実行条件は依存関係を参照。READMEはmacOS/LinuxとWindows PowerShellの手動導入例を掲載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動導入例（Windows PowerShell）：`git clone https://github.com/AustinZ21/cinematic-skills.git` を実行し、`$HOME\.agents\skills` を作成して `cinematic-skills\skills\*` をそこへコピーする。エージェントが共通ディレクトリを認識しない場合は、README記載の各エージェント固有のskillsディレクトリへ配置する。

## 変更履歴

- 2027-01-02: 初回登録
