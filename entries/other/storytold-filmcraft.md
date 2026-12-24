---
name: "FilmCraft"
genre: "other"
url: "https://github.com/storytold/filmcraft"
repo: "storytold/filmcraft"
license: "Apache-2.0"
stars: 20288
language: "Rust"
created: "2026-09-30"
updated: "2026-12-24"
forks: 7965
open_issues: 2967
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 65348
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: GitHub APIのライセンス表示はApache-2.0だが、READMEのバッジはMIT OR Apache-2.0とする。提示資料だけでは差異の原因や適用条件を確定できない。 GitHub APIのライセンス表示はApache-2.0だが、READMEのバッジはMIT OR Apache-2.0と記載。適用条件はLICENSE本文との照合が必要。README本文の提示範囲では、依存関係や詳細な導入条件を確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2123280109931303331"]
fetched_at: "2026-12-24T16:25:50.258524+00:00"
---

# FilmCraft

## 出来ること

- READMEでは、タイムライン編集、トリム、カラーグレーディング、エフェクト、音声編集、タイトル・字幕、書き出しなどを案内。編集操作は整数tickで計算し、一般的なフレームレートを正確に扱うと説明している。

## 目的・背景

- macOS、Windows、Linux向けのネイティブアプリと、WebAssembly経由のブラウザー利用を想定したノンリニア動画編集ソフト。READMEは、編集操作をアプリとAIエージェントが共有するコマンドとして扱う設計を説明している。

## 依存関係

- 提示されたREADME本文の範囲では、依存関係の具体的な一覧は確認できない。

## 実行条件

- READMEではmacOS、Windows、Linuxでネイティブ実行でき、ブラウザーではWebAssembly経由で利用できると記載。個別のOSバージョンや必要環境は提示範囲で不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの編集手順例：SourceモニターでIn/Outを指定し、`,`で挿入、`.`で上書き。範囲の削除は`;`でLift、`'`でExtract。保存は原子的に行い、自動保存とクラッシュ復旧ジャーナルも備えるとREADMEは説明している。

## 変更履歴

- 2026-12-24: 初回登録
