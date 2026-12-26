---
name: "Hermes Quality Router"
genre: "agent-framework"
url: "https://github.com/JediPieHut/hermes-quality-router"
repo: "JediPieHut/hermes-quality-router"
license: "MIT"
stars: 11
language: "Python"
created: "2026-12-12"
updated: "2026-12-17"
forks: 1
open_issues: 3
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 1222
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2132687212470804569"]
fetched_at: "2026-12-26T14:00:08.565584+00:00"
---

# Hermes Quality Router

## 出来ること

- Hermesの会話で、タスクの役割やモードに応じてサブエージェントへモデルを割り当てる。READMEでは9種類の役割、Auto・Everyday・Professional・Exceptionalの4モード、利用枠に応じた振り分け、フォールバック、デスクトップでの実行履歴表示などを説明している。

## 目的・背景

- READMEによると、長いエージェント会話の途中でモデルを切り替えると会話全体を再送する必要があり、情報の欠落や費用増につながるため、主モデルを維持して個々のタスクを適したモデルへ委譲する目的で作られた。作者は合成リクエスト120件でルールを比較し、変更案はラベル一致が増えた一方、言い換えた同一依頼への選択の一貫性が下がったため、既定ルールには採用しなかったと報告している。これはREADME記載の作者によるテスト報告で、独立検証ではない。

## 依存関係

- README記載の導入条件はHermes Agent 1.0.2以降、LinuxまたはmacOS、Git、Python 3、`delegate_task`の有効化。プラグインはHermesと同じ権限で動作すると案内されている。モデル利用にはHermes側で設定したプロバイダーが必要。

## 実行条件

- 既定プロファイルではREADMEが案内するv0.2.2のソースを確認し、タグのコミットSHAを取得してそのSHAを指定してインストールする手順がある。続けて`setup_quality_router.py --enable-backend`を実行する。導入後はHermesを再起動し、新しいチャットで`/quality`を入力する。独自プロバイダーを使う場合は設定例を`config.yaml`へ統合し、認証情報をHermesで設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の手順例は、`sha=$(git ls-remote --exit-code https://github.com/JediPieHut/hermes-quality-router.git refs/tags/v0.2.2 | cut -f1)`でタグのSHAを取得し、`hermes plugins install JediPieHut/hermes-quality-router --ref "${sha:?Release tag not found}" --enable`で導入する。その後、`python3 "${HERMES_HOME:-$HOME/.hermes}/plugins/quality-router/setup_quality_router.py" --enable-backend`を実行する。利用時はチャットで`/quality professional`などを指定できる。READMEはカスタム有料APIのルートに既定の上限がないと説明している。

## 変更履歴

- 2026-12-26: 初回登録
