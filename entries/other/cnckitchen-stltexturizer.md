---
name: "BumpMesh (CNCKitchen/stlTexturizer)"
genre: "other"
url: "https://github.com/CNCKitchen/stlTexturizer"
repo: "CNCKitchen/stlTexturizer"
license: "unknown"
stars: 1110
language: "JavaScript"
created: "2026-03-17"
updated: "2026-12-12"
forks: 274
open_issues: 24
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 92
size_kb: 29567
archived: false
flags: ["unverified"]
risk_notes: "READMEでは「17 languages」と記載されていますが、UI説明は英語・ドイツ語の自動検出とされており、実際の対応言語一覧はこの資料だけでは確定できません。リポジトリのライセンスは取得済みメタデータで不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132240725526118459"]
fetched_at: "2026-12-26T21:51:22.385072+00:00"
---

# BumpMesh (CNCKitchen/stlTexturizer)

## 出来ること

- 3Dメッシュに表面変位テクスチャを適用し、変位を焼き込んだバイナリSTLとして書き出すブラウザーツールです。STL、OBJ、3MF、STEP/STPを読み込め、テクスチャの投影方式や大きさ・位置・回転・振幅を調整できます。内蔵テクスチャは101種で、カスタム画像やideaMakerの`.texture`ファイルも読み込めます。テクスチャレイヤーは最大4つで、マスク、面へのペイント、適応的細分化、QEM簡略化、メッシュ診断などを備えるとREADMEに記載されています。

## 目的・背景

- インストールなしでブラウザーからメッシュ表面にテクスチャ由来の凹凸を加え、スライス用のSTLを作る用途としてREADMEで説明されています。処理はブラウザー内で行われ、データはサーバーへアップロードされないとの記述があります。これはREADMEの説明であり、独立した通信検証はしていません。

## 依存関係

- READMEで明記されている形式処理の依存先は、OBJ読み込みのThree.js OBJLoader、3MFのZIP展開に使うfflate、STEP/STPのブラウザー内テッセレーションに使うmeshStepです。個別のバージョンや全依存関係は添付READMEから確認できません。

## 実行条件

- READMEは、現代的なChrome、Edge、Firefox、Safariでの利用を案内しています。`index.html`を開いて使う手順が記載されています。STEP/STP読み込みはmeshStepによるブラウザー内テッセレーションと説明されています。特定のブラウザー版、必要メモリ、OS別条件はREADMEに記載がありません。

対応言語: READMEには「17 languages」とあるが、具体的な言語一覧は添付範囲で確認できない。（出典: https://github.com/CNCKitchen/stlTexturizer）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `index.html`を現代的なブラウザーで開きます。
2. STL、OBJ、3MFなどのモデルを画面へドロップするか、読み込み操作を行います。
3. サイドバーからテクスチャを選び、投影方式、UVスケール、オフセット、回転、振幅を調整します。
4. 必要に応じて角度マスクやペイントで対象面を指定します。
5. Export STLを選び、変位を焼き込んだSTLをダウンロードします。

## 変更履歴

- 2026-12-26: 初回登録
