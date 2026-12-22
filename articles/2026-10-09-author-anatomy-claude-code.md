---
name: "Anatomy：Claude Codeで動くアイソメトリック解説図を作るスキル"
genre: "article"
url: "https://skills.wheresryan.sh/anatomy"
published: "2026-10-09"
flags: ["unverified"]
risk_notes: "手順と機能説明は記事に記載された内容。作者は例の制作時間や品質確認について報告しているが、独立した実機検証や再現性は未確認。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xsoul/status/2122308821661950420"]
fetched_at: "2026-12-21T23:26:06.553137+00:00"
---

# Anatomy：Claude Codeで動くアイソメトリック解説図を作るスキル

## テーマ

- Claude Code向けの「Anatomy」スキルを使い、概念を説明するインタラクティブなアイソメトリック図を作る方法。記事では、説明対象の仕組みに対応した機械を考案し、動きと数値を同じモデルから表示する方針を紹介している。

## 著者の主張

- 著者によると、対象の考案、部品の列挙、形状の構築、深度順の描画、操作や動きの実装、スクリーンショット等を使った確認の順で制作する。Figureは40〜80部品、Heroは80〜150部品、Epicはより大規模な制作区分として説明されている。作者は自身の作例について制作時間や検査結果も報告しているが、これらは記事内の作者報告であり独立測定ではない。

## 裏取り・注意点

- 記事掲載の導入例は `npx skills add wheresryan22/anatomy`。手動導入例として、スキルをダウンロードして `~/.claude/skills` に展開する方法も記載されている。プロンプト例は `/anatomy explain how an LRU cache evicts entries, interactive`。記事では `interactive`、`WebGL`、`3D` をプロンプトに加える指定例や、Reactで `anatomy-figures` をインストールしてコンポーネントを使う例も示す。記事に記載された手順・機能の独立した動作確認と再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Ryan, “Anatomy · a skill for Claude Code,” https://skills.wheresryan.sh/anatomy

## 変更履歴

- 2026-12-22: 初回登録
