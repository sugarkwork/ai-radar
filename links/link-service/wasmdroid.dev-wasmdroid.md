---
name: "wasmdroid"
genre: "link-service"
url: "https://wasmdroid.dev/"
pricing: "free"
pricing_detail: "公式ページおよびREADMEに利用料金の記載なし。公開サイトから利用可能。"
signup_required: false
flags: ["unverified"]
risk_notes: "公式READMEの現行記載では対応ブラウザはPCのChrome/Edge/Firefox/OperaとAndroid版Chromeで、iPhone/iPadは未対応。Androidに割り当てるメモリは通常2GB（Liteは1.5GB）、ブラウザタブ全体は約2.5～2.8GBが目安。READMEではリポジトリはMIT、unkernelの一部はGPL-2.0系、Androidイメージ内の各ソフトウェアはそれぞれのライセンスと区別されている。オンラインページ本文はJavaScript必須のため取得時に内容を読めず、記載内容は公式READMEに基づく。"
type: "link"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/Chenfacai0/status/2130432231915311528"]
fetched_at: "2026-12-29T00:00:00Z"
---

# wasmdroid

## 目的

- ブラウザ上でAndroid環境を起動し、アプリの試用やテストを行うサービス。公式READMEはアプリの導入、ログ・クラッシュ確認、adb/Android Studio接続を案内している。

## 何ができるか

- Android 15/16/17（LineageOS 22.2/23.2/24）をブラウザタブ内で実行し、.apkまたは.apks/.xapk/.apkmを導入できる。AndroidはWebAssemblyにコンパイルされたLinuxカーネル上で動作し、描画はOpenGL ES、Mesa virgl経由でWebGL2を使うとREADMEに記載。ブラウザ内に状態を保存し、再訪時は保存済みデータを再利用する。アプリはarm64のみ。これらは公式READMEの説明であり、独立した動作測定ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- 公式サイトとREADMEに料金の記載はない。

## 登録の要否

- 公式READMEのクイックスタートにアカウント登録の手順は記載されていない。Googleアカウントでのサインインは、microG経由でGoogleサービスを使う場合の任意機能として説明されている。

## 変更履歴

- 2026-12-29: 初回登録
