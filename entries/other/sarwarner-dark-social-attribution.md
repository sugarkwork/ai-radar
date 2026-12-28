---
name: "dark-social-attribution"
genre: "other"
url: "https://github.com/sarwarner/dark-social-attribution"
repo: "sarwarner/dark-social-attribution"
license: "Unlicense"
stars: 16
language: "Python"
created: "2026-12-05"
updated: "2026-12-05"
forks: 3
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 29
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: GitHub APIの取得値はUnlicenseだが、READMEはライセンスファイルが含まれていないと記載しており、ライセンス状況に食い違いがある。 READMEはライセンスファイルが未収録と記載していますが、GitHub APIの取得値はUnlicenseです。ライセンスの実際の適用状況は資料間で確定できません。README自身も相関は因果の証明ではなく、出力は確率的な帰属ウィンドウと説明しています。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Ryrenz/status/2130967017968542093"]
fetched_at: "2026-12-28T02:01:09.049093+00:00"
---

# dark-social-attribution

## 出来ること

- 時刻付きの投稿・トラフィック等のデータを照合し、異常スパイク候補、投稿からスパイクまでの時間差、帰属確度スコア、dark-lift deltaを算出する。READMEはUTM帰属が過少になりうる流入の推定を用途として説明している。相関は因果の証明ではなく、出力は確率的な帰属ウィンドウ。

## 目的・背景

- X、Discord、Telegram、非公開Slack、ニュースレター、ポッドキャスト等からの流入は、リンクの欠落やアプリ内ブラウザー、後日の直接検索などでUTM計測に現れにくい場合がある、というREADMEの問題設定に基づく。

## 依存関係

- READMEによるとスクリプトはPython標準ライブラリのみを使用し、pandasは不要。

## 実行条件

- READMEはClaude CodeのターミナルアプリまたはVS Code拡張での利用を推奨。プロジェクトディレクトリ内のCSV/JSONを読み、Pythonスクリプトを実行し、中間レポートをローカル作業ディレクトリへ書き出す構成。Claude Desktopやclaude.aiでは完全なパイプラインを保証できないと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ内でClaude Codeを開き、`/dark-social-attribution`を呼び出す。手動実行する場合は`.claude/skills/dark-social-attribution`へ移動し、README記載の順に`python3 scripts/correlate_spikes.py`、`python3 scripts/lag_estimator.py`、`python3 scripts/confidence_score.py`を実行する。READMEの例では最初にトラフィックCSVからスパイクJSONを作成し、投稿CSVと照合した後、イベント・ブランド検索データを加えてレポートと共有用Markdownカードを出力する。

## 変更履歴

- 2026-12-28: 初回登録
