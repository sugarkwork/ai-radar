---
name: "RAVE: Realtime Audio Variational autoEncoder"
genre: "other"
url: "https://github.com/acids-ircam/RAVE"
repo: "acids-ircam/RAVE"
license: "unknown"
stars: 1846
language: "Python"
created: "2021-06-25"
updated: "2026-12-16"
forks: 228
open_issues: 11
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 77
size_kb: 11381
archived: false
flags: ["unverified"]
risk_notes: "READMEはRAVE v2.4をbeta版とし、機能やAPIが安定版前に変更される可能性を明記しています。提供されたREADME本文ではライセンス条件を確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137330185964077449"]
fetched_at: "2026-12-28T13:19:56.390016+00:00"
---

# RAVE: Realtime Audio Variational autoEncoder

## 出来ること

- 公式READMEでは、音声ファイルの前処理、RAVEモデルの学習・追加学習、学習済みモデルの書き出し、複数モデルによるオフライン音声処理を案内しています。ほかに潜在空間の投影操作、latent space上のautoregressive priorやAFTER diffusion modelの学習、書き出したモデルの再学習可能なcheckpointへの変換、2モデル間のlatent space用linear adapter fittingを挙げています。

## 目的・背景

- READMEはRAVEを、論文「RAVE: A variational autoencoder for fast and high-quality neural audio synthesis」の公式実装と説明しています。「fast and high-quality」は論文題名にある表現であり、この候補についての独立した性能測定を示すものではありません。

## 依存関係

- READMEのインストール案内ではPython 3.11以上が必要です。acids-raveの前にtorchとtorchaudioを導入し、使用するハードウェアに合うビルドを選ぶよう勧めています。ffmpegとsoxが必要になる場合があると記載されています。rave train_afterには任意の`acids-rave[after]` extraが必要です。

## 実行条件

- READMEの例では、`pip install "torch>=2.6" "torchaudio>=2.6" torchcodec`の後に`pip install acids-rave`を実行します。macOS 26未満では、より新しいバージョンが動作しなかったとしてtorchを2.15未満にする例も掲載されています。学習例は`rave train --name give_a_name --db_path /processed/path --out_path /model/out --device cuda:0`です。デバイス指定にはauto、cpu、cuda、mpsなどが挙げられています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、まず`rave preprocess --input_path /audio/folder --output_path /processed/path --channels 1`でデータを前処理し、次に`rave train --name give_a_name --db_path /processed/path --out_path /model/out --device cuda:0`で学習します。前処理では既定のsampling rateが44100、`num_signal`が131072と説明されています。READMEは生音声フォルダーを`--db_path`に渡して前処理を省く方法も案内しています。

## 変更履歴

- 2026-12-28: 初回登録
