---
name: "Neural Deformable Optimizer (NeDO)"
genre: "link-asset"
url: "https://zhoujingyu.com/nedo/"
pricing: "unknown"
pricing_detail: "公式ページに料金の記載を確認できず。"
signup_required: false
flags: []
type: "link"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/bdsqlsz/status/2130990168622674103"]
fetched_at: "2026-12-28T01:53:08.152353+00:00"
---

# Neural Deformable Optimizer (NeDO)

## 目的

- 布などの変形体シミュレーション向けに、Neural Deformable Optimizer（NeDO）を紹介する公式プロジェクトページ。論文、スタンドアロン実装、Newton連携コード、インタラクティブWebGPUシミュレーションへのリンクを掲載。

## 何ができるか

- 公式ページは、NeDOを陰的Euler法の増分ポテンシャルを反復最小化する学習済みソルバーと説明し、布のほか、未学習の多層衣服・新しいエネルギー定式化・ロボット操作・体積物体への一般化例を報告している。これらの性能・効果は著者側の説明であり、独立検証は未確認。公式GitHub READMEには、LinuxとNVIDIA GPU（CUDA 12）のテスト環境、事前学習済み重みを使う推論例、および `blender -b -P render_blender.py -- outputs/breakdancing` で推論結果をアニメーション付きBlenderシーンとして出力する手順がある。README記載では出力の `rollout_cache/` フォルダーを `rollout.blend` の隣に保持する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: NeDO本体のコード（zhojyu/nedoリポジトリ）に適用。Apache License 2.0。外部データセット、学習素材、例に含まれる第三者素材のライセンスはこの記載からは判断しない。（出典: https://github.com/zhojyu/nedo/blob/main/LICENSE）
商用利用: NeDO本体コードの利用・作品への組み込みはApache 2.0の条件に従う。ライセンスは使用・派生物作成・配布を許諾し、商用利用を禁じる条項は確認できない。コード自体を再配布する場合はライセンスの写し、改変ファイルの変更告知、該当する著作権等の通知保持など§4の条件がある。第三者素材には適用を推測しない。（出典: https://github.com/zhojyu/nedo/blob/main/LICENSE）
クレジット表記: NeDO本体コードの利用だけに対する作品クレジット掲載義務は確認できない。コードのソース形式で再配布する場合は、該当する著作権・特許・商標・帰属表示を保持する条件がある。ライセンス同梱は再配布時の条件であり、画面や作品へのクレジット掲載とは別。（出典: https://github.com/zhojyu/nedo/blob/main/LICENSE）
対応ファイル形式: NeDOコードリポジトリで明記・掲載されている形式は .py（Pythonソース）、.yaml（設定）、.yml（環境設定）、.toml（プロジェクト設定）。READMEは学習済みチェックポイントを .pt と記載し、Blender出力として rollout.blend と rollout_cache/ を記載している。これらはコード本体のライセンス範囲を意味せず、.blend は実行後の出力例。（出典: https://github.com/zhojyu/nedo）

## 料金

- 公式プロジェクトページとREADMEで料金の記載を確認できず。READMEはNeDOをApache License 2.0と記載しているが、これはリポジトリのライセンス情報であり、別途参照される学習データや素材の利用条件を示すものではない。

## 登録の要否

- 公式ページの閲覧と掲載されたWebGPUデモの案内にアカウント登録要件の記載は確認できず。ローカルコード実行に必要な環境・依存関係はREADME参照。

## 変更履歴

- 2026-12-28: 初回登録
