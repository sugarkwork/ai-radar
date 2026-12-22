---
name: "Vane GPT Image Skills"
genre: "image-gen"
url: "https://github.com/VaneAi888/vane-gpt-image-skills"
repo: "VaneAi888/vane-gpt-image-skills"
license: "MIT"
stars: 2591
language: "Python"
created: "2026-11-05"
updated: "2026-12-03"
forks: 288
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 53
size_kb: 187297
archived: false
flags: ["unverified"]
risk_notes: "READMEは画像生成環境が参照画像の読み込みと画像生成に対応していることを前提とし、GIFの動き・画像内文字・透明背景の結果は素材と利用可能なツールに左右されると説明している。実用性・再現性は未確認。日本語への対応範囲はREADMEで確認できず不明。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/CY160909/status/2122457182629204352"]
fetched_at: "2026-12-22T08:46:41.342911+00:00"
---

# Vane GPT Image Skills

## 出来ること

- 公式READMEは、写真から動くステッカーを作るSkill、36種の構図を使う映画ポスターSkill、書籍を題材にしたポスターSkillなど、7つの画像生成Skillを案内している。写真からのステッカーは12種の画風・6種のテーマ・標準16枚、映画ポスターは中国語・英語のデザインに対応すると説明。これらはREADMEの機能説明で、実用性・再現性は未確認。

## 目的・背景

- 作者は、すぐ試せる画像生成Skillを集め、各Skillに効果例と使用説明を用意するプロジェクトとして紹介している。

## 依存関係

- READMEは、参照画像の読み込みと画像生成に対応する環境を使用前提としている。個別の外部依存関係はREADMEの提示内容から確認できない。

## 実行条件

- README記載の導入条件は、GitとPython 3系を実行できる環境。画像生成環境が参照画像の読み込みと画像生成に対応している必要がある。GIFの動き、画像内文字、透明背景の効果は素材と利用可能なツールに依存するとREADMEにある。

対応言語: 映画ポスターSkillについてREADMEは中国語・英語でのデザインに対応すると説明。他のSkillの自然言語対応範囲は不明。（出典: https://github.com/VaneAi888/vane-gpt-image-skills）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：
```bash
git clone https://github.com/VaneAi888/vane-gpt-image-skills.git
cd vane-gpt-image-skills
python3 scripts/install_skills.py --all
```
個別インストールや同名Skillがある場合は、READMEが案内する `docs/installation.md` を参照。インストール後、新しいCodex会話を開き、対応する `$Skill` 名を使う。

## 変更履歴

- 2026-12-22: 初回登録
