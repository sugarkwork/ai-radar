---
name: "oMLX向けDirectional steeringの実験提案（Qwen3.8 Flash Next）"
genre: "article"
url: "https://github.com/jundot/omlx/discussions/5461"
published: "2026-11-20"
flags: ["unverified"]
risk_notes: "性能・品質の数値は投稿者による測定報告で、独立した再測定は確認していない。実験ブランチの実用性や再現性も未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2123975954334613883"]
fetched_at: "2026-12-26T08:46:07.764459+00:00"
---

# oMLX向けDirectional steeringの実験提案（Qwen3.8 Flash Next）

## テーマ

- oMLXにDirectional steering（DS4-style activation steering）を追加する実験的実装の提案。投稿者は、対になるプロンプトから層ごとの方向ベクトルを持つpackを作り、推論時に各層のattention branch出力をその方向へ調整する仕組みとして説明している。

## 著者の主張

- 投稿者によると、強度はモデル設定から変更でき、packを指定しない場合は変更が適用されない。投稿には `omlx steer build`、`omlx steer sweep`、`omlx steer verify` の例と、Model settings → Experimentalから使う方法が示されている。投稿者はQwen3.8 Flash Nextでの測定値も報告しているが、これらは投稿者の実験結果である。

## 裏取り・注意点

- Discussion本文で確認できる範囲では、実験実装は `qwen4_exp` のみを有効対象とし、他のアーキテクチャは拒否すると説明されている。投稿の見出しおよび測定条件にはQwen3.8 Flash Nextとあるため、対象モデルの説明に食い違いがある。測定値や実験ブランチの動作は独立に確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [oMLX GitHub Discussions #5461](https://github.com/jundot/omlx/discussions/5461)

## 変更履歴

- 2026-12-26: 初回登録
