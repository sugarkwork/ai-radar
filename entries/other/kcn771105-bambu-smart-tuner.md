---
name: "Bambu Smart Tuner"
genre: "other"
url: "https://github.com/kcn771105/bambu-smart-tuner"
repo: "kcn771105/bambu-smart-tuner"
license: "unknown"
stars: 94
language: "Python"
created: "2026-11-24"
updated: "2026-12-25"
forks: 7
open_issues: 1
commits_30d: 41
commit_cadence: "daily"
commits_90d: 49
size_kb: 4158
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、幾何補正などの有料モジュールは公開リポジトリ・無料版には含まれず、別途配布。リポジトリのライセンスはAPI情報で不明。実切片・テスト結果はREADME内の作者報告で、独立検証ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2133048121395757213"]
fetched_at: "2026-12-26T05:37:53.514163+00:00"
---

# Bambu Smart Tuner

## 出来ること

- Bambu Studioで保存した`.3mf`を読み込み、機種・耗材・ノズル・最適化モード・モデル形状に応じて切片設定を計算し、新しい`.3mf`に保存するWindows向け独立デスクトップアプリ。READMEでは、規則エンジンが工藝・ベッドファン・機械設定を扱い、保存後はBambu Studioで切片すると説明している。プラグインではない。公開READMEの説明による機能で、独立した動作確認はしていない。

## 目的・背景

- READMEでは、機種・耗材・モードの基準値にモデル形状の計測結果と安全上の制約を組み合わせてパラメータを決める設計としている。AIではなく、幾何計測と規則表による調整ツールと説明されている。規則表にない組み合わせには保守的な値を使うという作者の説明がある。

## 依存関係

- READMEには、Bambu Studioで保存した`.3mf`を入力し、出力をBambu Studioで切片する手順が記載されている。Python CLIの例も掲載されているが、依存パッケージの一覧や必要なPython版は、提示されたREADME本文から確認できない。

## 実行条件

- READMEによると独立プログラムで、単一ファイルのWindows EXEとしてパッケージ可能。画面は中国語が既定で、地球アイコン、`--lang en`または`BST_LANG=en`で英語に切り替えられる。機能の実切片検証・テスト結果はREADME中の作者報告である。

対応言語: UIの表示言語は中国語（既定）と英語。（出典: https://github.com/kcn771105/bambu-smart-tuner）
日本語対応: UIの対応言語としてREADMEが明記するのは中国語と英語。日本語UIへの対応は記載がなく不明。（出典: https://github.com/kcn771105/bambu-smart-tuner）

## 最短手順

- READMEの画面手順：①`.3mf`を読み込む、②機種・耗材・ノズル等を確認、③モードと印刷板・室温を選ぶ、④規則エンジンで設定を計算、⑤結果と比較を確認、⑥新しい`.3mf`として保存しBambu Studioで切片する。CLI例：`python cli.py optimize samples\\shape_gear_small.3mf -m quick -o tmp\\shape_gear_quick.3mf`。

## 変更履歴

- 2026-12-26: 初回登録
