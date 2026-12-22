---
name: "CADAM"
genre: "other"
url: "https://github.com/Adam-CAD/CADAM"
flags: ["unverified"]
risk_notes: "Claude APIの利用条件と料金は添付READMEの取得範囲では確認できない。生成形状の寸法精度や製造適性は未確認。"
repo: "Adam-CAD/CADAM"
stars: 5533
forks: 682
open_issues: 28
size_kb: 37102
language: "TypeScript"
created: "2025-09-01"
updated: "2026-12-16"
archived: false
license: "GPL-3.0"
commits_30d: 24
commits_90d: 27
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122185393307328949"]
fetched_at: "2026-12-21T13:52:10.574997+00:00"
---

# CADAM

## 出来ること

- READMEによると、自然言語や画像を使った3Dモデル生成、スライダーでの寸法調整、STL・SCAD・DXFへの書き出しが可能。Three.jsによるプレビューとBOSL・BOSL2・MCADライブラリに対応すると説明されている。

## 目的・背景

- ブラウザーでパラメトリックなCADモデルを作成し、寸法を変更するためのWebアプリ。READMEでは寸法変更時にAIによる再生成を省けると説明されている。

## 依存関係

- READMEにはReact、Supabase、OpenSCAD WebAssembly、Three.jsが記載されている。

## 実行条件

- ライブデモはインストール不要とされる。Node.jsのバッジには20.19以上または22.12以上と記載。ローカル起動手順の全文は取得範囲に含まれていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- https://adam.new/cadam を開き、作りたい形状を英語で記述するか画像を入力する。生成後にプレビューを確認し、寸法スライダーで調整してSTL・SCAD・DXFから形式を選んで書き出す。

## 変更履歴

- 2026-12-22: 初回登録
