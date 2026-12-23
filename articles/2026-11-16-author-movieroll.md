---
name: "MovieRoll:長尺動画のローリング生成に向けた体系的フレームワーク"
genre: "article"
url: "https://tencent-hunyuan.github.io/MovieRoll/"
published: "2026-11-16"
flags: ["unverified"]
risk_notes: "記事の実行条件には、公式配布ページ上で「単一GPUでは96 GB GPUが全パイプラインを収容し、native CPU offloadは未対応」と記載されています。一方、公式GitHub READMEは2026-12-14以降の更新として、MovieRoll-Distilledの8 GB以上のコンシューマGPU対応を案内しています。資料の版・実行経路による条件差があるため、記事記載の条件を現在の全経路に共通する要件とは扱わないでください。ベンチマークや品質評価は著者らの報告で、独立検証ではありません。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2123000767586209855"]
fetched_at: "2026-12-23T23:31:14.264829+00:00"
---

# MovieRoll:長尺動画のローリング生成に向けた体系的フレームワーク

## テーマ

- MovieRollは、生成済み動画を続けて入力する長尺動画生成で生じる品質劣化と履歴キャッシュの増大に取り組む研究フレームワーク。単一イベントの継続に加え、順序付きのイベントプロンプトによる複数イベント制御を扱う。

## 著者の主張

- 記事では、MovieRoll-BaseをWindow-wise Teacher Forcingで学習し、CuLT-DMDで長い自己生成ロールアウトに適応したMovieRoll-Distilledへ蒸留する構成を説明している。HieraKVは浅い層で広い履歴を保持し、深い層ではsinkと直近の履歴を保持する。記事のベンチマーク表では、MovieRoll-Distilledが評価された各設定で比較手法中の最高total scoreを得たと著者らは報告している。これは著者らの評価結果であり、独立実測ではない。

## 裏取り・注意点

- 公式記事には手法の構成と評価結果が掲載されている。公式GitHub READMEではBaseが50 denoising steps、DistilledのT2V/I2V各版が5 stepsとされ、公式配布ページにはモデル取得と推論コマンドの例がある。記事・配布ページの単一GPU 96 GBおよびnative CPU offload未対応という案内は、後日更新されたREADMEのコンシューマGPU対応案内と条件が異なる。実用時のGPU要件は選ぶモデル、版、推論経路の公式資料で確認する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式プロジェクト記事: https://tencent-hunyuan.github.io/MovieRoll/\n公式リポジトリREADME: https://github.com/Tencent-Hunyuan/MovieRoll\n公式モデル配布ページ: https://huggingface.co/yunyangge/MovieRoll\n論文の公開日確認: https://arxiv.org/abs/2611.21339

## 変更履歴

- 2026-12-23: 初回登録
