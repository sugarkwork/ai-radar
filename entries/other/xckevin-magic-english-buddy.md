---
name: "Magic English Buddy"
genre: "other"
url: "https://github.com/xckevin/magic-english-buddy"
repo: "xckevin/magic-english-buddy"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEはライセンスの詳細をLICENSEへ案内していますが、ライセンス本文は今回の資料に含まれず、ライセンス条件は確認できていません。実機での独立検証は行っていません。 GitHub APIでライセンスを確認できていません。"
stars: 926
forks: 163
open_issues: 2
size_kb: 37647
language: "TypeScript"
created: "2025-11-30"
updated: "2026-12-03"
archived: false
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/fhwofjow51260/status/2122311598673125496"]
fetched_at: "2026-12-22T00:12:12.189026+00:00"
---

# Magic English Buddy

## 出来ること

- READMEによると、L1〜L7の90コースを収録した子ども向け英語学習PWAです。読書、朗読と逐語ハイライト、中文翻訳表示、辞書検索、録音して再生する分段練習、听音辨图・単語拼装・句子排序・穴埋めの練習、生词復習に対応すると説明されています。学習記録は端末内に保存され、複数の学習プロフィールを切り替えられるとのことです。これらはREADMEの説明であり、今回独立に動作確認した結果ではありません。

## 目的・背景

- READMEは、読書・跟読・練習・復習を魔法冒険の形でつなぐ、オフライン優先の子ども向け英語学習ツールと説明しています。アカウントやクラウド同期はなく、プロフィールや学習記録は本機で管理すると記載されています。

## 依存関係

- ローカル開発にはNode.js 22.12以上（または20.xの20.19以上）とpnpmが必要とREADMEにあります。音声生成・検証にはuv、Python 3.13、ffmpeg/ffprobeが必要とされています。実行時の外部サービス依存はREADMEに明記されていません。

## 実行条件

- READMEに記載された開発手順は、`pnpm install`、`pnpm dev`です。PWAやオフライン動作の確認には、`pnpm build`の後に`pnpm preview --host 127.0.0.1 --port 4174`を使うよう案内されています。オフライン利用は、製品版を最初にオンラインで開いてキャッシュを完了し、必要な音声パックを設定からダウンロードする手順です。iPhone/iPadではSafariの共有メニューからホーム画面に追加して開く方法を推奨しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発する場合はNode.jsとpnpmを用意し、リポジトリで`pnpm install`、続けて`pnpm dev`を実行します。利用者向けには、アプリを初回オンライン起動してキャッシュを完了し、必要なら「設定 → オフライン音声」から音声パックをダウンロードする手順がREADMEにあります。

## 変更履歴

- 2026-12-22: 初回登録
