---
name: "lmsk"
genre: "coding-agent"
url: "https://github.com/HugoLopes45/lmsk"
repo: "HugoLopes45/lmsk"
license: "MIT"
stars: 5
language: "TypeScript"
created: "2026-11-09"
updated: "2026-12-21"
forks: 0
open_issues: 4
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 61
size_kb: 969
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・検出ルール数・動作説明は作者による説明で、独立した実機検証は未確認。検出されない形式の秘密、画像・PDF・署名データ、ツールや応答の一部などに制限がある。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124035114074046702"]
fetched_at: "2026-12-26T10:16:09.944817+00:00"
---

# lmsk

## 出来ること

- READMEによると、lmskはClaude Codeではローカルプロキシ、piでは拡張機能として動作し、モデルへ送るリクエスト内で検出したAPIキー、パスワード、トークン、メールアドレスなどを偽値に置換する。対応するファイル・シェルツールの呼び出しでは完全一致する偽値を元の値に戻し、読み取る返信にも条件付きで元の値を戻すと説明されている。保護対象パスへのアクセスを拒否するツールもある。作者は280 detection rulesと記載している。

## 目的・背景

- コーディングエージェントにログや設定を扱わせる際、検出した機密値をモデルへ送るリクエストで置換しつつ、周辺の文脈を保つことを目的としている。これはREADMEに記された作者の説明であり、漏えい防止を保証するものではない。READMEは、既知形式でもキー名でも検出できない値、画像・PDF・署名データ、スクリプトが直接読む保護ファイルなどの限界を挙げている。

## 依存関係

- READMEに記載された導入方法は、Claude Codeが `npm install -g @hugolopes45/lmsk`、piが `pi install npm:@hugolopes45/lmsk`。Node.js要件はClaude Code向けの記述としてNode.js 22.19+。その他の依存関係は提示されたREADME本文からは確認できない。

## 実行条件

- Claude Code向けはmacOSまたはLinux、Node.js 22.19+、Claude Code 2.1.295+が必要とREADMEにある。pi向けには同README本文でOSやバージョン要件の記載を確認できない。READMEはローカル動作、モデル・アカウント不要、テレメトリなしと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Code: `npm install -g @hugolopes45/lmsk` の後に `lmsk install claude` を実行し、Claude Codeのセッションを再起動して通常どおり利用する。READMEによると、lmskの更新後はインストールコマンドを再実行する。pi: `pi install npm:@hugolopes45/lmsk` を実行し、piを起動するか開いているpiで `/reload` を入力する。

## 変更履歴

- 2026-12-26: 初回登録
