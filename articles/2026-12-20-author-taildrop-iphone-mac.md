---
name: "TaildropでiPhoneから自分のMacへファイルを送る手順"
genre: "article"
url: "https://x.com/twid/status/2134443869026885740/video/1"
published: "2026-12-20"
flags: ["unverified"]
risk_notes: "Tailscale公式資料ではTaildropは公開alphaで、tailnetごとに管理画面からSend Filesを有効化する必要がある。実用・再現性は未確認。Mac／Windowsの受信先やLinuxでの取り出し方など、投稿にあるOS別の詳細は今回確認した公式資料の範囲では裏付けられていない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/tetumemo/status/2134982505719898256"]
fetched_at: "2026-12-21T22:15:17.911763+00:00"
---

# TaildropでiPhoneから自分のMacへファイルを送る手順

## テーマ

- iPhoneの共有シートからTailscaleのTaildropを使い、自分のtailnet内にある端末へファイルを送る方法。投稿者は、自宅のMac上で動くエージェントへのファイル受け渡しにも使えると紹介している。

## 著者の主張

- 投稿者によると、写真やファイルの共有を開き、共有先でTailscaleを選び、宛先の自分の端末を選ぶと送信できる。共有シートへのピン留めにも触れている。Mac／WindowsではDownloadsに入り、iPhoneでは通知から開ける、Linuxでは受け箱から取り出す、と説明している。これらの利用体験やエージェント作業への効果は投稿者の説明であり、独立した実測結果ではない。

## 裏取り・注意点

- Tailscale公式資料は、Taildropが自分の端末間でファイルを送る機能であること、両端末でTailscaleが動作すること、共有メニューからTailscaleと宛先端末を選ぶ手順を説明している。受信iPhoneでは通知を開くとFiles.appに表示される。送信先は自分がログインしている端末に限られ、他ユーザー所有端末やタグ付きノードには送れない。機能は公開alphaで、管理画面のGeneral設定からSend Filesを有効にする必要がある。投稿にあるMac／Windowsの受信先、Linuxの取り出し方、エージェントとの連携効果は今回確認した公式資料では個別に裏付けていない。実機での動作確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事：Todd Dailey（@twid）のX投稿。公式資料：Tailscale Docs「Taildrop」 https://tailscale.com/docs/features/taildrop?tab=ios

## 変更履歴

- 2026-12-22: 初回登録
