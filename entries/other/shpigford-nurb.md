---
name: "nurb"
genre: "other"
url: "https://github.com/Shpigford/nurb"
repo: "Shpigford/nurb"
license: "unknown"
stars: 717
language: "Python"
created: "2026-07-25"
updated: "2026-12-13"
forks: 79
open_issues: 5
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 55106
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、Windows/Linuxではモデルコードがユーザーアカウントのファイル・ネットワーク権限で実行される。macOSではネットワーク等を制限した環境で実行される。README記載の機能・性能は独立に実測していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/dextune/status/2121445767944835163"]
fetched_at: "2026-12-13T11:18:05.506962+00:00"
---

# nurb

## 出来ること

- READMEでは、自然言語で3Dプリント部品を記述してCADを生成し、ライブビューアーで確認しながらスライダーやテキスト入力で調整できると説明されている。3MF、STLなどへの出力、プリント可能性チェック、複数部品のプロジェクトや組立の管理にも対応すると記載。これらはREADMEの製品説明であり、独立実測ではない。

## 目的・背景

- 既に利用しているAIをCAD作成のパートナーとして使い、3Dプリント用部品を設計するアプリとして紹介されている。部品のモデリング、チェック、ビューアー、出力はローカルで動作し、AIはクラウドで動くとREADMEに記載されている。

## 依存関係

- READMEには、AI利用にClaude Code、Codex、Antigravity、Cursor、Grokなどを利用できるとある。AIによる設計にはインターネット接続が必要。個別のライブラリ依存関係はREADMEに記載がない。

## 実行条件

- README記載の配布物を開いて初回セットアップする。macOSはApple silicon版とIntel版、Windowsは64-bit Windows 10/11、Linuxは64-bit Ubuntu 22.04以降相当のAppImageまたは.debが案内されている。Windows版とLinux版はベータ扱い。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、対応OS向けの配布物をダウンロードして起動し、作りたい部品を平易な言葉で入力すること。生成中はビューアーで確認でき、必要ならスライダー等で調整し、3MFをクリックして出力する。

## 変更履歴

- 2026-12-13: 初回登録
