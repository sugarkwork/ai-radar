---
name: "Dust Research v1 9B GGUF"
genre: "3d-motion"
url: "https://huggingface.co/mradermacher/dust-research-v1-9b-GGUF"
model: "mradermacher/dust-research-v1-9b-GGUF"
license: "cc-by-nc-4.0"
flags: ["unverified"]
risk_notes: "生成コードの実行には別途Sand3D等の環境が必要。元モデルの実行例はGGUF版での動作保証を示していない。画像入力時のmmprojと推論エンジンの組み合わせの対応条件は配布カードだけでは確定できない。CC BY-NC 4.0のため非商用条件に注意。"
downloads: 76621
likes: 27
created: "2026-12-15"
updated: "2026-12-15"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/aiaicreate/status/2133369245946012007"]
fetched_at: "2026-12-25T07:57:30Z"
---

# Dust Research v1 9B GGUF

## 出来ること

- SandflowのDust 9BをGGUF形式に量子化した配布物。元モデルは画像または文章からSand3DのPythonプログラムを生成する。生成したプログラムを実行して3D形状を作成し、コードの数値や部品を編集できると作者は説明している。元モデルの対象は工業製品のような形状、植物・岩・地形、CAD部品で、動物や人物は対象外と記載。

## 目的・背景

- 配布者mradermacherはSandflow/dust-research-v1-9bの静的量子化版を提供。元モデルの作者は、メッシュを直接出力する代わりに、名前付き部品と寸法を持つプログラムを出力する方式として説明している。量子化の種類を選び、ローカル推論に利用するための配布。

## 収録ファイル

- 配布カードにQ2_K、Q3_K_S/M/L、IQ4_XS、Q4_K_S/M、Q5_K_S/M、Q6_K、Q8_0、f16を掲載。Q4_K_Mはカードの表で約5.8 GBとされ、配布者推奨の一つ。画像入力用の補助ファイルとしてmmproj-Q8_0とmmproj-f16も掲載されている。容量はカードの丸め値。

## 実行条件

- 配布カードはllama.cppによるローカルサーバー起動例を掲載。必要なメモリは量子化形式、コンテキスト長、画像入力等で変わり、最低RAM・VRAMはカードから確定できない。元モデルの生成コード実行例はPython 3.13、bpy 5.2.5、Sand3D v1.7.0を指定し、生成コードをサンドボックスで実行するよう注意している。これは推論用の依存関係とは別。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 対応するllama.cppを用意し、配布カードの例に従い `llama serve -hf mradermacher/dust-research-v1-9b-GGUF:Q4_K_M` でサーバーを起動する。元モデルのカードでは、generate・sand3d・version・form・jointsを含むJSONヘッダーの後に空行と画像または文章を置き、Sandflow用のシステムメッセージを使う形式を説明している。生成コードは内容を確認し、隔離した環境で実行する。元モデルのGLB書き出し例はBlenderのbpyを使用する。

## 変更履歴

- 2026-12-25: 初回登録
