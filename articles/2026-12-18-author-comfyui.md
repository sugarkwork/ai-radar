---
name: "ComfyUI で静止画から撮影機材だけを消す手順"
genre: "image-gen"
url: "https://vfx-desk.com/articles/yt-tubhiuy0me0"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "記事は動画の自動字幕に基づく。24px は紹介例の設定で、最適値は対象の大きさに依存する。ノードの具体名・設定値とモデル利用条件は記事では確定できない。実用性・再現性は未確認。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/VFXDESK/status/2135415598683467908"]
fetched_at: "2026-12-23T22:13:12.320710+00:00"
---

# ComfyUI で静止画から撮影機材だけを消す手順

## テーマ

- SAM 3.1 の言語指定マスクと手描きマスクを組み合わせ、FLUX.2 Klein で撮影機材の範囲を修正して元画像に合成する手順。

## 著者の主張

- 記事によると、対象物をカンマ区切りで指定し、マスクを拡張する。検出漏れは ComfyUI のマスクエディタで補い、両マスクを統合する。動画例の拡張幅は24pxで、講師は中程度の対象に20〜30pxを目安として挙げる。修正指示には消す対象と背景を明記し、クロップした領域を修正して元の位置に合成する。講師は足場が残った例について、足場を残す指示が消去指示と矛盾していたと説明している。

## 裏取り・注意点

- 記事本文には手順がある。マスク外の画素を保持するには、元画像を保持して修正部分のみを合成する必要がある。マスクの拡張やぼかしで合成範囲も変わりうる。24pxで必ず縁が消えるという保証は確認できない。動画全体の画素比較や実用・再現性は未確認。記事によれば動画概要欄にワークフロー配布はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- VFX DESK の記事（2026-12-18）https://vfx-desk.com/articles/yt-tubhiuy0me0
紹介元の Lighthouse AI Academy 動画 https://www.youtube.com/watch?v=TuBhiUY0Me0
クロップと合成の機能についての補足資料 https://comfy.org/cloud/supported-nodes/comfyui-inpaint-cropandstitch/

## 変更履歴

- 2026-12-23: 初回登録
