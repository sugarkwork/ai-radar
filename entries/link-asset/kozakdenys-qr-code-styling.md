---
name: "qr-code-styling"
genre: "link-asset"
url: "https://github.com/kozakdenys/qr-code-styling"
repo: "kozakdenys/qr-code-styling"
license: "MIT"
stars: 3009
language: "TypeScript"
created: "2019-08-07"
updated: "2026-02-14"
forks: 697
open_issues: 118
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2313
archived: false
flags: ["unverified"]
risk_notes: "READMEの例はv1.5.0を読み込んでいる一方、README冒頭のnpmバージョン表示とは版の対応を確認できない。READMEに記載のないOS条件と、実機での再現性は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2137120826403213736"]
fetched_at: "2026-12-27T18:54:07.832168+00:00"
---

# qr-code-styling

## 出来ること

- READMEによると、ロゴ画像を含むスタイル付きQRコードを生成でき、ドット、背景、角の形や色などを設定できる。出力要素はcanvasまたはSVGを指定できる。投稿者はこのライブラリを「見栄えのよいQRコード」の例として挙げている。

## 目的・背景

- READMEは、QRコードにロゴやスタイルを付けて生成するJavaScriptライブラリとして説明している。

## 依存関係

- READMEの導入例はnpm install qr-code-styling。Node.jsでcanvas形式を使う場合はnode-canvas、SVG形式を使う場合はjsdomを指定する項目が記載されている。

## 実行条件

- READMEにはブラウザーで使うHTML例と、React・Angular・Vue・Node.js・Next.jsの例へのリンクがある。OS要件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: 対象: kozakdenys/qr-code-styling リポジトリのソフトウェア。MIT License（LICENSE本文の表記）。LICENSE本文は2019年の著作権表示。（出典: https://raw.githubusercontent.com/kozakdenys/qr-code-styling/master/LICENSE）
商用利用: 対象: 同リポジトリのソフトウェア。MIT Licenseは使用・複製・改変・公開・配布・サブライセンス・販売を許可する。再配布時は著作権表示と許諾表示をソフトウェアの全コピーまたは実質的部分に含める条件がある。作品への利用とソフトウェア自体の再配布は区別されており、後者にはこの表示条件が明記されている。（出典: https://raw.githubusercontent.com/kozakdenys/qr-code-styling/master/LICENSE）
クレジット表記: 対象: 同リポジトリのソフトウェアを複製または実質的部分を含める場合。著作権表示と許諾表示を含める必要がある。LICENSE本文の指定表記は「MIT License」「Copyright (c) 2019 Denys Kozak」。作品へのクレジット掲載は確認できず、許諾表示の同梱条件として記載。（出典: https://raw.githubusercontent.com/kozakdenys/qr-code-styling/master/LICENSE）
対応ファイル形式: 対象: READMEに記載されたQR生成出力形式。`getRawData`と`download`の拡張子としてpng、jpeg、webp、svgを明記。READMEのコード例ではブラウザ向けJavaScript配布ファイル `lib/qr-code-styling.js` とNode向け `lib/qr-code-styling.common.js` を参照。リポジトリ自体の全配布形式や特定版への適用はこの記載から確定しない。（出典: https://github.com/kozakdenys/qr-code-styling）

## 最短手順

- npm install qr-code-stylingで導入し、QRCodeStylingにwidth、height、type、data、image、各種スタイル設定を渡して初期化する。qrCode.append(document.getElementById("canvas"))で表示し、qrCode.download({ name: "qr", extension: "svg" })でSVGをダウンロードする例がREADMEにある。

## 変更履歴

- 2026-12-27: 初回登録
