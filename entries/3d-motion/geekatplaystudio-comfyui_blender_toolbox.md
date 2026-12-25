---
name: "ComfyUI Blender Toolbox"
genre: "3d-motion"
url: "https://github.com/GeekatplayStudio/ComfyUI_Blender_toolbox"
flags: ["malicious", "unverified"]
risk_notes: "READMEは生成コードの非隔離実行を明示している。悪意あるコードの存在は確認していないため、悪性判定には実装確認が必要。 AI Scene Builderは生成したPythonをBlender内で実行し、サンドボックスはない。READMEによればdry_runで事前確認でき、開いているBlenderへの実行は初期状態で無効。CHORDは別途ライセンスへの同意が必要なゲート付きモデル。"
repo: "GeekatplayStudio/ComfyUI_Blender_toolbox"
stars: 39
forks: 2
open_issues: 1
size_kb: 2685
language: "Python"
created: "2026-01-05"
updated: "2026-09-24"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133442067040698591"]
fetched_at: "2026-12-25T07:32:55.303136+00:00"
---

# ComfyUI Blender Toolbox

## 出来ること

- READMEによれば、BlenderとComfyUI間のメッシュ・UV転送、PBRマップ抽出、360度画像の継ぎ目補修、HDRIや地形のプレビューに対応する。Tripo3D経由のリグ・アニメーションと、ローカルのメッシュ処理・FBX書き出しも紹介している。

## 目的・背景

- ComfyUIでの素材生成とBlenderでの確認・編集を往復しやすくするツール集。AI Scene Builderには参照画像を最大3枚使い、Blender Pythonでシーンを構築するワークフローがあると説明されている。

## 依存関係

- ComfyUIとrequirements.txtの依存パッケージが必要。CHORDによるPBR抽出にはchord_v1.safetensorsが必要。AI Scene Builderのローカル構成ではOllamaとコード・画像認識・埋め込み用モデルを使用する。

## 実行条件

- READMEではv2.1にPython 3.10以上を指定。Blender Bridgeの自動検出対象として5.0、4.5、4.x、3.6 LTSを列挙している。AI Scene BuilderのインストーラーはBlender 4.x/5.xを検出する。外部サービス利用時は対応する認証情報を設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIのcustom_nodesに対象リポジトリを配置し、ComfyUIを起動するPythonでpip install -r requirements.txtを実行して再起動する。CHORDを使う場合は専用インストーラーを実行し、必要に応じてライセンス同意後にモデルを指定パスへ配置する。生成Pythonを確認したい場合はScript Review Then Runワークフローを使う。

## 変更履歴

- 2026-12-25: 初回登録
