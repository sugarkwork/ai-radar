---
name: "Glint"
genre: "3d-motion"
url: "https://github.com/flxrnc/glint"
repo: "flxrnc/glint"
stars: 2
forks: 0
open_issues: 0
size_kb: 25004
language: "Python"
created: "2026-12-19"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/flxrnc/status/2134725716516262360"]
fetched_at: "2026-12-21T00:24:39.145737+00:00"
---

# Glint

## 出来ること

- Claude CodeやCodex向けの映像制作スキル。READMEによると、文章から素材・照明・カメラを設計し、プレビュー、映像レンダリング、音楽生成、音声合成処理、書き出しチェックまで進める。商品紹介、ループ映像、リスト映像などを扱う。

## 目的・背景

- コードで映像と音を同じタイムライン上に構成する。作者は10秒の映像制作にRTX 4060 Tiを使用した例を紹介している。掲載時間は作者の報告であり、環境によって変わる。

## 依存関係

- Python 3.10以上、numpy、pillow、playwright、imageio-ffmpeg、Playwright Chromiumが必要。scipyは任意。Node.jsはnpxによる導入時のみ使用。three.jsは同梱され、独自のMITライセンスがある。

## 実行条件

- プレビューはCPUでも可能だが低速。READMEでは最終レンダリングにソフトウェア描画を認めず、GPUを推奨している。10秒の映像の作者報告では最終レンダリングに約20〜35分、非可逆圧縮前のチャンクに0.5〜1 GBを要する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add flxrnc/glint` で導入する。手動の場合は `skills/glint` をエージェントのスキルフォルダへコピーする。
2. `python -m playwright install chromium` を実行する。
3. `python <skill>/scripts/glint.py doctor` で環境を確認する。
4. Claude CodeまたはCodexで `use glint: a 10 second film for a perfume called Noon` のように依頼する。
5. プレビューを確認し、出力先 `out/film.mp4` とチェック結果を確認する。

## 変更履歴

- 2026-12-21: 初回登録
