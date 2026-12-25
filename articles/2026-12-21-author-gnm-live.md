---
name: "GNM Live 顔トラッキングツール"
genre: "article"
url: "https://vfx-desk.com/articles/gnm-live"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "記事およびGNM Live READMEの手順に沿った実機動作は未確認。作者のベンチマーク値は独立実測ではなく、実写映像での結果や3Dソフトのリグへの接続手順は確認されていない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/VFXDESK/status/2136330843023171789"]
fetched_at: "2026-12-25T12:18:01.746491+00:00"
---

# GNM Live 顔トラッキングツール

## テーマ

- カメラや動画の顔を3Dメッシュで追跡し、68種のOpenXR表情値や頭・首の動きを記録するGNM Liveについて、導入条件、出力形式、運用上の注意を説明する記事。

## 著者の主張

- 記事は、GNM Liveがカメラ・動画・付属サンプルを入力し、ブラウザ上で追跡結果を表示できると説明する。Record操作で合成映像、JSON、CSVを保存し、JSONには68種の表情値に加えて頭・首の回転と位置が入るとしている。Linux x86-64またはWSL2、NVIDIA GPU、Python 3.12以降、Node.js 20以降などの要件や、スマートフォンのカメラ接続手順も掲載。作者のRTX 4070 Ti SUPERでの計測として、Light約15ms、Balanced約33ms、Quality約62ms／フレームを紹介している。

## 裏取り・注意点

- 記事は2026-12-21公開。GNM LiveのREADMEでも、68種のOpenXRブレンドシェイプ、目・歯・舌を含む17,821頂点のメッシュ、JSON/CSV記録、LinuxまたはWSL2とNVIDIA GPUなどを確認できる。READMEにはチェックポイント取得・TensorRTエンジン作成、クライアントビルド、起動、スマートフォンからHTTPS接続する手順がある。READMEもRTX 4070 Ti SUPERでの処理時間とランドマーク誤差を掲げるが、これは作者側の計測として扱う。記録中に処理が間に合わない古いフレームは破棄されるため、元動画の全フレームと記録が一対一対応するとは限らない。記事は実機で動かしておらず、実写映像での結果やBlender等のリグ接続手順は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [VFX DESK: GNM Live 顔トラッキングツール](https://vfx-desk.com/articles/gnm-live)（対象記事、公開日と手順・注意点）
[obraia/gnm-live README](https://github.com/obraia/gnm-live)（作者の仕様・導入手順・計測値）

## 変更履歴

- 2026-12-25: 初回登録
