---
name: "aibrush"
genre: "image-gen"
url: "https://github.com/neokrasav4ik/aibrush"
flags: ["unverified"]
risk_notes: "投稿にあるCPU動作、LLMの別途必要性、筆跡再生・部分修正・高さマップ出力は、提供されたREADMEでは確認できません。READMEが説明する機能・手順の範囲で掲載しています。"
repo: "neokrasav4ik/aibrush"
stars: 190
forks: 40
open_issues: 0
size_kb: 59162
language: "Python"
created: "2026-11-16"
updated: "2026-12-20"
archived: false
license: "AGPL-3.0"
commits_30d: 13
commits_90d: 50
commit_cadence: "weekly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2124981042784489884"]
fetched_at: "2026-12-27T18:01:25.455155+00:00"
---

# aibrush

## 出来ること

- Pythonから油絵風の描画を行うエンジン。READMEは、筆の毛・絵の具・筆圧を使って各ストロークを構成すると説明しています。絵画制作時の方針として、描き始める前に構図や筆の使い方を言語化する、ストロークごとに意図を持たせる、部分で複数案を試して目視で判断する、といった助言を掲載しています。これらはREADME記載の説明・助言であり、独立した性能評価ではありません。

## 目的・背景

- READMEは、画像との差分を埋める自動処理に頼ると、制作者の判断が薄れた塗り絵状の結果になり得ると述べ、制作者が先に絵作りを決めてからエンジンを使う方針を勧めています。これは作者側の制作上の主張です。

## 依存関係

- README記載の必須要件はPython 3.10以降、NumPy、SciPyです。例を使う場合はPillowも必要で、READMEは`pip install -r requirements.txt`を案内しています。

## 実行条件

- READMEに記載された実行条件はPython 3.10以降とNumPy、SciPyです。例にはPillowが必要です。OS、GPU、LLMの要否は提供されたREADMEでは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは、利用方法の案内として`движок/README_ПОЛЬЗОВАНИЕ.md`を参照し、リファレンスとして`движок/СПРАВОЧНИК.md`および`движок/справочник/`を案内しています。最初の描画では、構図・描画順・各領域に使う筆・筆の方向・絵の具の厚み・境界の硬さを先に決めること、全体に適用する前に一部分で複数案を試すことを勧めています。README内の助言に基づく手順であり、実用性・再現性は独立確認されていません。

## 変更履歴

- 2026-12-27: 初回登録
