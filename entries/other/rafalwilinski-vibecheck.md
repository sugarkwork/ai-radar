---
name: "Vibe Check for X (powered by Jev)"
genre: "other"
url: "https://github.com/RafalWilinski/vibecheck"
repo: "RafalWilinski/vibecheck"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEではライセンスが確認できず、利用条件は不明。Jevの料金説明は「fraction of a cent」とするのみで、単価や算出条件は明記されていない。 GitHub APIでライセンスを確認できていません。"
stars: 50
forks: 4
open_issues: 0
size_kb: 40
language: "JavaScript"
created: "2026-09-18"
updated: "2026-09-20"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2136816912818409615"]
fetched_at: "2026-12-26T21:56:47.536112+00:00"
---

# Vibe Check for X (powered by Jev)

## 出来ること

- Chrome・Firefox拡張。Xの投稿下書きをTypeSafeのJevに送り、投稿欄の下に評価カードを表示する。READMEには、拡散性、面白さ、情報性、明瞭さ、誤字、返信時の文脈などの評価項目が記載されている。画像・動画を評価に含めるにはOpenAI APIキーが必要で、画像と動画・GIFの先頭フレームをVisionモデルで説明し、その説明をJevへ渡す構成。機能の記述はREADMEに基づき、実環境での動作や評価の有効性は独立確認していない。

## 目的・背景

- 投稿前に下書きと返信・引用先の文脈を評価し、投稿欄上で確認できるようにする拡張としてREADMEで説明されている。評価結果はJevによる判定であり、投稿の反応や品質を保証するものではない。

## 依存関係

- README記載の構成ではTypeSafe APIキーが必要。画像・動画の説明機能を使う場合はOpenAI APIキーも設定する。追加のパッケージ依存関係はREADMEに記載なし。

## 実行条件

- READMEの記載ではChrome 121以降、またはFirefoxデスクトップ140以降が対象。ビルド手順は不要。Firefoxで通常の永続インストールを行うにはMozilla署名済みアドオンが必要だが、このリポジトリには署名済みパッケージが含まれない。拡張の設定にAPIキーを保存して利用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得する。Chromeでは chrome://extensions でDeveloper modeを有効にし、Load unpackedからフォルダを選ぶ。Firefoxでは about:debugging#/runtime/this-firefox を開き、Load Temporary Add-onからmanifest.jsonを選ぶ。設定画面でTypeSafe APIキーを登録し、必要ならOpenAI APIキーも設定して保存する。Xの作成画面を開き、下書きを入力すると約1.2秒後に自動評価される。手動実行はCheckボタンまたは⌘⇧V / Ctrl+Shift+V。

## 変更履歴

- 2026-12-26: 初回登録
