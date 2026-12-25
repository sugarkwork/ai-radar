---
name: "PSX Texture Prep Lite"
genre: "3d-motion"
url: "https://github.com/caleblunaxd123/psx-texture-prep-lite"
repo: "caleblunaxd123/psx-texture-prep-lite"
stars: 0
forks: 0
open_issues: 0
size_kb: 551
language: "GDScript"
created: "2026-11-13"
updated: "2026-11-13"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 11
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123650043244884132"]
fetched_at: "2026-12-25T09:07:32.484030+00:00"
---

# PSX Texture Prep Lite

## 出来ること

- PNGなどの画像をフォルダー単位で処理し、PS1風のテクスチャをPNGとして出力する。READMEによると、2の累乗サイズへの調整、RGB555または2〜256色のパレットへの減色、4×4 Bayerディザの焼き込みに対応する。元画像は変更せず、エディターのメニューでは既存の出力ファイルをスキップする。メッシュやマテリアルの変換、頂点のスナップ、アフィンテクスチャ処理、フォグには対応しない。

## 目的・背景

- 壁や床などの画像自体に減色とディザを適用し、レトロな質感を試すためのツール。作者はGodot内での一括処理を主な用途としている。看板の小さな文字などは減色後に読みやすさが変わる可能性があるため、壁・看板・床を比較するのが元投稿の提案。

## 依存関係

- READMEの対象環境はGodot 4.7以降で、作者は4.7.2でのテストを記載している。処理APIはGDScriptで利用でき、プラグインを有効化せずにクラスを呼び出すこともできる。追加の外部サービスはREADME上不要。

## 実行条件

- エディターで使う場合はプラグインを有効化する。READMEによると処理はエディターのメインスレッドで同期実行され、大きな画像の一括処理では進捗表示なしで数秒停止する場合がある。作者はエディターメニューを実際のエディターセッションで未確認と記載し、APIとバッチ処理にはテストスクリプトを用意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. addons/psx_texture_prep をプロジェクトの addons/ にコピーする。
2. Project > Project Settings > Plugins で PSX Texture Prep Lite を有効化する。
3. FileSystemで画像フォルダーを右クリックし、Process Folder (RGB555) または Process Folder (16-color palette) を選ぶ。
4. 同階層の <folder>_psx を確認する。再処理時は該当する出力ファイルを削除するか、PsxBatch.process_folder に overwrite: true を渡す。
5. APIのテストは godot --headless --path . --script tests/verify.gd で実行できるとREADMEに記載されている。

## 変更履歴

- 2026-12-25: 初回登録
