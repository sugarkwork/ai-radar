---
name: "QuasiRay は Three.js 用の WebGPU 描画ライブラリ"
genre: "article"
url: "https://vfx-desk.com/articles/quasiray"
published: "2026-12-17"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/VFXDESK/status/2135172609553977840"]
fetched_at: "2026-12-23T22:34:01.088766+00:00"
---

# QuasiRay は Three.js 用の WebGPU 描画ライブラリ

## テーマ

- Three.js の WebGPU 描画で、メッシュ表面にガウシアンスプラットを生成し、光の推定値を再利用する手法を紹介する記事。ローカル導入と SDK 組み込みの手順がある。

## 著者の主張

- 記事は、通常の三角形メッシュを使い、影・反射・屈折・間接光を近似すると説明する。作者の Windows・RTX 5070 Ti 環境での計測値も紹介している。これらは作者の報告であり、独立実測ではない。

## 裏取り・注意点

- 公式READMEに Node.js 24 と WebGPU 対応ブラウザを使う手順を確認。リポジトリを複製し、QuasiRay ディレクトリで npm ci、npm run dev を実行し、Vite が表示する URL を開く。SDK は npm run pack:sdk で作った .tgz を Three.js r187 とともに導入し、メッシュ読み込み後に init()、描画ループで render() を呼ぶ。動的照明は lighting: 'dynamic' を指定する。README はローカル手順、依存関係、コードと文書の MIT ライセンスを裏付ける。素材には別の利用条件がある。記事の機能・性能は実用性と再現性を未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- VFX DESK の記事 https://vfx-desk.com/articles/quasiray
公式README https://github.com/jordan-gibbs/QuasiRay/blob/main/README.md
公式パッケージ情報 https://github.com/jordan-gibbs/QuasiRay/blob/main/package.json

## 変更履歴

- 2026-12-23: 初回登録
