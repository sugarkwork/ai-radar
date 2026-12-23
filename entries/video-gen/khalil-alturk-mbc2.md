---
name: "mbc2"
genre: "video-gen"
url: "https://github.com/Khalil-Alturk/mbc2"
flags: ["unverified"]
risk_notes: "READMEの費用目安はモデル・動画条件に依存する作者の報告。TypeSafeは実キーで未テストと明記されている。Geminiが判定を拒否した秒は要確認。"
repo: "Khalil-Alturk/mbc2"
stars: 3
forks: 1
open_issues: 0
size_kb: 272
language: "Rust"
created: "2026-12-17"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/TiagerBao/status/2133930679327199320"]
fetched_at: "2026-12-23T10:29:10.734526+00:00"
---

# mbc2

## 出来ること

- 動画から指定条件に該当するショットを検出し、確認後の削除、自動削除、クリップ抽出を行うGUI・CLI。喫煙や血液などの判定条件と閾値を編集できる。元動画は保持される。

## 目的・背景

- ローカル動画の不要な場面を手作業で探す工程を減らす。READMEによると毎秒2フレームを抽出してモデルに送信し、境界付近のスコアを再判定する。閾値のみの変更では保存済みスコアを再利用できる。短い場面の検出精度は保証されない。

## 依存関係

- PATH上のffmpegとffprobe、OpenRouter・Google Gemini・TypeSafeのいずれかのAPIキーが必要。ソースビルドにはRust 1.80以降が必要。

## 実行条件

- Windows、macOS、Linux向けの配布バイナリが案内されている。LinuxのGUIにはX11またはWayland、OpenGL、xdg-desktop-portalが必要。判定用の画像等は外部APIに送信される。GPUエンコードが使えない場合はlibx264にフォールバックする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Releasesから対象OSの配布物を取得し、ffmpegとffprobeをPATHに置く。
2. GUIでプロバイダーとAPIキーを設定する。
3. 動画を追加し、必要なら判定条件を編集する。
4. Show me the frames firstを選びStartを押す。
5. 検出結果を確認してCutを押す。CLIで検出のみ行う場合は `mbc2-cli movie.mp4 --detect-only`。

## 変更履歴

- 2026-12-23: 初回登録
