---
name: "Building World Model Agents for Onchain Games"
genre: "article"
url: "https://book.dojoengine.org/blog/building-world-model-agents"
published: "2026-02-21"
flags: ["unverified"]
risk_notes: "記事は掲載コードを「foundation, not a finished product」と説明している。コードの実用性・再現性は未確認であり、記事の説明や例示を独立した実測結果として扱わないこと。"
type: "article"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/Maxdkhye/status/2130997238910595211"]
fetched_at: "2026-12-10T23:36:52.200444+00:00"
---

# Building World Model Agents for Onchain Games

## テーマ

- DojoとToriiを使ったオンチェーンゲーム向けワールドモデルエージェントの構成と実装例。Toriiから状態を取得し、固定長表現へエンコードし、履歴データで遷移モデルを学習、候補行動をシミュレーションして計画し、Controller CLIを通じて行動を実行する流れを扱う。

## 著者の主張

- 記事は、オンチェーンゲームの状態観測性や決定的な遷移、Toriiの履歴データがワールドモデルの学習・計画に有用だと説明する。また、Controller CLIを使った実行を含む一連のパイプラインを提示し、単純な構成から始めて計画手法などを拡張する進め方を勧めている。これらは記事著者による説明であり、独立実測の結果ではない。

## 裏取り・注意点

- 公式Dojoドキュメント上の記事に、Torii GraphQLの照会例、PyTorchによるエンコーダーと遷移モデル、履歴データを使う学習例、random shootingおよびCEMによる計画例、Controller CLIでの実行例がある。記事自身がコードを完成品ではなく基礎と位置づけている。ゲーム固有の状態・イベント処理への適合や実行環境での動作、効果は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Dojo公式記事「Building World Model Agents for Onchain Games」: https://book.dojoengine.org/blog/building-world-model-agents （記事の実装例・コードと記事末尾の注意書きを確認）。公式ブログ一覧には公開日2026-02-21と表示されている: https://book.dojoengine.org/blog

## 変更履歴

- 2026-12-10: 初回登録
