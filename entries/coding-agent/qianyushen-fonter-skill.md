---
name: "FONTER"
genre: "coding-agent"
url: "https://github.com/qianyushen/fonter-skill"
repo: "qianyushen/fonter-skill"
license: "MIT"
stars: 354
language: "Python"
created: "2026-11-17"
updated: "2026-11-22"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 1220
archived: false
flags: ["unverified"]
risk_notes: "READMEにはPython 3.9以上でテストしたとの記載があるが、実行環境での動作は未確認。画像モデルが文字を誤描画する場合や、装飾性の強い書体で手戻りが増える場合があるとREADMEに記載されている。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AKhomssi/status/2138847684165620025"]
fetched_at: "2027-01-02T02:24:57.735797+00:00"
---

# FONTER

## 出来ること

- READMEによると、Codex skillとPythonスクリプトを使い、参照画像から文字を切り出してベクター化し、字高・字間を整えてOTF/TTFフォントを組み立てる。大文字・小文字・数字を含むフォント、Pythonで生成するプレビュー画像、任意の素材レンダリング用ポスターを出力する構成。READMEはAdobe Creative Cloud製品群でテスト済みと述べているが、独立した動作確認はしていない。

## 目的・背景

- 参照画像のデザインをもとにフォント一式を作る作業を、Codex skillの手順とPythonスクリプトでまとめる。READMEは、参考画像の平面化、単語分割、文字抽出、ベクター化、字間・字高の調整、フォント生成、品質確認を扱うとしている。

## 依存関係

- README記載の依存関係はPython 3.9以上と、requirements.txtに記載されたnumpy、scipy、pillow、fonttools、potracer。画像生成段階ではCodex内蔵image_genまたはChatGPTウェブ版を使うと説明されている。

## 実行条件

- READMEはPython 3.9以上でテストしたと記載。依存パッケージの導入にはscripts/setup.shを案内し、macOSではsetup.commandも案内している。依存導入時にネットワークが必要との説明がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動導入例は、リポジトリをcloneし、~/.codex/skills/fonter-skillへシンボリックリンクを作成してscripts/setup.shを実行する手順。生成例としてcheck_env.py、segment_word.py、build_family.py、make_specimen.py、任意のrender_material.pyを示している。

## 変更履歴

- 2027-01-02: 初回登録
