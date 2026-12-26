---
name: "QRArt"
genre: "other"
url: "https://github.com/sagarithm/qrart"
repo: "sagarithm/qrart"
license: "MIT"
stars: 24
language: "TypeScript"
created: "2026-12-10"
updated: "2026-12-10"
forks: 2
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 2629
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132158620037181811"]
fetched_at: "2026-12-26T23:21:31.403187+00:00"
---

# QRArt

## 出来ること

- READMEによると、ブラウザー上で静的な誤り訂正レベルHのQRコードを生成し、画像の配置・明るさ・コントラスト・彩度・不透明度、色、ドット形状、被写体保護マスクなどを調整できます。リンク、Wi-Fi、連絡先、UPI決済、メール、テキストをQRコード化でき、コントラスト分析とBarcodeDetectorによる複数サイズでの読み取りプローブを備えると説明されています。PNG・SVGへの書き出し、カード／切手風フレーム、PNGのクリップボードコピーにも対応するとREADMEに記載されています。これらはREADMEの機能説明であり、ここでは独立した動作確認をしていません。

## 目的・背景

- READMEでは、画像やマスク、パレット抽出、SVG生成、PNG書き出しをブラウザー内で処理し、QRコードに宛先や認証情報を直接格納する設計を掲げています。サーバーへの画像アップロードやリダイレクトを使わないという説明も作者による記述です。

## 依存関係

- README記載の主な構成はNext.js 16.4.6、React 19.3.0、TypeScript 5、Tailwind CSS 4.3.3、qrcode-generator、HTML Canvas 2D、SVG、WebGLです。

## 実行条件

- READMEのローカル開発前提はNode.js 22.xとnpmです。統合テスト一式の実行にはPython 3.10以上が必要と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、`git clone https://github.com/sagarithm/qrart.git`、`cd qrart`、`npm install`、`npm run dev`の順です。起動後、ローカルの3DギャラリーまたはQRArt Studioを開くと説明されています。

## 変更履歴

- 2026-12-26: 初回登録
