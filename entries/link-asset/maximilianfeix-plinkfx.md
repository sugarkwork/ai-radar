---
name: "plinkfx"
genre: "link-asset"
url: "https://github.com/maximilianfeix/plinkfx"
repo: "maximilianfeix/plinkfx"
license: "unknown"
stars: 181
language: "TypeScript"
created: "2026-11-12"
updated: "2026-12-10"
forks: 21
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 27
size_kb: 41913
archived: false
flags: ["unverified"]
risk_notes: "READMEは効果音についてCC0と記載していますが、リポジトリ自体のソフトウェアライセンスは取得情報上unknownです。READMEの記述に基づく登録で、実機での動作は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Dadiefz/status/2131454058032718057"]
fetched_at: "2026-12-27T16:36:06.817318+00:00"
---

# plinkfx

## 出来ること

- READMEによると、ゲーム向け効果音303種をコードから再生でき、音量・速度・パン・遅延・バリエーションを指定できます。ループ再生、同時発音数や連続再生の制御、自作音のパラメーター指定にも対応すると説明されています。WAV/OGGへの書き出しと、Godot・Unity・Phaserなどで音声ファイルを使う手順も掲載されています。これらはREADMEの説明であり、実機での動作確認はしていません。

## 目的・背景

- READMEでは、ゲーム用効果音を音声ファイルではなく読みやすい数値パラメーターで表現し、軽量なプレイヤーから再生するライブラリとして紹介されています。配布される効果音についてCC0と記載されています。

## 依存関係

- READMEの基本例はnpmでplinkfxを導入してJavaScriptから利用します。OGG書き出しにはffmpegが必要と記載されています。

## 実行条件

- READMEにはブラウザー、サーバー環境、CDN経由、Deno、Bunでの利用例があります。ブラウザーでは最初のクリックまたはキー入力まで音声がロックされるため、unlockAudio()を最初の操作時に呼ぶ例が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: 対象: リポジトリ内のコード（engine、CLI、gallery、skill）。MIT License。サウンド定義とそこから生成した音声は別扱いでCC0 1.0 Universal。（出典: https://github.com/maximilianfeix/plinkfx/blob/main/LICENSE）
商用利用: 対象: コード。MITの条件で商用利用を含む使用・複製・改変・配布・サブライセンス・販売が許可される。配布するコードのコピーまたは実質的部分には著作権表示と許諾表示を含める必要がある。生成音声の商用利用は許可され、クレジット不要。音声素材やコードの再配布条件を一括して示すものではない。（出典: https://github.com/maximilianfeix/plinkfx/blob/main/LICENSE）
クレジット表記: 対象: コード。再配布するコードのコピーまたは実質的部分には著作権表示と許諾表示を含める必要がある。対象: サウンド定義および生成音声。クレジット不要。（出典: https://github.com/maximilianfeix/plinkfx/blob/main/LICENSE-SOUNDS）
対応ファイル形式: 対象: コード。公開ページで確認できるコード形式はTypeScript（.ts）、JSON（.json）、JavaScriptモジュール（READMEのimport例）。サウンドを書き出した場合はWAV（.wav）とOGG（.ogg）、オーディオスプライトのメタデータはJSON（.json）。コードについて対応バージョンの指定は確認できず。（出典: https://github.com/maximilianfeix/plinkfx）

## 最短手順

- README記載の最小例は、`npm i plinkfx`で導入し、JavaScriptで`import { play } from "plinkfx";`、続けて`play("coin");`を呼び出します。

## 変更履歴

- 2026-12-27: 初回登録
