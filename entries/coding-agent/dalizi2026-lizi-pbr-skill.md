---
name: "栗子老师的材质 Skill (lizi-pbr-skill)"
genre: "coding-agent"
url: "https://github.com/Dalizi2026/lizi-pbr-skill"
repo: "Dalizi2026/lizi-pbr-skill"
license: "unknown"
stars: 68
language: "Python"
created: "2026-12-10"
updated: "2026-12-23"
forks: 9
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 70772
archived: false
flags: ["unverified"]
risk_notes: "材質生成や写真分析などの効果はREADMEに記載された作者の説明。独立した実機検証は未確認。READMEはBlender 5.2.1での検証を記載し、他バージョンでは互換性確認を求めている。リポジトリの計測ライセンス欄はunknown。READMEではコード・ワークフロー・文書をCC BY-NC-SA 4.0、上流CC0素材は元のライセンスと説明している。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2133109891229425996"]
fetched_at: "2026-12-26T03:58:34.858745+00:00"
---

# 栗子老师的材质 Skill (lizi-pbr-skill)

## 出来ること

- READMEによると、Blenderで白模からの材質設定、参考画像に基づく材質調整、指定範囲の局所精修を行うAgent Skill。Cyclesの材質ノード、貼图、ライティングをBlender内で編集できる形で扱うとしている。内蔵リソースとして4枚の2K HDRIと25枚の表面ディテール貼图を記載。

## 目的・背景

- 一文の指示から、材質の選択や調整、テクスチャ尺度、ライティングを含むBlender作業を支援する目的。参考画像の分析や局所編集にも対応するとREADMEに記載されている。

## 依存関係

- README記載では、BlenderとCycles、およびSkillファイルを読み取れてBlenderのPythonをバックグラウンド実行するかBlender MCPに接続できるAI助手が必要。写真分析とPythonテストにはNumPyとPillowが必要。

## 実行条件

- READMEはBlender 5.2系列を推奨し、5.2.1で検証したと記載。他のバージョンではノードとスクリプトの互換性確認が必要。SkillsディレクトリにSkill一式を配置し、セッションを開き直して読み込みを確認する手順が示されている。追加のスキャン貼图の検索・取得にはネットワークが必要で、内蔵リソース、自前貼图、キャッシュ、プロシージャルノードはオフライン利用の選択肢として説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リポジトリからZIPを取得して展開し、`SKILL.md`が直下にあるフォルダを`lizi-pbr-skill`として助手のSkillsディレクトリに配置する。作業対象のモデルを開き、README掲載の例のように「`$lizi-pbr-skill`で現在のモデルに写実的な材質とライティングを設定し、先にプレビューを出す」と指示する。

## 変更履歴

- 2026-12-26: 初回登録
