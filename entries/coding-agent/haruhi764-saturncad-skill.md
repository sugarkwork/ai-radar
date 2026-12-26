---
name: "SaturnCAD-Skill"
genre: "coding-agent"
url: "https://github.com/Haruhi764/SaturnCAD-Skill"
repo: "Haruhi764/SaturnCAD-Skill"
license: "MIT"
stars: 586
language: "Python"
created: "2026-11-19"
updated: "2026-12-25"
forks: 73
open_issues: 7
commits_30d: 63
commit_cadence: "daily"
commits_90d: 92
size_kb: 6076
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明・検証例は作者による記述。掲載内容から独立した動作確認はしていない。READMEは純Python DXFとWindows版AutoCADを使う原生DWG/PDFの経路を区別し、AutoCAD 2021以降の他バージョンやmacOSの一部経路は未検証としている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2136667471197417674"]
fetched_at: "2026-12-26T18:37:32.697609+00:00"
---

# SaturnCAD-Skill

## 出来ること

- READMEによると、Codex向けの2D CAD作図支援スキルで、編集可能なDXFの生成、既存DXFの局所修正、幾何・寸法・寸法チェーンなどの検査を行う。純PythonのDXF作業はAutoCAD不要。Windows版AutoCADを使う別経路ではDWG保存やPDF出力に対応すると説明されている。

## 目的・背景

- READMEは、図面の見た目だけで判断せず、確認済みの要求と実際の形状・寸法を照合する「証拠駆動」の検査を目的として挙げる。自動検査は専門家による確認の代替ではないとも記載している。

## 依存関係

- READMEではPython 3.10以上を案内。DXF作成はAutoCAD不要。PDFや画像の事前確認にはintake追加依存、原生DWG/PDF出力にはWindows版AutoCADと出図設定が必要と説明されている。

## 実行条件

- READMEの案内では、独立したPython環境にインストールし、`python -m saturncad doctor --workspace .`で環境を確認してから利用する。AutoCADの原生出力はWindows版AutoCADが必要。READMEはAutoCAD 2023の一部サンプルを検証例として挙げ、他バージョンやmacOSの原生経路などには未検証の範囲があるとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリを取得して独立Python 3.10以上の環境にインストールし、`python -m saturncad doctor --workspace .`を実行して環境を確認する流れ。基本作業は入力条件を整理してmanifestを作成し、`build`でDXFを生成、`audit`または`oqa`で検査する。`publish`によるDWG/PDF出力は対応するWindows版AutoCAD環境が必要。

## 変更履歴

- 2026-12-26: 初回登録
