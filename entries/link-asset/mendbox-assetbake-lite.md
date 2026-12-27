---
name: "AssetBake Lite"
genre: "link-asset"
url: "https://github.com/mendbox/assetbake-lite"
repo: "mendbox/assetbake-lite"
license: "GPL-3.0"
stars: 0
language: "Python"
created: "2026-11-18"
updated: "2026-12-24"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 9
size_kb: 9149
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・対応環境は作者の説明。LiteのWindows対応は未テストと記載されており、実用上の再現性は独立確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/BeyondTheBoxCN/status/2137035754077405592"]
fetched_at: "2026-12-27T07:52:50.703495+00:00"
---

# AssetBake Lite

## 出来ること

- READMEによると、選択したメッシュを最大5,000三角形の予算に軽量化し、自動UV展開、ベースカラー・AO・法線マップの1kベイク、GLB出力を行うBlenderアドオンです。処理はバックグラウンドのBlenderプロセスで実行され、進捗表示・キャンセル・1段階のUndoに対応すると説明されています。Liteは1選択につき1アセットを作成します。四辺形主体モードやORM・ラフネス・メタリック・エミッション・アルファの各マップは有料版の機能として区別されています。

## 目的・背景

- AI生成などで得た高密度メッシュを、ゲーム用の低ポリゴンアセットに変換する作業を支援するアドオンです。READMEは、元メッシュをシーン内に隠して変更せず、形状に沿うようデシメートしてテクスチャをベイクする用途を説明しています。

## 依存関係

- READMEではBlender内蔵モジュールを使うPure Python製で、コンパイル済みコードやインターネット接続は不要とされています。

## 実行条件

- README記載の対応版はBlender 4.2 LTS、4.5 LTS、5.x。macOS（Apple Silicon）でテスト済み、Game modeはLinuxで検証済みとされています。Lite自体はWindowsで未テストです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: AssetBake Liteのコード: GPL-3.0-or-later（GPL version 3またはそれ以降）。（出典: https://github.com/mendbox/assetbake-lite）
商用利用: AssetBake Liteのコード: README記載のGPL-3.0-or-laterに従う利用・改変・再配布が可能。再配布時はGPLの条件が適用される。製品・作品での利用可否を別途明記した記述は確認できず、GPLのコード条件と作品利用の扱いを混同しないこと。第三者の入力モデルや生成物の権利条件はこのリポジトリからは確認できない。（出典: https://github.com/mendbox/assetbake-lite）
クレジット表記: コードの再配布時: LICENSEに記載の著作権表示・ライセンス条件を保持する条件が適用される。作品内でのクレジット掲載が必要との記述、および指定クレジット表記は確認できない。（出典: https://github.com/mendbox/assetbake-lite/blob/master/LICENSE）
対応ファイル形式: AssetBake Liteコードの配布・導入形式: GitHub Releasesから取得するZIP（READMEは解凍せずBlenderのInstall from Diskで選択するよう案内）。アドオンの対応Blender版は4.2 LTS、4.5 LTS、5.x。機能の出力形式としてGLBの記載あり。個別ソースファイルの拡張子一覧は確認できない。（出典: https://github.com/mendbox/assetbake-lite）

## 最短手順

- 1. GitHub ReleasesからZIPをダウンロードし、展開せずに保持する。2. Blenderの「Edit > Preferences > Get Extensions」から「Install from Disk」を選びZIPを指定する。3. Object Modeでメッシュを選択し、Nパネルの「AssetBake Lite」タブから「Make Game Asset」を実行する。完成後はResultパネルからGLBを出力します。

## 変更履歴

- 2026-12-27: 初回登録
