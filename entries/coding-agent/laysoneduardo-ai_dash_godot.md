---
name: "AI Dash"
genre: "coding-agent"
url: "https://github.com/LaysonEduardo/ai_dash_godot"
repo: "LaysonEduardo/ai_dash_godot"
license: "MIT"
stars: 0
language: "GDScript"
created: "2026-12-15"
updated: "2026-12-15"
forks: 0
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 310
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとWindowsでテスト済みです。macOSとLinuxは動作が期待されるものの、CLIランチャーは未テストとされています。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134181940165013999"]
fetched_at: "2026-12-22T11:01:18.557618+00:00"
---

# AI Dash

## 出来ること

- READMEでは、Godotエディター内のドックからプロジェクトのシーン、選択ノード、スクリプト、Input Map、直近の実行エラーを扱えると説明されています。スクリプトやリソースの編集、ノードやシーンの作成・変更、シグナル接続、入力アクション設定、ゲーム実行と診断、エディター表示やシーン・モデル・テクスチャのキャプチャに対応するとしています。変更前に承認を求める設定があり、変更は差分付きで提示されるとの説明です。これらはREADME記載の機能で、独立した実機検証結果ではありません。

## 目的・背景

- Godotプロジェクトの文脈をエディター内からAIに渡し、問題の調査や編集を支援するドックとして紹介されています。READMEは、シグナル接続の不備、未設定の入力アクション、Godot 3由来のコード、コンパイルエラーなどを検出対象として挙げています。

## 依存関係

- READMEは「No dependencies」と記載しています。AI利用には、一覧にあるAPIプロバイダー、ローカルのOllama、カスタムのOpenAI互換サーバー、またはClaude Code・Codex CLI・Gemini CLIのいずれかが必要とされています。各プロバイダーのアカウントやキーの詳細条件はREADMEの記載範囲を参照してください。

## 実行条件

- README記載の要件はGodot 4.7以降と、対応するAIプロバイダーまたはCLIです。Windowsでテスト済み、macOSとLinuxは動作が期待されるもののCLIランチャーは未テストとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick start: 1) プロジェクトへ `addons/ia_dash/` をコピー。2) Godotの「Project → Project Settings → Plugins」で「AI Dash」を有効化し、ドックを開く（Ctrl+Alt+Iで切り替え）。3) 初回画面で利用可能なCLI、保存済みAPIキー、起動中のOllamaなどを確認し、準備済みの項目で「Use」を選択します。これは公式READMEに記載された手順であり、ここでは実行確認していません。

## 変更履歴

- 2026-12-22: 初回登録
