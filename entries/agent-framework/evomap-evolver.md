---
name: "Evolver"
genre: "agent-framework"
url: "https://github.com/EvoMap/evolver"
flags: ["unverified"]
risk_notes: "投稿にある「毎日の自律学習」「障害時の自己学習」「一定回数後のSkill自動生成」は、確認できたREADMEの手順・説明では確認できないため未確認。READMEはmainブランチをV1（1.94.x、メンテナンス凍結）とし、npmの既定インストールはV2（2.x）と説明している。記載コマンドや環境変数を使う場合は対象版に注意。"
repo: "EvoMap/evolver"
stars: 8732
forks: 851
open_issues: 41
size_kb: 186352
language: "JavaScript"
created: "2026-02-01"
updated: "2026-12-25"
archived: false
license: "GPL-3.0"
commits_30d: 6
commits_90d: 7
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/beautysheep1/status/2138078365261402342"]
fetched_at: "2026-12-31T20:48:45.929069+00:00"
---

# Evolver

## 出来ること

- 公式READMEによると、EvolverはGEPを使うAIエージェント向け自己進化エンジン。Gitリポジトリ内のmemoryログなどを走査し、組み込みのGene/Capsuleから候補を選び、GEPプロンプトを出力する。実行結果をEvolutionEventとしてmemoryに記録する手順も示されている。これらはREADMEの説明であり、独立した実機検証結果ではない。

## 目的・背景

- READMEは、場当たり的なプロンプト調整を、監査可能で再利用できる進化アセットにすることを目的として説明している。README内の研究紹介では、Gene表現とSkillパッケージの比較結果も主張されているが、その評価値はREADMEによる紹介であり、ここでは独立に検証していない。

## 依存関係

- README記載のV1はNode.js 22.12以上とGitが必要。npmの既定V2はNode.js ^22.13.0 または >=23.4.0 が必要とされる。Git初期化済みのディレクトリで実行する。

## 実行条件

- README記載のCLI手順では、npmでインストールし、Gitリポジトリ内で実行する。単回実行、レビュー実行、連続ループの例がある。V1のmainブランチとnpm既定V2ではコマンド体系が異なるため、READMEの版注記を確認する。READMEは、ネットワーク接続なしでも動作し、Hub接続は共有などのネットワーク機能向けと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのV1向け手順: Node.jsとGitを用意し、Gitリポジトリ内で `npm install -g @evomap/evolver@^1.94.0` を実行。続けて `evolver --help` でCLIを確認し、プロジェクトディレクトリで `evolver` を実行する。READMEは、memoryログの走査、Gene/Capsuleの選択、GEPプロンプト出力、EvolutionEventの記録を成功時の流れとして説明している。

## 変更履歴

- 2026-12-31: 初回登録
