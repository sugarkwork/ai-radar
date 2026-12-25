---
name: "MacFlash"
genre: "model-serving"
url: "https://github.com/Miracleofwinds/macflash"
flags: ["unverified"]
risk_notes: "性能値は作者の測定報告。256K容量試験は257,710入力トークンを処理したが、要求した3つのマーカーを生成できず、入力容量のみを確認した結果。9.83 GiBはこの試験のプロセス物理占有量であり、Mac全体の必要メモリを示さない。他機種での性能は未確認。"
repo: "Miracleofwinds/macflash"
stars: 21
forks: 1
open_issues: 0
size_kb: 416
language: "Objective-C++"
created: "2026-12-15"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 14
commits_90d: 14
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/crazyMLguy/status/2133369280473551092"]
fetched_at: "2026-12-25T07:56:35.948240+00:00"
---

# MacFlash

## 出来ること

- llama.cppを拡張し、頻繁に使うMoEエキスパートをMetalに常駐させ、低頻度のものをF_NOCACHEでSSDから読み込む。SSD上のプロンプトキャッシュと、再起動せずにMoEキャッシュを伸縮する機構を備えると作者は説明している。OpenAI互換の /v1/chat/completions、Anthropicの /v1/messages、ブラウザーのチャット画面を提供する。公式の最適化対象はQwen4-35B-A3B。その他のGGUFは実験扱い。

## 目的・背景

- Apple Siliconのメモリ制約下で大型MoEモデルをローカル実行するための実装。作者は24 GB M4 Pro、UD-IQ4_XSで26,252トークンのコード入力に対し、358 tok/sのprefill、24.6 tok/sのdecode、9.30 GiBのピーク物理占有量を報告している。MTP-3有効時のdecodeは30～35 tok/s。256K容量試験の301.07 tok/sと9.83 GiBはprefillの測定値で、decode速度は記載されていない。

## 依存関係

- ソース導入にはmacOS 14以上、Apple Silicon、Xcode Command Line Tools、CMakeが必要。Python 3.9以上の標準ライブラリをランチャーが使用する。推論エンジンはllama.cppベース。モデル重みは別途取得する。

## 実行条件

- READMEの自動計画は16～128 GBのApple Siliconを対象とする。24 GBでは既定のbalanced設定でUD-IQ4_XS、256Kコンテキスト、MTP-3有効を計画する。完全な実機検証を実施したとされるのは24 GB機。サービスは既定で127.0.0.1:8000に限定して待ち受ける。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソース導入は git clone --depth 1 https://github.com/Miracleofwinds/macflash.git、cd macflash、./macflash install --jobs 4、./macflash doctor --strict の順に実行する。続いて ./macflash pull でモデルを取得し、./macflash serve で起動する。既存GGUFを使う場合は最初の分割ファイルのパスを ./macflash serve に渡す。省メモリ設定の例は ./macflash serve --profile eco --ctx 32768 "$MODEL"。

## 変更履歴

- 2026-12-25: 初回登録
