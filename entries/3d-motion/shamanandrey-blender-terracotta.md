---
name: "Terracotta for Blender"
genre: "3d-motion"
url: "https://github.com/ShamanAndrey/blender-terracotta"
repo: "ShamanAndrey/blender-terracotta"
license: "GPL-3.0"
stars: 2
language: "Python"
created: "2026-08-02"
updated: "2026-08-03"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3248
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能、費用、テスト数は作者の記載に基づき、独立実測ではない。TripoおよびGoogleの最新料金・クレジット条件はこのREADMEだけでは確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/xueyu1125/status/2131732407040823400"]
fetched_at: "2026-12-27T11:18:01.210227+00:00"
---

# Terracotta for Blender

## 出来ること

- Blender内のノードグラフから、テキストや参照画像によるコンセプト画像生成、複数視点画像生成、Tripoによるテクスチャ付き3Dメッシュ生成、リトポロジー、テクスチャリング、セグメンテーション、リグ、プリセットアニメーション、glTF/FBX/OBJ/USDZ/STL/3MFへの書き出しを行うアドオン。READMEは、ノードを依存順に実行でき、既に結果のあるノードはスキップすると説明している。

## 目的・背景

- AIによる3Dアセット生成と後処理をBlenderの専用Generateワークスペースでノードとしてつなぎ、生成から書き出しまで行うためのアドオン。

## 依存関係

- READMEによると、Blender本体、Tripo APIキー、Google APIキーが必要。Tripoの3D生成はTripoクレジット課金、Google画像生成は利用者自身のGoogleアカウントで課金される。画像モデルにはGoogle側でbilling有効化が必要で、Free tierではquota errorsになると記載。別途のBlenderアドオン依存は不要と説明されている。

## 実行条件

- Blender 4.0以上。zipをBlenderのPreferences → Add-ons → Installから導入して有効化し、Generateワークスペースを開く。APIキーはBlenderのpreferencesに保存され、.blendファイルには書き込まれないとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `terracotta.zip`をダウンロードするか、README記載の`python3 tools/build_zip.py`でビルドする。2. Blender 4.0以上でPreferences → Add-ons → Installからzipを選び、Terracottaを有効化する。3. Generateワークスペースを開く。4. ノードエディターの鍵アイコンまたはAccountノードからTripoとGoogleのAPIキーを設定する。5. ノードを接続して実行する。各ボタンに実行前の費用が表示されると作者は説明している。

## 変更履歴

- 2026-12-27: 初回登録
