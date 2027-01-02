---
name: "V2Fun AI 3D"
genre: "agent-framework"
url: "https://github.com/V2Fun-Research/v2fun-ai-3d"
repo: "V2Fun-Research/v2fun-ai-3d"
flags: ["unverified"]
risk_notes: "READMEの説明に基づく機能・手順です。独立した実機検証は確認していません。リモート生成にはV2Fun APIキーとクレジットが必要と記載されていますが、料金額や利用条件の詳細は添付READMEからは確認できません。"
stars: 8
forks: 6
open_issues: 0
size_kb: 124
language: "Python"
created: "2026-09-16"
updated: "2026-09-20"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2138938287377006802"]
fetched_at: "2027-01-02T08:36:40.028011+00:00"
---

# V2Fun AI 3D

## 出来ること

- 参照画像または既存モデルをもとにパーツを計画し、Three.js上で組み立てるCodex用スキルです。規則的な形状は手続き型ジオメトリ、人物・動物・複雑な折り目などはV2Funのテクスチャ付きメッシュ生成、適した箇所は既存素材の再利用で作る構成を説明しています。READMEではGLBと編集可能なThree.jsソースを成果物として挙げています。

## 目的・背景

- 形状ごとに作成方法を選び、生成パーツとコードで作る構造物を組み合わせる視覚的なメッシュ制作ワークフローです。READMEの記載範囲では、正確なCAD/STEP出力、自動リギング、認証済み印刷用データの準備、動画制作は対象外です。単独のテクスチャリング、リトポロジー、自動リギングも未実装と説明されています。

## 依存関係

- READMEには、Python 3.9以上（ヘルパーは標準ライブラリ）、ローカル3D作業用のNode.js/Three.jsとWebGL対応ブラウザーが必要とあります。Playwrightとsharpは任意で、互換性のある既存依存関係を再利用できます。リモート生成にはV2FUN_API_KEYとV2Funクレジットが必要です。

## 実行条件

- スキルフォルダーを`~/.codex/skills/v2fun-ai-3d/`へ配置し、Codexのローカルスキル機能を使う手順がREADMEにあります。最初に`python3 scripts/v2fun.py region --project /path/to/project`で地域設定を確認し、`doctor`と`models`で環境を確認します。リモート生成を使う場合は、APIキーを実行環境または明示的に選んだローカルJSON設定で渡します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. スキルを配置し、README記載の`doctor`と`models`コマンドで環境を確認。2. 参照画像または既存モデルを添えて、パーツごとの方式選択とAPI呼び出し計画、Three.jsソース付きGLBの作成を依頼。3. 必要なら参照ビューを準備し、計画に沿ってパーツを作成・再利用。4. Three.jsでスケール、軸、接続面、素材を調整。5. 描画結果を確認してGLBを書き出し、空のシーンへ再読込して検証する、という流れです。

## 変更履歴

- 2027-01-02: 初回登録
