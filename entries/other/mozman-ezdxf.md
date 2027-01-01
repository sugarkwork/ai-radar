---
name: "ezdxf"
genre: "other"
url: "https://github.com/mozman/ezdxf"
repo: "mozman/ezdxf"
license: "MIT"
stars: 1629
language: "Python"
created: "2017-01-22"
updated: "2026-12-31"
forks: 389
open_issues: 14
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 67180
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138739218814062818"]
fetched_at: "2027-01-01T01:56:01.757572+00:00"
---

# ezdxf

## 出来ること

- PythonでDXF文書を新規作成し、既存文書を読み込み・編集・書き出しできる。ASCII DXFとBinary DXFに対応し、R12、R2000、R2004、R2007、R2010、R2013、R2018は読み書き・新規作成に対応。R13/R14とR12より古い版は読み取り専用で、各々R2000またはR12へ変換される。コマンドラインからDXFの表示、変換、検査、監査もできる。

## 目的・背景

- プログラムからDXF図面を作成・操作するためのPythonパッケージ。DXF内の第三者アプリ由来の内容を保持し、未知のタグは無視しつつ後の編集に備えて保持するとREADMEに記載されている。

## 依存関係

- 基本パッケージの追加必須依存はtyping_extensions、pyparsing、numpy、fontTools。drawingアドオンなどの追加依存は基本インストールに含まれず、アドオンごとのセットアップ資料を参照する。

## 実行条件

- Python 3.11以上。OS非依存とされ、CPythonとpypy3でテスト済み。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install ezdxf` で導入する。例では `import ezdxf`、`ezdxf.new(dxfversion="R2010")` で文書を作成し、`doc.modelspace()` から `add_line` や `add_text` で図形・文字を追加して `doc.saveas("test.dxf")` で保存する。

## 変更履歴

- 2027-01-01: 初回登録
