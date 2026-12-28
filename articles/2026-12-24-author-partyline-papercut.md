---
name: "“PartyLine” — PaperCut に関連するカードスキミング活動の技術調査"
genre: "article"
url: "https://guard.io/labs/partyline---the-card-skimming-crew-behind-papercut-on-300-payment-pages"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "記事の被害範囲・観測値・脅威帰属はGuardioの調査報告に基づく。本文記載の検出方法や対処手順について、独立した再現・実機検証は確認していない。記事は2026-12-23時点の状況を記載しており、その後の状態は未確認。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ueo0j/status/2137362850893255060"]
fetched_at: "2026-12-28T03:40:23.309026+00:00"
---

# “PartyLine” — PaperCut に関連するカードスキミング活動の技術調査

## テーマ

- Guardio Labsが「PartyLine」と呼ぶ、決済ページに設置されたカード情報窃取ローダーの調査。記事は、PaperCut事案を含む複数の配信先で同系統のローダーが使われたと報告している。

## 著者の主張

- Guardio Labsの報告では、ローダーは一見一般的なJavaScriptライブラリに見える約12 KBのファイルで、WebRTC経由でサーバーから窃取コードを受け取り、カード入力欄などを条件に動作する。記事は、決済ページ運営者向けに、見覚えのないCDN参照や難読化されたインジェクター、決済ページからの予期しないRTCPeerConnection、UDPポート40000または45179への接続を調べる手順を挙げている。これらは記事著者の調査結果と推奨であり、独立検証済みの結果としては扱わない。

## 裏取り・注意点

- 記事本文には、ローダーの設定例、WebRTCのシグナリング断片、検出シグネチャ、侵入後にスクリプトが置かれる例が掲載されている。著者はGuardioのブラウザテレメトリーと公開情報を使って2026-11-13から12-23に調査したと記載。帰属や被害範囲、推奨手順の独立した再現確認は未確認。記事が示す最新状況は2026-12-23時点。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Yuval Barkan, Guardio Labs, “PartyLine” — https://guard.io/labs/partyline---the-card-skimming-crew-behind-papercut-on-300-payment-pages

## 変更履歴

- 2026-12-28: 初回登録
