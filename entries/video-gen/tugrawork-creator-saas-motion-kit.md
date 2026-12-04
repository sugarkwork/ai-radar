---
name: "saas-motion-kit"
genre: "video-gen"
url: "https://github.com/tugrawork-creator/saas-motion-kit"
repo: "tugrawork-creator/saas-motion-kit"
license: "unknown"
stars: 315
language: "Python"
created: "2026-09-25"
updated: "2026-10-04"
forks: 28
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 16897
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub APIでunknown。利用・再配布の条件は確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Yarad_ai/status/2126411485404332200"]
fetched_at: "2026-11-28T22:33:50.711165+00:00"
---

# saas-motion-kit

## 出来ること

- ソフトウェア製品向けのプロモーション動画やモーション動画を企画・制作するためのキット。READMEによると、101種類のビジュアルテーマ、24種類のトランジション資料、ストーリーボードの反復を検出する variety audit を備える。参照動画のショット分解ツールや、参照元のクレジット確認も説明されている。

## 目的・背景

- 動画ごとに異なる表現を考える創作プロセスを支援する。READMEは、効果やトランジションを繰り返さず、エフェクトを選ぶ前にメッセージとトーンを決める方針を掲げている。例に登場するAcmeと製品は架空で、数値も創作と明記されている。

## 依存関係

- READMEの説明では、HyperFramesとClaude Codeを使ってプロモーション・モーション動画を制作する。個別ツールの追加依存関係は、提示されたREADMEの範囲では確認できない。

## 実行条件

- READMEにある例では、Pythonで `tools/breakdown.py` を実行し、参照動画ファイルとID・制作者・タイトル・URLを指定する。ツールはショット分解、リズム計測、コンタクトシートとストーリーボード形式の下書きを生成すると説明されている。ほかの機能の実行条件は提示されたREADMEの範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに示された参照動画分析の例は `python tools/breakdown.py launch.mp4 --id 01 --creator "@handle" --title "v2 launch" --url https://x.com/handle/status/…`。ストーリーボードでは参照から借りたショットのメモに `ref:01` を記し、`REFERENCES.md` に制作者とリンクを登録する手順が説明されている。

## 変更履歴

- 2026-12-04: 初回登録
