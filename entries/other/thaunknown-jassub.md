---
name: "JASSUB"
genre: "other"
url: "https://github.com/ThaUnknown/jassub"
repo: "ThaUnknown/jassub"
license: "MIT"
stars: 217
language: "TypeScript"
created: "2022-06-17"
updated: "2026-12-31"
forks: 31
open_issues: 1
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 53
size_kb: 105928
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2137916296771629307"]
fetched_at: "2026-12-31T20:06:40.302322+00:00"
---

# JASSUB

## 出来ること

- ブラウザー内でSSA/ASS字幕を描画するJavaScriptライブラリ。動画要素に接続して字幕を重ねるほか、canvasに字幕を手動描画できる。READMEはlibassの対応するSSA/ASS機能、OpenType・TrueType・WOFFフォント、埋め込みフォントの対応を説明している。

## 目的・背景

- libassをEmscriptenでWebAssemblyにコンパイルしたJavaScriptラッパーで、WebGLによるハードウェアアクセラレーションを利用する。READMEは高速性を特徴として述べているが、独立した性能測定値は示されていない。

## 依存関係

- WebAssembly、TextDecoder、OffscreenCanvas、Web Workers、Proxy、Fetch、Promise、およびgetVideoPlaybackQualityまたはrequestVideoFrameCallbackが必要。マルチスレッド利用にはCross-Origin-Embedder-PolicyとCross-Origin-Opener-Policyヘッダーが推奨され、設定できない場合はシングルスレッドへ自動的にフォールバックするとREADMEにある。

## 実行条件

- README記載の対応ブラウザーはChrome 85、Safari 17、Firefox 105。各機能を有効にする設定によりChrome 73、Safari 16.2、Firefox 68まで対応範囲を下げられると記載されている。古いJavaScriptエンジン向けにはBabelも推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm i jassub`で導入し、`import JASSUB from 'jassub'`の後、`new JASSUB({ video: document.querySelector('video'), subUrl: './tracks/sub.ass' })`で動画要素と字幕URLを指定する。canvas利用時はcanvas要素と字幕URLを渡し、`await instance.ready`の後に`instance.manualRender({ expectedDisplayTime: performance.now(), width: 1920, height: 1080, mediaTime: 10.20 })`を呼び出す。

## 変更履歴

- 2026-12-31: 初回登録
