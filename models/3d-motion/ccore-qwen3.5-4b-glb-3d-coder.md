---
name: "CCORE Qwen3.5-4B-GLB-3D-Coder"
genre: "3d-motion"
url: "https://huggingface.co/ccore/Qwen3.5-4B-GLB-3D-Coder"
model: "ccore/Qwen3.5-4B-GLB-3D-Coder"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "配布元の説明では、生成結果に再試行やコード修正が必要な場合があり、ブラウザ表示とエクスポート後の素材でマテリアル・照明・アニメーションが異なることがある。生成品質の独立検証は未確認。"
downloads: 57690
likes: 358
created: "2026-11-01"
updated: "2026-11-06"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ai_hakase_/status/2123268820039045453"]
fetched_at: "2026-12-24T18:33:11Z"
---

# CCORE Qwen3.5-4B-GLB-3D-Coder

## 出来ること

- テキスト指示から、プレビューと「Export GLB」ボタンを備えたThree.jsのHTML/JavaScriptページを生成するモデル。生成したページをブラウザで開いてシーンを確認し、GLBを書き出してGodotなどGLB対応エディタへ取り込む使い方が案内されている。アニメーションが必要な場合は指示に含め、書き出し後に含まれているか確認するよう説明されている。

## 目的・背景

- CCOREがQwen/Qwen3.5-4Bをベースに独自開発・公開した、ローポリのゲーム素材やプロシージャルなシーン向けのコード生成モデル。配布元は再利用可能な3Dアセットの生成とGLB出力を用途として説明している。

## 収録ファイル

- 配布ページにはGGUFのQ4_K_M、Q8_0と、約17.49 GB・5シャードのSafetensorsチェックポイントが掲載されている。画像入力を使う互換GGUFランタイム向けに、任意のBF16ビジョンプロジェクターも案内されている。

## 実行条件

- Qwen3.5対応ランタイムでGGUFを読み込むか、元チェックポイントを設定・tokenizer・chat templateとともに読み込む。推奨サンプリング設定はtemperature 0.8、top_k 40、top_p 0.95、min_p 0.0、repeat_penalty 1.0。配布元はthinking有効と十分な出力トークン数を推奨している。生成HTMLがThree.js等をCDNから読み込む場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- GGUFまたはチェックポイントを対応ランタイムで読み込み、システムプロンプトとサンプリング設定を指定する。英語でアセットを依頼し、必要なら部品・材質・色・配置・動きを伝える。生成されたHTML全体を.htmlとして保存してブラウザで開き、シーンを確認してExport GLBを押す。書き出した.glbを利用先のエディタへ読み込む。

## 変更履歴

- 2026-12-24: 初回登録
