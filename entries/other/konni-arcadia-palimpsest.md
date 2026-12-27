---
name: "Palimpsest"
genre: "other"
url: "https://github.com/konni-arcadia/palimpsest"
repo: "konni-arcadia/palimpsest"
license: "AGPL-3.0"
stars: 68
forks: 4
open_issues: 1
size_kb: 917
language: "Python"
created: "2026-12-01"
updated: "2026-12-10"
archived: false
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "READMEはプレリリースで、作者が少数の環境でテストした段階と説明している。翻訳品質や環境ごとの実用性は独立確認されていない。Anthropic APIは画面ごとの従量課金と記載されるが、具体的な料金は不明。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TheEmporium83/status/2132037001842974756"]
fetched_at: "2026-12-27T02:48:31.335207+00:00"
---

# Palimpsest

## 出来ること

- 公式READMEによると、RetroArchのlibretro wrapper coreとしてゲーム本来のcoreを読み込み、ゲーム画面内の日本語テキストを消して翻訳文を同じ位置に描画する。翻訳はRetroArchのシェーダー適用前に合成される。画面単位の記憶、用語集、スクロールするテキストへの追従、自動翻訳モードも説明されている。翻訳元は日本語のみ。

## 目的・背景

- 未翻訳の日本語レトロゲームを、別の翻訳パッチなしで遊びながら読めるようにするプロジェクト。ゲーム画面を翻訳時にAnthropicへ画像として送り、直近のセッション文章も併せて読み取りと翻訳に使うとREADMEに記載されている。

## 依存関係

- RetroArchと対象ゲーム用のcoreが必要。翻訳にはClaudeが必須で、Anthropic APIキー（画面ごとの課金）またはClaude Code経由のClaudeサブスクリプションを利用する。ローカルモデルは一部画面に参加できるが、全画面の代替にはならないとREADMEにある。配布版の初回起動時はuv、Python、ライブラリをリリースフォルダー内に導入する。

## 実行条件

- README記載の対応環境はApple Silicon搭載macOS、x86-64のWindowsおよびLinux。GPU描画（OpenGL/Vulkan）のcoreでは翻訳されず、ソフトウェアレンダラーが必要。画面ごとの初回翻訳はREADME上の目安で約2〜4秒。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語は翻訳元として対応。READMEの既知の制限では翻訳元言語は日本語のみ。翻訳先としての日本語対応はREADMEから確認できない。（出典: https://github.com/konni-arcadia/palimpsest）

## 最短手順

- 1. GitHub ReleasesからOS用配布物を取得して展開する。2. 配布物のcoreフォルダーにあるOS別のPalimpsest coreをRetroArchのcoresフォルダーへコピーする。3. `start.command`、`start.bat`、または`./start.sh`で起動し、ブラウザー設定画面でAPIキーまたはサブスクリプションと翻訳先言語を設定する。4. RetroArchでゲームをPalimpsest coreから起動する。

## 変更履歴

- 2026-12-27: 初回登録
