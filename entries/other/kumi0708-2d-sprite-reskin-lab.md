---
name: "Sprite Reskin Lab"
genre: "other"
url: "https://github.com/kumi0708/2d-sprite-reskin-lab"
repo: "kumi0708/2d-sprite-reskin-lab"
flags: ["unverified"]
risk_notes: "近傍保存率などの数値はREADMEに記載されたデモ内評価で、独立した実測ではありません。READMEのローカル実行手順は入力で末尾が欠けており、完了した手順を確認できません。"
stars: 3
forks: 1
open_issues: 0
size_kb: 1243
language: "JavaScript"
created: "2026-12-10"
updated: "2026-12-10"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/BeyondTheBoxCN/status/2135888196118700147"]
fetched_at: "2026-12-25T00:01:11.715236+00:00"
---

# Sprite Reskin Lab

## 出来ること

- 64×64のフレーム1を描き直し、8フレームの歩行アニメへ適用するブラウザラボ。スキンのペイント、PNG読込、ベイク設定の変更、UV表示や評価指標の確認、ルックアップ・スキン・リスキン済みスプライトシートの可逆PNG書き出しに対応するとREADMEに記載されています。

## 目的・背景

- 歩行アニメの各フレームからフレーム1上の対応画素を探すUVルックアップを作り、描き直したスキンを全フレームに適用する方式を試せるデモです。READMEでは、同じルックアップを複数キャラクターで共有できる構成を説明しています。README記載の限界として、フレーム1にない背面や大きな動き、5pxを超えるはみ出し、体型差などは扱いにくいとされています。

## 依存関係

- READMEには外部アセットなしとあります。ブラウザではWebGL2を使い、利用できない環境向けにCPUフォールバックを用意すると説明されています。

## 実行条件

- READMEはGitHub Pagesでビルド不要のブラウザ実行ができると記載しています。ローカル実行節は入力されたREADME本文が途中で終わっているため、具体的な起動手順は確認できません。

対応言語: READMEに日本語と英語のUI切替が記載されています。（出典: https://github.com/kumi0708/2d-sprite-reskin-lab）
日本語対応: UIは日本語に対応するとREADMEに記載されています。（出典: https://github.com/kumi0708/2d-sprite-reskin-lab）

## 最短手順

- README記載のブラウザ版を開き、64×64のフレーム1をエディタで描くかスキンPNGを読み込みます。必要に応じてベイク設定を調整して再ベイクし、プレビューで確認してPNGを書き出します。READMEは近傍保存率98.3%などの評価値を示していますが、これはリポジトリ作者が示したデモ内評価であり、独立検証済みの性能値ではありません。

## 変更履歴

- 2026-12-25: 初回登録
