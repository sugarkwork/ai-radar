---
name: "CodecOPSD-H3-Ref2VAで15秒動画を3段接力生成する手順"
genre: "video-gen"
url: "https://x.com/hiwise_aigc/status/2130127728183771266"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "投稿にはComfyUIのワークフロー本体、モデル・ノードの版や導入条件、超解像後の結合コマンドが示されていないため、記載設定だけでの再現性は未確認。RTX 5060 8GBでの動作、約15分の所要時間、ピーク7.6GB、画質・継ぎ目に関する記述は投稿者の報告であり、独立実測ではない。"
type: "article"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/hiwise_aigc/status/2130127728183771266"]
fetched_at: "2026-12-08T19:33:19.219459+00:00"
---

# CodecOPSD-H3-Ref2VAで15秒動画を3段接力生成する手順

## テーマ

- ComfyUIでCodecOPSD-H3-Ref2VAを使い、参照画像から動画を3段に分けて生成し、拡大・結合する投稿者の手順。

## 著者の主張

- 投稿者は、RTX 5060 8GB環境で、H3-Imageの1:1大頭照と9:16定妆照を作成。動画はextra_flex6、480×864、24fps、124フレーム、drop_rate=66、chunks=4で3段生成し、各段の第120フレームと2枚の参照画像を次段へ渡す。各段から前120フレームを取り出し、RealESRGAN_x2で960×1728に拡大して結合したところ、約15秒の動画になったと報告している。投稿者の報告では全工程約15分、動画3段の合計約10分、ピークVRAM 7.6GB。

## 裏取り・注意点

- 公式CodecOPSD READMEはComfyUIでのMiniMax-H3 Ref2VA利用と専用手順書を案内している。一方、READMEの対応GPU一覧は12～32GBで、RTX 5060 8GBは記載されていない。8GBでの実行結果は投稿者の報告として扱う。投稿に記載の設定値や工程を独立に再実行しておらず、正確なワークフロー、依存ノード・モデルの版、結合コマンドなども投稿からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 投稿者のX投稿：https://x.com/hiwise_aigc/status/2130127728183771266
公式CodecOPSD ComfyUI Ref2VA README：https://github.com/Kiteretsu77/CodecOPSD/blob/main/comfyui/README_H3_Ref2VA.md
公式CodecOPSD README：https://github.com/Kiteretsu77/CodecOPSD

## 変更履歴

- 2026-12-08: 初回登録
