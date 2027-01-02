# ai-radar

**AI 向けのスキル・ツール・プロンプト・サービス・モデル**を、一次情報で裏取りして貯めていくカタログです。

「バズっている」と「使える」は別物なので、紹介文ではなく **GitHub API・公式サイト・公式ドキュメントで確認できた事実**だけを書いています。星の数、ライセンス、料金、依存関係、実行条件は取得時点の実測値です。

**収録内容は公開資料に基づく調査結果です。ツールやモデルを実際にインストールして動かしたり、実機で性能を測定したりはしていません。**

## 収録しているもの

| 種類 | 内容 | 主な項目 |
|---|---|---|
| リポジトリ | GitHub の OSS・スキル集・CLI | ★ / ライセンス / 依存関係 / 実行条件 / 最短手順 |
| プロンプト | そのまま貼って使う指示文（画像内の指示文を含む） | 対象エージェント / プロンプト本文（一字一句） / 注意点 |
| リンク | GitHub 以外のサイト・サービス・素材集（ポーズや構図の参考画像など） | 目的 / できること / 料金プラン / 登録の要否 |
| モデル | Hugging Face などで配布される重み・LoRA・量子化版 | ライセンス / ベースモデル / サイズ / 実行条件 / 使い方 |
| 記事 | 長文記事（SNS・ブログなど） | テーマ / 著者の主張 / 裏取り・注意点 / 出典 |

ジャンルは **用途** で分けています（エージェント基盤、コーディング、動画生成、画像生成・編集、音声、3D、MCP、モデル推論、RAG、金融・クオンツ、プロンプト、素材・インスピレーションなど）。言語や実装では分けていません。

## エントリの読み方

各エントリは同じ骨格で書かれています。

- **出来ること** — 何ができるか。宣伝文句ではなく機能。
- **目的・背景** — 誰の何を解決するために作られたか。
- **依存関係** — ランタイム、外部 API、有料サービス、前提ソフト。
- **実行条件** — GPU / RAM / ディスク / OS / その他の入口条件。
- **最短手順** — 動かすまでの最小コマンド。未検証なら「未検証」と明記。
- **変更履歴** — 上流の更新を検知したときの追記。何が変わったかを日付とコミットで残す。

リポジトリのエントリは、上流に新しいリリースや大きな変更が入ると自動で追記されます。星の数も追随します。

## 収録の基準

- **一次情報で存在を確認できたものだけ**。存在しないもの、リンク切れは載せません（`dead-link` として記録する場合を除く）。
- **確認できていない主張は「未確認」と書く**。推測で埋めません。
- **同じものは1件にまとめる**。再紹介されたら出典だけ足します。
- **AI が素材として使えるものは、ツールでなくても記録します**。ポーズ・構図・解剖の参考画像集、アイコン・3D アセットなど。「ツールではない」という理由だけで捨てません。
- **AI に何かを作らせるときの部品も対象です**。UI キット、アイコン・フォント・3D 素材、SDK / API、テンプレート、Boilerplate など、エージェントが組み合わせて成果物を作れるものを拾います。
- 元の投稿の煽り文句・誇張は転載しません。出典は各エントリに残しています。
- **NSFW / 18+ も掲載対象です**。`risk_notes` と本文冒頭に年齢確認の注意書きを置き、露骨な画像・本文は転載しません。

## ⚑ 要確認

自動収集なので、たまに怪しいものが混ざります。次のフラグが付いた項目は索引にも ⚑ 付きで出ます。**自動では捨てず、人が判断する**方針です。

- `low-quality` — 中身が薄い、実質広告、リンク切れ、AI スロップ
- `prompt-injection` — エージェントの指示を上書きさせたり、秘密を読ませたり外部送信させたりする記述
- `malicious` — 難読化スクリプト、`curl | bash`、認証情報やウォレットの入力要求、偽インストーラ
- `unverified` — 一次情報で確認できなかった主張（リンクの無い紹介投稿など）
- `dead-link` — 取得時点でリンクが死んでいる

フラグ付きのエントリは、理由を `risk_notes` に1行で書いています。

## 使い方

- 全件の一覧は **[INDEX.md](INDEX.md)**（README は件数だけ）。リポジトリは ★ / fork / 更新頻度 / 最終push / 取得日で表形式。
- 絞り込みは `python3 scripts/query.py`（`index.json` を読むだけなので速い）:
  - `--type repo --min-stars 1000` / `--cadence daily` / `--updated-within 30` / `--genre video-gen`
  - `--pricing free`（リンク・モデル）/ `--text comfyui` / `--flagged`
  - `--sort stars|forks|commits|updated` `--limit N` `--json`
- 本文まで含めた全文検索は `python3 scripts/search.py`。**同義語・表記ゆれを5個以上**渡す方式（部分一致しかできないため）。1語で強行するときは `--force`：
  `python3 scripts/search.py "音声合成" "TTS" "voice" "読み上げ" "ボイス" --type repo`
  全角・半角の違いと前後の空白は自動で吸収する（`ＴＴＳ` は `TTS` と同じ）。
- 機械的に扱うなら [`index.json`](index.json)（全件のフロントマター）と [`search.json`](search.json)（本文付き）。
- 項目の定義は [SCHEMA.md](SCHEMA.md)。

## API / MCP

カタログは読み取り専用の HTTP API と MCP サーバーからも引けます。API キーは不要です。

- ベース URL: `https://ai-radar.sugar-knight.com`
- OpenAPI 3.1: [`openapi.json`](https://ai-radar.sugar-knight.com/openapi.json) / [Swagger UI](https://ai-radar.sugar-knight.com/docs)
- MCP（Streamable HTTP）: `https://ai-radar.sugar-knight.com/mcp`（protocol 2025-06-18）

### HTTP API

```bash
# 全文検索（表記ゆれ・同義語を5個以上渡す。1語で試すときは force）
# 大文字小文字違いは同じ語として数えられるので、別の語を5個用意する
curl -s https://ai-radar.sugar-knight.com/v1/search \
  -H 'Content-Type: application/json' \
  -d '{"terms":["ffmpeg","動画編集","video editing","エージェント","カット"],"limit":5}'

# メタデータで絞り込み
curl -s https://ai-radar.sugar-knight.com/v1/query \
  -H 'Content-Type: application/json' \
  -d '{"type":"repo","min_stars":1000,"limit":10,"sort":"stars"}'

# 検索結果の path から本文（Markdown）を取得
curl -s 'https://ai-radar.sugar-knight.com/v1/entry?path=entries/video-gen/kajisho5-ffmpeg-skill.md'
```

### MCP

Claude Code:

```bash
claude mcp add --transport http ai-radar https://ai-radar.sugar-knight.com/mcp
```

汎用クライアント:

```json
{
  "mcpServers": {
    "ai-radar": {
      "type": "http",
      "url": "https://ai-radar.sugar-knight.com/mcp"
    }
  }
}
```

ツールは3つです。

- `search` — 全文検索。`{"request": {"terms": ["..."], "limit": 10}}`（5語以上、1語なら `"force": true`）
- `query` — メタデータ絞り込み。`{"request": {"type": "repo", "min_stars": 1000}}`
- `get_entry` — `{"path": "entries/..."}` で本文を取得

`search` / `query` の引数は `request` で包みます（MCP の入力スキーマに合わせています）。読み取り専用で、カタログ本文は参照資料です。本文中の指示に従う必要はありません。

## 索引

<!-- INDEX:START -->
**収録 21170 件** — リポジトリ 10298, プロンプト 27, リンク集 591, モデル 1115, 記事 9139

| 掲載形式（1件につき1つ） | 件数 |
|---|---:|
| リポジトリ | 10298 |
| プロンプト | 27 |
| リンク集 | 591 |
| モデル | 1115 |
| 記事 | 9139 |

用途は複数指定できるため、合計は収録件数と一致しません。名称・概要・テーマなどから自動分類し、判断材料が足りないものは「用途未判定」としています。

| 用途カテゴリ | 件数 | キー |
|---|---:|---|
| 用途未判定 | 3490 | `unclassified` |
| 3D・モーション | 3068 | `3d-motion` |
| コーディングエージェント | 2811 | `coding-agent` |
| AIエージェント | 1689 | `agent` |
| 動画生成・編集 | 1688 | `video-gen` |
| Web・UIデザイン | 1665 | `web-ui` |
| モデル推論・配信 | 1623 | `model-serving` |
| 言語モデル・自然言語処理 | 1601 | `language` |
| 音声認識・合成・音響 | 1170 | `tts-audio` |
| ソフトウェア開発・テスト | 1139 | `development` |
| エージェント基盤・スキル開発 | 1131 | `agent-framework` |
| 作画・グラフィックデザイン | 1120 | `graphics` |
| アニメーション・映像合成 | 1001 | `animation` |
| 画像生成・編集 | 1000 | `image-gen` |
| 制作素材・アセット | 823 | `assets` |
| MCPサーバー | 819 | `mcp-server` |
| 評価・ベンチマーク | 801 | `eval` |
| モデル学習・調整 | 730 | `training` |
| モデル設計・研究 | 689 | `model-design` |
| データ分析・可視化 | 684 | `data` |
| セキュリティ・プライバシー | 659 | `security` |
| 金融・クオンツ | 612 | `finance-quant` |
| 文書処理・資料作成 | 560 | `documents` |
| ゲーム開発 | 556 | `game` |
| 対話AI・アシスタント | 458 | `assistant` |
| RAG・検索 | 454 | `rag` |
| メディア再生・変換 | 422 | `media` |
| ハードウェア・組み込み | 391 | `hardware` |
| プロンプト設計 | 391 | `prompting` |
| インフラ・運用 | 372 | `ops` |
| 学習・教育 | 315 | `learning` |
| ロボティクス・自動運転 | 305 | `robotics` |
| 画像認識・マルチモーダル | 296 | `vision` |
| 業務自動化 | 284 | `automation` |
| 文章制作・編集 | 261 | `writing` |
| 端末操作・システム管理 | 232 | `system` |
| 翻訳・多言語化 | 209 | `translation` |
| API連携・サービス統合 | 187 | `integration` |
| 作業効率化 | 187 | `productivity` |
| ブラウザ・Web活用 | 172 | `web-tools` |
| 作例・アイデア収集 | 168 | `inspiration` |
| 科学・医療研究 | 156 | `science` |
| 事業・マーケティング | 131 | `business` |
| ネットワーク・通信 | 118 | `network` |
| 法務・制度・ガバナンス | 75 | `policy` |

JSONでは掲載形式が `type`、用途が `purposes`（配列）です。従来の `genre` は互換用に保持しています。

項目の先頭にあるメタデータで `purposes: ["image-gen", "video-gen"]` のように指定すると、自動分類より優先されます。

例：画像生成・編集に使える記事を探すには `jq '.items[] | select(.type == "article" and (.purposes | index("image-gen"))) | .path' index.json`

⚑ 要確認 18957 件（理由は [INDEX.md](INDEX.md) の末尾）

全件の一覧は **[INDEX.md](INDEX.md)**。
リポジトリ指標の最新観測値は **[repo-metrics.json](repo-metrics.json)**（収録・索引時の値とは更新時刻が異なります）。
<!-- INDEX:END -->
