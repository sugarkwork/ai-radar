---
name: "concept-to-godot-pixel-scene"
genre: "other"
url: "https://github.com/dominonotesexpert/concept-to-godot-pixel-scene"
flags: ["unverified"]
risk_notes: "READMEの画素一致率・処理時間・GPU検証結果は作者の報告。独立した再現性は未確認。投稿にある月光・影・法線の具体的な測定値は添付READMEの範囲では確認できない。"
repo: "dominonotesexpert/concept-to-godot-pixel-scene"
stars: 13
forks: 1
open_issues: 0
size_kb: 52376
language: "Python"
created: "2026-12-03"
updated: "2026-12-07"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/BeyondTheBoxCN/status/2136100598919369176"]
fetched_at: "2026-12-25T00:54:51.695687+00:00"
---

# concept-to-godot-pixel-scene

## 出来ること

- 静止画を基に、移動可能なオブジェクト、昼夜の照明、植生や水面の動きなどを備えた2Dシーンを組み立てる。Godot用のEnvironment.tscnと個別オブジェクトの.tscnを生成する構成。任意のPlayableDemo.tscnも用意されている。

## 目的・背景

- AI生成画像の混色や不均一な画素、地形を巻き込むアニメーション、オブジェクト移動後の背景欠損に対処する。作者はマスクの分離、パレット固定、地形領域の分離を採用していると説明する。

## 依存関係

- Python 3.10以上とPillow、Godot 4.3以上。READMEではCodex DesktopまたはClaude Codeを使う手順を掲載。AI生成画像向けにRetro-Diffusion/pixel-art-fixerを強く推奨している。Claude Codeの手順では画像処理用のOpenAI APIキーを利用する。

## 実行条件

- READMEはGodot 4.7.2のgl_compatibilityとforward_plusでの確認を作者報告として記載。Codex Desktopのhost_native手順では外部OpenAI Images APIキーは不要とされる。PythonとGodotがPATHにない場合は実行ファイルの場所を指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codex Desktopではリポジトリを ~/.codex/skills/concept-to-godot-pixel-scene に実ディレクトリとしてコピーする。新しいセッションで空のプロジェクトフォルダーを開き、コンセプト画像を添えて $concept-to-godot-pixel-scene をhost_nativeモードで呼び出す。画像がなければ参照テンプレートを使った640×360の画像生成を依頼できる。Claude Codeでは ~/.claude/skills/ にコピーし、プロジェクト内の.gitignore対象の.env.localにAPIキーを設定する手順が示されている。

## 変更履歴

- 2026-12-25: 初回登録
