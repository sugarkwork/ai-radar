---
name: "dollkit"
genre: "3d-motion"
url: "https://github.com/king78122/dollkit"
repo: "king78122/dollkit"
flags: ["unverified"]
risk_notes: "README記載の動作確認は作者による報告で、独立再現は未確認。READMEではWindows 11とBlender 5.2.2等で確認し、macOS・LinuxやUnity、Unreal、Godotでの動作は未テストとしている。"
stars: 37
forks: 3
open_issues: 0
size_kb: 861
language: "Python"
created: "2026-12-24"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 9
commits_90d: 9
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138507946187276372"]
fetched_at: "2026-12-31T08:31:12.141983+00:00"
---

# dollkit

## 出来ること

- キャラクターの三面図・四面図・八面図から、身体・頭・髪・衣装・小物を別オブジェクトとして扱う3Dモデルを作る。READMEの説明では、モデルと図面を同じカメラで比較し、画像を見ながら形状を修正する。Blender形式やGLB・FBX等の出力、着せ替え用パーツ、テクスチャ、マニフェストの生成に対応する。

## 目的・背景

- 継続して修正するキャラクター制作を想定したツール。READMEでは、生成モデルによる単一メッシュと比べて衣装の切り替えや部位ごとの色・形状修正を行いやすい一方、詳細なキャラクターでは数時間程度のClaude作業と利用量が必要と説明している。

## 依存関係

- Claude CodeとBlender 4.2以降が必要。セットアップ時にNumPy、SciPy、OpenCV、trimesh、embreexをPyPIから取得し、利用可能なCコンパイラがない場合はZigも取得する。依存物は `~/.cache/dollkit` に配置され、`DOLLKIT_HOME` で保存先を変更できる。`--use-bpy` を使う方法では、README執筆時点でPython 3.13が必要と記載されている。

## 実行条件

- CPUでレンダリングでき、GPUは必須ではないとREADMEに記載。スタイル化されたキャラクター向けで、写実的な人物、ゆるい毛皮、複雑なレースには不向き。髪や布のチェーンボーンは、利用先エンジンのspring bonesまたは事前にベイクしたモーションが必要。READMEの作者報告ではWindows 11、Blender 5.2.2、PowerShell・Git Bash、およびbpy 5.3.1でテスト済み。macOS、Linux、古いBlender、Unity・Unreal・Godotでの出力利用は未テスト。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Claude CodeとBlender 4.2以降を用意する。2. `claude plugin marketplace add king78122/dollkit`、`claude plugin install dollkit@king78122` でプラグインを入れるか、`skills/dollkit` をClaudeのskillsフォルダへコピーする。3. `skills/dollkit/scripts` で `bash setup.sh` または `powershell -ExecutionPolicy Bypass -File setup.ps1` を実行する。4. 例として `bash run.sh example_person.py out/person`（Windowsは `.run.ps1 example_person.py out\person`）を実行する。独自の図面を使う場合は図面をClaudeに添付して、分離したい衣装パーツ等を指示する。

## 変更履歴

- 2026-12-31: 初回登録
