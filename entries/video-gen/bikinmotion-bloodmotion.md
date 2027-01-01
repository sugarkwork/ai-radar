---
name: "bloodmotion"
genre: "video-gen"
url: "https://github.com/bikinmotion/bloodmotion"
repo: "bikinmotion/bloodmotion"
license: "Apache-2.0"
stars: 541
language: "HTML"
created: "2026-12-26"
updated: "2027-01-01"
forks: 57
open_issues: 11
commits_30d: 52
commit_cadence: "daily"
commits_90d: 52
size_kb: 98110
archived: false
flags: ["unverified"]
risk_notes: "投稿では無料と説明されているが、添付READMEから料金条件は確認できない。速度・画質・差分再描画の効果はREADMEにある作者側の説明で、独立実測ではない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/JackyPengcnm/status/2138916522882170931"]
fetched_at: "2027-01-01T16:53:04.404439+00:00"
---

# bloodmotion

## 出来ること

- HTML、CSS、SVG、canvas、WebGL、GSAPアニメーションをMP4、WebM、MOV、GIFなどにレンダリングするコマンドラインツール。READMEは、内蔵のHTML/CSSエンジンでフレームを描画し、ChromeやPuppeteerを使わないと説明している。変更後に見た目が変わったフレームだけを再描画する機能もREADMEに記載されている。

## 目的・背景

- Webページ形式で作成した映像を動画ファイルへ変換する用途。READMEは、ブラウザーを起動せずに描画でき、変更後の再レンダリングでは異なるフレームのみ描画すると説明している。速度や画質に関する数値はプロジェクト作者によるREADME記載の比較・報告であり、独立した検証結果ではない。

## 依存関係

- READMEによると、エンコード等にffmpegが必要。入力したページのスクリプト、フォント、画像はネットワークからではなくディスクから読み込むため、ページの近くに配置する。

## 実行条件

- README記載の条件: Linux x86-64（Ubuntu 22.04、Debian 12、Fedora 36以降）またはarm64（Ubuntu 24.04、Debian 13、Fedora 40以降）、Apple silicon搭載macOS 15以降、Windows 10/11 x86-64。制約としてmacOS上のWebGL、指定条件以外のWebGPU、Intel Mac、Windows arm64は未対応と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、サイズと長さを指定したルート要素を含むHTMLページを`film/index.html`として保存し、`bloodmotion render film/ -o hello.mp4`を実行する。導入後の具体的な実行・再現確認は行っていない。

## 変更履歴

- 2027-01-01: 初回登録
