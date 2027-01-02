---
name: "AI Level Designer"
genre: "coding-agent"
url: "https://github.com/TaaroBravo/ai-powered-level-designer"
repo: "TaaroBravo/ai-powered-level-designer"
license: "MIT"
stars: 5
language: "C#"
created: "2025-10-05"
updated: "2025-10-06"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 87722
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2138916134879420836"]
fetched_at: "2027-01-02T08:37:02.017435+00:00"
---

# AI Level Designer

## 出来ること

- Unity Editor内で、自然言語のレベル指示とゲームプロファイルをOpenAI APIまたはローカルOllamaモデルに送り、`layout_v1` JSON形式のレイアウトを生成する。生成結果をスキーマとカタログ制約で検証・調整し、Prefabを配置してシーンを構築する。READMEは3Dアリーナとタワーディフェンス用グリッドのプロファイル、グリッド座標とワールド座標に対応すると説明している。

## 目的・背景

- AI支援による手続き的なレベル作成をUnity Editor内で行うための拡張。複数のゲームプロファイルでPrefabカタログ、座標空間、配置上限を設定できる。

## 依存関係

- README記載の生成バックエンドはOpenAI APIまたはOllama。OpenAI APIキーまたはローカルOllamaエンドポイントを`AIConfig`に設定する。

## 実行条件

- READMEのUnityバッジはUnity 6000.0.36f1を示す。Unityプロジェクトの`Assets/`にフォルダを配置し、必要なフォルダを用意して、EditorのTools → AI Level Designerから設定・プロファイルを選択して使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをUnityプロジェクトの`Assets/`へ配置し、`AIConfig`にOpenAI APIキーまたはOllamaエンドポイントを設定する。EditorでTools → AI Level Designerを開き、AI ConfigとArena3DまたはTowerDefenseのプロファイルを選択、自然言語で指示してGenerate Layoutを実行し、生成結果を確認してBuild Sceneを押す。READMEには12×8グリッド、S字経路、経路脇の6〜8個のタワー枠を指定する例がある。

## 変更履歴

- 2027-01-02: 初回登録
