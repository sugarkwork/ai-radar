---
name: "Google QR SMS Helper"
genre: "other"
url: "https://github.com/havenicec/google-qr-sms-helper"
repo: "havenicec/google-qr-sms-helper"
license: "MIT"
stars: 11913
language: "JavaScript"
created: "2026-10-26"
updated: "2026-10-28"
forks: 1621
open_issues: 111
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 99
archived: false
flags: ["malicious", "unverified"]
risk_notes: "READMEはGoogleの必須QR本人確認をSMS/音声方式へ切り替え、iPad MiniのUser-Agentを模倣すると説明している。アカウント認証フローの回避を意図する機能として確認。 Googleの本人確認フローを変更し、iPad MiniのUser-Agentを模倣する仕組みがREADMEに記載されている。Google側の挙動やアカウントへの影響、手順の実用性・再現性は独立確認していない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Chenfacai0/status/2135381343035175347"]
fetched_at: "2026-12-22T20:11:35.664578+00:00"
---

# Google QR SMS Helper

## 出来ること

- READMEは、GoogleデスクトップのQR本人確認画面からSMSまたは音声認証の選択画面へ進み、6桁コードを入力するためのChrome拡張機能として説明している。手順の成功やGoogle側での動作は独立確認していない。

## 目的・背景

- READMEによると、Cloud Shellから開くGoogleのVerify画面を入口にすると、QR認証からSMS/音声認証の選択画面へ進めるとしている。サードパーティーの認可画面から直接開いた場合は、リダイレクト情報によりQR画面へ戻されることがあると説明している。

## 依存関係

- READMEはManifest V3のブラウザー拡張として説明し、QRコード認識にブラウザー標準のBarcodeDetectorを使うとしている。

## 実行条件

- README記載の対応ブラウザーはChrome、Edge、Brave。QR認識についてはChrome/Edge 88以降が必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：1) 対象GoogleアカウントでGoogle Cloud Consoleにログインし、Cloud Shellを起動してVerifyを開く。2) QRコードが表示されたら拡張機能の「一键降级到短信选择框」を押す。3) SMSまたは音声を選び、電話番号と受信した6桁コードを入力する。READMEは、拡張機能がQRを読み取り、Googleへのリクエスト送信とiPad Mini相当のUser-Agent設定を行うと説明している。実用性・再現性は未確認。

## 変更履歴

- 2026-12-22: 初回登録
