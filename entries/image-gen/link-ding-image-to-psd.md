---
name: "image-to-psd"
genre: "image-gen"
url: "https://github.com/link-ding/image-to-psd"
repo: "link-ding/image-to-psd"
license: "unknown"
stars: 93
language: "Python"
created: "2026-11-10"
updated: "2026-11-10"
forks: 11
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 14416
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub APIでunknown。READMEには利用条件の記載がなく、ライセンスと利用制限は確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/GitTrend0x/status/2121928732235460756"]
fetched_at: "2026-12-18T20:10:56.756574+00:00"
---

# image-to-psd

## 出来ること

- READMEによると、PNG/JPG/SVGのキャラクターイラストから、19種類の標準パーツを持つレイヤーPSDを作成するAgent Skill。各レイヤーに独立したRGBAピクセルと編集可能なマスクを持たせ、髪に隠れた顔などの見えない部分は補完する。READMEは、どの部分を補完したかを納品時に伝えるとしている。ワンクリックで制作向けのリギング品質を保証するものではない。

## 目的・背景

- キャラクター立ち絵のパーツ分けとPSD書き出しを支援し、2.5Dアニメーション用のレイヤー素材を用意することを目的とする。READMEでは、画像の画風・色・ポーズ・位置・キャンバスサイズを維持すると説明している。品質や再現性は独立に確認していない。

## 依存関係

- PSD書き出しにはPythonパッケージ pillow、numpy、psd-tools が必要。SVG入力には追加で cairosvg が必要。Skillの工程ではImageGenなどの画像生成ツールに依存する。

## 実行条件

- README記載の導入コマンドは `npx skills add link-ding/image-to-psd --skill image-to-psd -a codex -g -y`。Codex向けにグローバル導入する例で、別のAgentを指定して導入することもできる。Pythonパッケージは `pip install pillow numpy psd-tools` で導入し、SVG入力時は `cairosvg` も追加する。READMEにOS別の条件は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEはSkillの指示が中国語で書かれている一方、Agentへの依頼はどの言語でもよいと説明している。日本語で依頼できる旨は示されているが、日本語での分割品質は未確認。（出典: https://github.com/link-ding/image-to-psd）

## 最短手順

- 1. README記載のnpxコマンドでSkillを導入する。2. 必要なPythonパッケージを導入する。3. Agentにキャラクター画像を渡し、`Use $image-to-psd to split this character artwork into a layered PSD` と依頼する。単体の書き出しでは、透明なパーツPNGと `parts.json` を用意し、README記載の `python skills/image-to-psd/scripts/layered_assets.py psd-png parts.json character.psd --report qa.json` を実行する方法もある。これらはREADMEに記載された手順であり、実行・動作は未確認。

## 変更履歴

- 2026-12-18: 初回登録
