---
name: "aigccat"
genre: "3d-motion"
url: "https://github.com/RainNameless/aigccat"
repo: "RainNameless/aigccat"
license: "Apache-2.0"
stars: 53
language: "JavaScript"
created: "2026-09-16"
updated: "2026-09-21"
forks: 5
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 200452
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、Tripo APIは実環境で未検収、Meshy・Rodin/Hyper3D・Hunyuan3D・Hi3Dも実検収未完了。Studioの自由プロンプト動作と任意形状のリギングは未対応で、AIテクスチャ機能は上流の継続失敗により入口が無効。READMEに記載された初期ログイン情報は admin / aigccat。公開環境では変更が必要とREADMEが案内している。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131690536931098969"]
fetched_at: "2026-12-27T10:45:17.970698+00:00"
---

# aigccat

## 出来ること

- 自前の環境に配置して使うAI 3Dアセット制作・管理パイプライン。READMEには、テキスト、単一画像、複数視点、バッチ入力によるモデル生成、アセットの版管理・検証、減面、リトポロジー、四角形ポリゴン化、分割、UV展開、材質調整、拡大、リギング、アニメーション、変換が記載されている。GLB構造検証、複数視点のQAレンダリング、バージョン比較、Unity/Godot向けインポートアダプター、17個のMCPツールも記載。AIリギングはAIがBlenderスクリプトを書き、コンテナ内OpenCode経由で実行する構成。

## 目的・背景

- 生成後に必要となるメッシュ整理、テクスチャ確認、版管理、エンジン向けパッケージ化を一つの自前運用ワークベンチにまとめることを目的とする。アセットは利用者自身のMinIOに保存する。READMEは単機・単ユーザー向けで、並行処理数は1、テナント分離はないと説明している。

## 依存関係

- README記載の構成はRust/axumのバックエンド、HTML/JavaScript/CSSのフロントエンド、MinIO、Blender実行層、OpenCodeによるAIリギング実行層。amd64イメージにはBlender 5.2が含まれる。arm64イメージには含まれず、Blender機能にはホスト側Blenderが必要。生成サービスの利用には利用者自身のアカウント、APIキーまたは有効なサブスクリプションと各サービスの利用枠が必要。

## 実行条件

- READMEのクイックスタートはDockerによる単一コンテナ起動、またはデプロイスクリプトを使う方法。ポート8080を公開し、`aigccat-data`ボリュームをマウントする例がある。MinIOが起動していない場合、アセットの読み書きはできない。amd64ではBlender 5.2を同梱。arm64ではホスト側Blenderを利用する。初回ログインの既定値はadmin / aigccatで、公開環境では変更するようREADMEに明記されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`docker run -d --name aigccat -p 8080:8080 -v aigccat-data:/data ghcr.io/rainnameless/aigccat:latest`で起動し、ブラウザーからワークベンチにアクセスして初期アカウントでログインする。生成機能を使う場合は、利用者自身のAIサービス資格情報または利用可能なサブスクリプションを設定する。READMEはTripo API、Meshy、Rodin/Hyper3D、Hunyuan3D、Hi3Dについて実検収未完了とし、Studioの一部機能とAIテクスチャにも制限を記載している。

## 変更履歴

- 2026-12-27: 初回登録
