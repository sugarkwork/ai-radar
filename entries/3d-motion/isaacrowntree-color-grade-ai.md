---
name: "color-grade-ai"
genre: "3d-motion"
url: "https://github.com/isaacrowntree/color-grade-ai"
repo: "isaacrowntree/color-grade-ai"
stars: 52
forks: 5
open_issues: 1
size_kb: 8447
language: "Python"
created: "2026-02-04"
updated: "2026-12-05"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/FelpsCrypto/status/2120642379007057978"]
fetched_at: "2026-12-20T21:38:03.929712+00:00"
---

# color-grade-ai

## 出来ること

- 映像フレームを分析して補正用の .cube 3D LUTを生成する。参照画像に合わせたショット補正、クリップ全体のサンプリング、ブラウザでの補正プレビューとLUT書き出しにも対応すると作者は説明している。DaVinci ResolveとAdobe Premiere Proでの適用手順が掲載されている。

## 目的・背景

- 色補正の分析とLUT作成を支援するClaude Code用スキル。LUTは表示参照のRec.709向けで、カメラ変換LUTの適用後に使用する。READMEによると、Log素材の検出時には適用が意味を持たない補正を保留する。

## 依存関係

- LUT生成にはRuby 2.7以上。フレーム分析と補正フィッティングにはPython 3、Pillow、NumPy、PyYAML。フレーム抽出とクリップサンプリングにはffmpeg。生成済みLUTを使う場合、RubyとPythonは不要。

## 実行条件

- READMEではコマンド例を掲載している。OS別の対応条件は添付READMEに記載がない。生成済みの .cube ファイルはResolveまたはPremiereに読み込めるとされる。ライセンスはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 生成済みLUTを使う場合は correction_luts/ から必要な .cube を取得する。Resolveではシリアルノードを追加し、右クリックからLUTを選択する。Premiereでは Lumetri Color → Creative → Look から読み込む。

自動分析する場合はリポジトリを取得し、依存パッケージを導入する。
```bash
git clone https://github.com/isaacrowntree/color-grade-ai.git
cd color-grade-ai
pip3 install Pillow numpy PyYAML
python3 footage_type.py frame.png
python3 auto_grade.py frame_709.png --emit fix.cube
```
生成したLUTはRec.709への変換後に適用する。

## 変更履歴

- 2026-12-20: 初回登録
