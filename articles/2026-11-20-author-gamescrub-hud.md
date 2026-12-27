---
name: "GameScrub: 実ゲーム映像からHUDを除去する手法"
genre: "article"
url: "https://areeb2735.github.io/gamescrub/"
published: "2026-11-20"
flags: ["unverified"]
risk_notes: "指定されたプロジェクトページは今回取得できず、本文との直接照合はできていない。評価値・効果は著者らの論文に記載された報告であり、独立実測ではない。実用時の画質や再現性は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2124792067842838756"]
fetched_at: "2026-12-27T10:28:21.286458+00:00"
---

# GameScrub: 実ゲーム映像からHUDを除去する手法

## テーマ

- 既存のゲームプレイ録画に重なったHUD（ミニマップ、体力表示、通知など）を、HUDなしの参照映像なしで除去するGameScrubと、学習用の疑似クリーン映像を作るGameScrub-Dataを扱う。

## 著者の主張

- 著者らの論文では、GameScrub-DataがHUD領域をフロー誘導の背景推定で事前補完し、HUDを条件付けから除外したうえで、復元範囲をマスク領域に限定すると説明している。GameScrubは推論時に手描きマスクやクリーン参照画像を要求しないとする。論文記載のGame2World実ゲーム評価では、HUD除去率が90.06%（比較対象の参照不要設定は59.07%）、artifact-adjusted removal scoreが71.95（同57.86）。いずれも著者らの報告値。

## 裏取り・注意点

- arXiv掲載の著者論文で、手法の概要、評価値、投稿本文の主な説明を確認した。HUDで隠れたゲーム世界の画素は元映像に存在しないため、除去後の領域は推定になる。論文も残留や細部の損失を報告しており、連続フレームでの見え方を確認する必要がある。プロジェクトページ自体は取得できず、掲載内容の完全な照合および独立した実用・再現性検証は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [GameScrub: Learning HUD Removal from Real Gameplay with Recovered Targets（arXiv）](https://arxiv.org/abs/2611.27547) — 著者らの論文。

## 変更履歴

- 2026-12-27: 初回登録
