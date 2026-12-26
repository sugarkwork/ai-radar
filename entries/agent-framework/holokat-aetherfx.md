---
name: "AetherFX"
genre: "agent-framework"
url: "https://github.com/holokat/AetherFX"
repo: "holokat/AetherFX"
license: "MIT"
stars: 31
language: "Python"
created: "2026-09-17"
updated: "2026-09-20"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3821
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132762595996381251"]
fetched_at: "2026-12-26T10:22:57.892885+00:00"
---

# AetherFX

## 出来ること

- MCP経由でエージェントがゲーム向けエフェクトを作成し、レンダープレビューを見ながら修正できます。ローカルのブラウザスタジオで既存エフェクトをプレビューし、スライダーや再生速度を調整してJSONとして保存できます。Flipbookやデータパッケージへのエクスポートに対応し、READMEではUnreal Engine 5.8向けプラグインも案内されています。UnityとGodotはランタイム未実装で、現時点ではFlipbookを使う案内です。これらはREADMEの説明で、独立した実機検証はしていません。

## 目的・背景

- ゲームVFXをエージェントが作成できるよう、型付きの構成要素、プレビュー、反復編集、エフェクトライブラリを提供するプロジェクトです。READMEは、エフェクトを小さなJSONファイルとして扱い、スタジオ・エクスポート・ゲーム内で同じシミュレーションを使う設計を説明しています。

## 依存関係

- README記載の導入要件はCMake、C++20コンパイラ、Python 3.10以降です。スタジオ用Python依存関係は `python[studio]` としてインストールします。

## 実行条件

- READMEのQuick startでは、リポジトリをcloneし、CMakeのdefaultプリセットでビルド後、Python仮想環境を作って `python[studio]` をインストールし、`aetherfx-studio` を起動します。スタジオはローカルでブラウザから利用する説明です。エージェント連携は、スタジオ起動後にMCPクライアントを接続します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：
```bash
git clone https://github.com/holokat/AetherFX.git
cd AetherFX
cmake --preset default && cmake --build --preset default
python3 -m venv python/.venv && python/.venv/bin/pip install -e 'python[studio]'
python/.venv/bin/aetherfx-studio
```
スタジオ起動後、MCPクライアントを接続してエージェントにエフェクト作成を依頼します。

## 変更履歴

- 2026-12-26: 初回登録
