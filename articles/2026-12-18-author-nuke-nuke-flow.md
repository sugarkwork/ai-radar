---
name: "Nuke ツール Nuke Flow イージングと物理の動き"
genre: "article"
url: "https://vfx-desk.com/articles/nukepedia-nuke-flow"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/VFXDESK/status/2135263815252226151"]
fetched_at: "2026-12-23T22:29:49.143043+00:00"
---

# Nuke ツール Nuke Flow イージングと物理の動き

## テーマ

- Nuke のキーフレームにイージングを適用し、タイトルなどの動きを作る Python ツール Nuke Flow の紹介記事。ノードを選んでイージングをダブルクリックする操作、物理的な動きの調整、曲線の共有方法を紹介している。
記事に記載された導入手順は、配布 ZIP を展開し、Nuke の Script Editor で Nuke_Flow_Installer.py を読み込み、Ctrl+Enter（Mac は Cmd+Enter）で実行するというもの。更新時は新しいインストーラーで同じ手順を使い、削除時は ACTION を uninstall に変更して実行する。

## 著者の主張

- 記事は Nukepedia の説明として、26 種のイージング、8 種の Animate In / Out、Bounce・Elastic・Spring の各2本の調整スライダーを紹介している。曲線は JSON で共有でき、チーム用フォルダーを NUKE_FLOW_LIBRARY に指定できるという。
配布作者 Gonzalo Sanchez は、Windows 10 上の Nuke 15.2 と 17.1 で試したと述べている。Nuke 13 以降を対象とし、NukeX は不要としている。記事によれば、作者は AI のコーディング支援を利用して制作し、Nuke で試してから公開したという。

## 裏取り・注意点

- Nukepedia の配布ページで、26 種のイージング、8 種のアニメーション、物理調整、JSON 共有、Nuke 13 以降という説明を確認した。Animate の対象は Text・Transform・Merge と記載されている。
導入手順の実用性・再現性は未確認。配布 ZIP、LICENSE.txt、手順書 PDF、作例スクリプトは取得していない。商用利用や内部改変の許諾、再配布制限は記事が紹介する条件であり、ライセンス原文との照合は未実施。macOS・Linux・Nuke Indie・Non-commercial での動作は未確認と記事に記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事 https://vfx-desk.com/articles/nukepedia-nuke-flow
配布元 https://www.nukepedia.com/tools/python/misc/nuke-flow/

## 変更履歴

- 2026-12-23: 初回登録
