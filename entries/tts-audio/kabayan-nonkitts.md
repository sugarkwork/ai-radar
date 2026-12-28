---
name: "nonkiTTS"
genre: "tts-audio"
url: "https://github.com/kabayan/nonkiTTS"
repo: "kabayan/nonkiTTS"
license: "MIT"
stars: 0
language: "C"
created: "2026-11-20"
updated: "2026-12-21"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 31596
archived: false
flags: ["unverified"]
risk_notes: "記載された生成速度はREADME上の目安で、独立した実測ではない。こちらでは実機での動作を検証していないため、実用性・再現性は未確認。コードと17声のモデルはMITと記載されているが、辞書や関連素材には別条件があるため、利用前にNOTICE類の確認が必要。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/alfredplpl/status/2137424674741215660"]
fetched_at: "2026-12-28T20:44:07.723763+00:00"
---

# nonkiTTS

## 出来ること

- ブラウザとESP32で動く音声合成。READMEには日本語9声・英語8声を収録し、英語の声は英文を、日本語の声は標準語または関西弁の抑揚で文を読むと記載されています。ブラウザ版には日本語・英語それぞれ3曲の歌も含まれます。

## 目的・背景

- 合成処理を端末内で行い、入力文を送る合成サーバーを不要にする構成として説明されています。リポジトリには利用・改造に必要なファイルがまとまっていますが、学習データ、学習・評価ツール、開発用サーバーは含まれないとのことです。

## 依存関係

- READMEに記載された手元での静的デモ配信手順ではPython 3を使用します。ブラウザからESP32へ書き込む場合はWeb Serial対応のPC版ChromeまたはEdge、HTTPS、USB接続が必要とされています。その他の依存関係はREADME本文だけでは特定できません。

## 実行条件

- ブラウザ版は静的ファイルとして配信できます。READMEの例では `python3 scripts/distribution.py site` の後に `python3 -m http.server 8000 --directory dist` を実行します。ESP32の対象としてAtomS3Rが記載されています。モデル・辞書は対応する組合せが固定され、別のsanoTTS-jpのモデルや辞書をそのまま差し替えられないと説明されています。

対応言語: 音声合成の入力は日本語と英語。英語の声は英文のみを読み、日本語の声は標準語または関西弁の抑揚を選択可能（文は入力どおりに読む）。（出典: https://github.com/kabayan/nonkiTTS）
日本語対応: 日本語入力に対応。日本語の声は9声で、標準語と関西弁の抑揚を切り替え可能。（出典: https://github.com/kabayan/nonkiTTS）

## 最短手順

- README記載の手順は、`git clone https://github.com/kabayan/nonkiTTS.git`、`cd nonkiTTS`、`python3 scripts/distribution.py check` の順です。ブラウザで試す場合はREADME記載のブラウザデモを利用できます。

## 変更履歴

- 2026-12-28: 初回登録
