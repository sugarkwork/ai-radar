---
name: "VHS Productions"
genre: "video-gen"
url: "https://github.com/dmitrykurash/vhs-productions"
repo: "dmitrykurash/vhs-productions"
license: "MIT"
stars: 234
language: "TypeScript"
created: "2026-12-07"
updated: "2026-12-07"
forks: 27
open_issues: 3
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 108308
archived: false
flags: ["unverified"]
risk_notes: "READMEはRemotionについて「個人と小規模チームは無料、大規模企業は有料」と記載しているが、適用条件の詳細はREADME内では確認できない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/studio_yebisu/status/2137317937442918525"]
fetched_at: "2026-12-28T05:36:53.442192+00:00"
---

# VHS Productions

## 出来ること

- 69種のアナログ映像フィルターをブラウザー上のエディターで試し、動画へ適用してMP4を書き出せる。フィルターは信号・テープ・ブラウン管・レンズなどを模したものとして説明されている。フィルターの種類と設定はリポジトリ内のカタログにある。

## 目的・背景

- 短編映画向けに制作したフィルター群と、それらを試すエディターを提供する。各フィルターのスタックと設定はページURLに記録して共有できる。

## 依存関係

- READMEに記載された構成は、WebGL 2エンジンとGLSLシェーダー49種、React製のSVG/CSSブラウザーフィルター20種。ブラウザーフィルターとプレーヤーにはRemotionを使用する。

## 実行条件

- Node.js 22以降が必要。README記載の手順は `npm install` の後に `npm start`。フィルターにはWebGL 2対応ブラウザーが必要。書き出しにはWebCodecsが必要で、READMEは最近のChromeまたはEdge、Safari 16.4以降を挙げている。ブラウザーフィルターを含むスタックはSafariでは書き出せない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、ディレクトリ内で `npm install`、続けて `npm start` を実行する。起動したエディターで動画を読み込み、フィルターを選んでスタックし、MP4を書き出す。初回起動時にはサンプル映像とサムネイルの軽量版が生成される。

## 変更履歴

- 2026-12-28: 初回登録
