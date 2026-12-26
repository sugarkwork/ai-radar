---
name: "Muse Harness — Blender add-on"
genre: "agent-framework"
url: "https://github.com/biomathcode/meta_blender_ai_plugin"
repo: "biomathcode/meta_blender_ai_plugin"
license: "unknown"
stars: 1
language: "Python"
created: "2026-11-03"
updated: "2026-11-04"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 619
archived: false
flags: ["unverified"]
risk_notes: "Meta Model APIの料金、恒常的な無料枠、利用上限、アカウント・支払い条件は、添付READMEでは確認できません。READMEはBlender 4.2以降を要件とし、5.4でテスト済みと記載しています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Maxdkhye/status/2132112003611406717"]
fetched_at: "2026-12-26T23:39:40.584163+00:00"
---

# Muse Harness — Blender add-on

## 出来ること

- 公式READMEによると、Blender内でMeta Model APIを使ったAIテクスチャ生成、Muse Sparkエージェントとのチャット、SAM 3.1によるGaussian splatの分割ができます。Modalを設定すると、シーンのカメラを使った静止画・アニメーションのクラウドレンダリングも利用できます。テクスチャ生成は画像生成として説明されており、完全なPBRマテリアルや完成したゲーム用アセットの自動生成を保証する記載はありません。

## 目的・背景

- Blenderを離れずに、テクスチャ生成、マテリアルやGeometry Nodesの操作、エージェントチャット、splat処理、クラウドレンダリングを利用するアドオンとしてREADMEで紹介されています。投稿者は、AIを3D制作環境へ組み込むことで独立系ゲーム開発者の制作に役立つ可能性を述べていますが、コスト削減効果は独立確認されていません。

## 依存関係

- テクスチャ生成・チャット・splat分割にはMeta API keyとインターネット接続が必要です。クラウドレンダリングには別途Modalアカウント、トークン、Modal CLIが必要です。READMEはローカルGPU、CUDA、モデル重みのダウンロードは不要としています。

## 実行条件

- README記載の要件はBlender 4.2以降で、Blender 5.4でテスト済みです。splatの読み込みは5.3以降、splat分割は5.4のpoint-delete経路が必要とされています。AIモデルはクラウドで実行されます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：配布zip `muse_ai_texture.zip` をBlenderの Edit → Preferences → Add-ons → Install from Disk… からインストールし、Muse Harnessを有効化します。Meta API keyをアドオン設定に入力した後、3D ViewportでNキーからMuse Harnessタブを開き、メッシュを選択してプロンプトを入力しGenerate Textureを実行します。クラウドレンダリングを使う場合のみModal CLIとアカウント・トークンを追加設定します。

## 変更履歴

- 2026-12-26: 初回登録
