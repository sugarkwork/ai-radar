---
name: "Sunset Lagoon Waves — ピクセルアート海岸シェーダー実験室"
genre: "other"
url: "https://github.com/kumi0708/pixel-art-beach-waves-lab"
repo: "kumi0708/pixel-art-beach-waves-lab"
license: "MIT"
stars: 1
language: "Python"
created: "2026-12-10"
updated: "2026-12-10"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 6979
archived: false
flags: ["unverified"]
risk_notes: "READMEではGodot 4版はGodot 4.3以降向けの手動移植とされ、この環境での動作確認は未実施と明記されている。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/BeyondTheBoxCN/status/2136356280230912441"]
fetched_at: "2026-12-25T22:59:39.766955+00:00"
---

# Sunset Lagoon Waves — ピクセルアート海岸シェーダー実験室

## 出来ること

- 256×256のピクセルアート海岸を、1パスのフラグメントシェーダーでアニメーション表示する。夕焼けと月夜の切り替え、海岸線に沿って進む波、濡れ砂への空の擬似反射、泡、海面の揺らぎ、たいまつ・星・鳥などを扱う。WebGL2のブラウザ版とGodot 4プロジェクトを収録。デバッグビューでSDFや各種マスクを可視化できる。これらはREADMEに記載された機能で、独立した動作検証結果ではない。

## 目的・背景

- ピクセル格子と限られたパレットを維持しながら、海岸線に沿う波や夕焼けから月夜への変化をシェーダーで表現する実験。READMEによると、元のMITリポジトリから海岸線SDFを使った波の中心アイデアを引き継ぎ、絵・演出・ツールを作り直している。

## 依存関係

- README記載では、Web版は依存ゼロでWebGL2を使用。画像生成スクリプトはPython 3、NumPy、Pillowを使用し、README画像生成にはGoogle Chromeも必要。

## 実行条件

- Web版はGitHub Pagesのページを開くか、ローカルのindex.htmlを開く。READMEではテクスチャがtextures.jsにdata URIで埋め込まれていると説明。Godot版はGodot 4.3以降、GL Compatibilityで開いて実行する想定だが、README自身がGodot上で未確認と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザ版はREADME掲載のGitHub Pagesページを開く。ローカルではindex.htmlを開く。Godot版はgodot_project/をGodot 4.3以降で開き、GL Compatibilityで実行する。アセット再生成は `python3 tools/generate_assets.py`。README画像の生成は `python3 tools/make_readme_images.py`。

## 変更履歴

- 2026-12-25: 初回登録
