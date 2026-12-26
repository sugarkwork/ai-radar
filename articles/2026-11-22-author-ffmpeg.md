---
name: "浴室の型板ガラス越しの映像をffmpegで局所ぼかしする手順"
genre: "video-gen"
url: "https://make-profit.net/2026/11/22/genai-lab-117-minimax-h3-shower-scene-behind-frosted-bathroom-door-prompting-glass-did-not-diffuse-enough-keep-00131-and-blur-only-the-four-glass-panes-ffmpeg-v3-to-v6-adopted-24clips-173s-16gb/"
published: "2026-11-22"
flags: ["unverified"]
risk_notes: "記載された手順と設定値は記事中の作者報告に基づく。実用性・再現性は独立に確認していない（unverified）。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Phantom_202601/status/2124446954226930037"]
fetched_at: "2026-12-26T23:36:08.371629+00:00"
---

# 浴室の型板ガラス越しの映像をffmpegで局所ぼかしする手順

## テーマ

- 生成動画でガラス越しの透け具合がプロンプト調整だけでは十分に変わらなかった場面を、元の映像を維持してガラス4面だけ後処理する手順。

## 著者の主張

- 作者は00131の構図・動作を残し、4つのガラス面にGaussian blurとコントラスト・明度調整を適用したと報告。v3からv6まで段階的に弱め、v6（sigma 20、contrast 0.82、brightness 0.015）を採用したという。これは作者の制作報告であり、独立実測ではない。

## 裏取り・注意点

- 記事には入力動画の解像度・フレームレート・フレーム数、各ガラス面の座標と寸法、v3〜v6の設定、`split`→`crop`→`gblur`→`eq`→`overlay`の処理構成が記載されている。右下の面は衣類を避ける斜め境界を`geq`のアルファで作る。記事は固定カメラを前提とし、カメラや扉が動く映像では追従マスクが必要としている。記載されたffmpegコマンド全体は本文に見当たらず、実用・再現性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者本人の記事。公開日と手順の記載は記事本文を参照。

## 変更履歴

- 2026-12-26: 初回登録
