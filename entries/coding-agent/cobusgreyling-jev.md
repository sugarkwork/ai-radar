---
name: "Jev Showcase — TypeSafe System One, not chat"
genre: "coding-agent"
url: "https://github.com/cobusgreyling/Jev"
repo: "cobusgreyling/Jev"
license: "MIT"
stars: 144
language: "Python"
created: "2026-09-19"
updated: "2026-12-06"
forks: 31
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 6
size_kb: 376
archived: false
flags: ["unverified"]
risk_notes: "README記載の価格・遅延・性能比較は独立確認していません。API利用条件、無料枠、利用上限、アカウント・キー・カード要件はこの資料では確認できません。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/GitTrend0x/status/2130656319111671880"]
fetched_at: "2026-12-10T12:28:13.324900+00:00"
---

# Jev Showcase — TypeSafe System One, not chat

## 出来ること

- READMEによると、TypeSafe JevのChoice・Score・Noulを使った構造化判断と複数質問の並列実行を示すラボ、サンプル、エージェント向けスキル、TypeScriptハーネスCLIを提供します。READMEはJevをチャットモデルではなく関数呼び出しとして説明し、自由文生成や画像・音声・動画入力には対応しないと記載しています。

## 目的・背景

- 作者は、公式ドキュメントで見落とされやすい点をインタラクティブなラボと例で示す非公式のオペレーター向け補助資料として位置づけています。TypeSafe公式製品ではなく、typesafe-sdkの代替ではないとREADMEに明記されています。

## 依存関係

- READMEに記載されたPythonラボの手順ではPython 3とrequirements.lockを使います。別途、TypeScriptハーネスCLIはpackages/jsからインストールすると説明されています。

## 実行条件

- Pythonラボは仮想環境を作成し、依存関係をインストールしてからapp.pyを起動する手順です。オフライン用の画面・例は利用でき、ライブ判定にはTypeSafe APIキーが必要とREADMEに記載されています。Docker起動手順もあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`git clone https://github.com/cobusgreyling/Jev.git`、`cd Jev`、`python3 -m venv .venv && source .venv/bin/activate`、`pip install -r requirements.lock`、`python app.py`。起動後の公開先URLは提供資料内で省略されています。

## 変更履歴

- 2026-12-10: 初回登録
