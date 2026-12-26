---
name: "Jev Hold'em"
genre: "agent-framework"
url: "https://github.com/lawsirlawsir-png/jev-holdem"
repo: "lawsirlawsir-png/jev-holdem"
license: "unknown"
stars: 4
language: "JavaScript"
created: "2026-11-17"
updated: "2026-11-17"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 36
archived: false
flags: ["unverified"]
risk_notes: "リポジトリにライセンスファイルまたは明示的なライセンス情報が見当たらず、利用条件は不明。README記載の機能は作者の説明で、独立した実機検証は未実施。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124133334456373652"]
fetched_at: "2026-12-26T14:10:44.057396+00:00"
---

# Jev Hold'em

## 出来ること

- READMEでは、2人対戦のノーリミット・テキサスホールデムを遊べるWebアプリとして説明されている。ローカル側がカード、ハンド評価、ポットオッズ、合法アクションを扱い、Jevの型付き回答をポリシー層がフォールド、チェック、コール、ベット、レイズ、オールイン等へ変換する。APIエラー時はカテゴリベースのローカルヒューリスティックで対局を継続する。これらはREADME上の機能説明で、独立検証はない。

## 目的・背景

- READMEは、Jevを自由会話の相手としてではなく、固定された型付き質問への回答をアプリ内ロジックで合法なアクションに変換する対戦相手として構成していると説明する。

## 依存関係

- README記載のホスティング・モデル実行環境はEdgeOne PagesおよびEdgeOne Makers Models。環境変数としてAI_GATEWAY_BASE_URLとAI_GATEWAY_API_KEYが必須とされている。

## 実行条件

- READMEのDeploy手順はEdgeOne Pagesへのデプロイを案内し、環境変数AI_GATEWAY_BASE_URLとAI_GATEWAY_API_KEYを必須としている。ローカル実行の具体的なコマンドやNode.js等のバージョン条件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEでは、EdgeOne PagesのDeployリンクからデプロイし、AI_GATEWAY_BASE_URLとAI_GATEWAY_API_KEYを設定する手順が示されている。ページを開くと対局が始まり、Jevの手番ごとに現在のテーブル状態を含むSystemOneリクエストを送ると説明されている。

## 変更履歴

- 2026-12-26: 初回登録
