---
name: "ComfyUI MiniMax H3 Extender"
genre: "video-gen"
url: "https://github.com/tritant/ComfyUI_MiniMax_H3_Extender"
repo: "tritant/ComfyUI_MiniMax_H3_Extender"
flags: ["unverified"]
risk_notes: "The supplied README text does not include installation instructions or specific dependency and runtime requirements. The README describes transition correction as making transitions “virtually imperceptible in our tests”; this is the author's report, not independent verification."
stars: 429
forks: 58
open_issues: 0
size_kb: 2120
language: "Python"
created: "2026-08-15"
updated: "2026-12-18"
archived: false
license: "Apache-2.0"
commits_30d: 12
commits_90d: 44
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/sep_is_heim/status/2125881923432227010"]
fetched_at: "2026-12-31T04:15:16.422348+00:00"
---

# ComfyUI MiniMax H3 Extender

## 出来ること

- READMEでは、MiniMax H3向けComfyUIカスタムノードとして、複数クリップをつないだ動画生成・既存動画からの続き生成を説明している。Ref2VA、Motion Context、画像・動画・音声参照、キャッシュ、最終デコードを統合し、任意機能として顔の修復、RelayVSRによる2倍アップスケール、潜在表現のrefine、クリップ単位の書き出しなどを記載している。

## 目的・背景

- 複数クリップをまたいだ動き・映像・音声の連続性を保ちながら長い動画を生成することを目的とする、とREADMEは説明している。Motion Contextを無効にするとクリップ間の連続性はなくなる一方、クリップを個別に挿入・再生成しやすくなるとしている。

## 依存関係

- README本文で確認できる範囲では、ComfyUI、MiniMax H3モデルを使う。RelayVSRおよび潜在アップスケーラーのモデルは、未導入の場合に初回使用時に自動ダウンロードすると記載されている。その他の依存関係は提示されたREADME本文から確認できない。

## 実行条件

- ComfyUIのカスタムノードとして利用する旨は記載されている。OS、必要な実行環境、導入手順や詳細なモデル要件は提示されたREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README本文にはインストール手順が含まれていない。機能使用例として、既存動画をcontinue_existing_video入力に接続して続き生成する手順、およびFinal DecodeでRelayVSR ×2を有効にする手順が記載されている。

## 変更履歴

- 2026-12-31: 初回登録
