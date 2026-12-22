---
name: "mackerel-agent Linux版の一時ディレクトリ脆弱性と対応方法（JVNVU#96673373）"
genre: "article"
url: "https://jvn.jp/en/vu/JVNVU96673373/index.html"
published: "2026-12-21"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2135017798023913738"]
fetched_at: "2026-12-22T19:27:28.347437+00:00"
---

# mackerel-agent Linux版の一時ディレクトリ脆弱性と対応方法（JVNVU#96673373）

## テーマ

- Hatenaのmackerel-agent Linux版パッケージにある一時ディレクトリのアクセス権不備（CVE-2026-154848）と、影響確認・更新・一時回避の手順。

## 著者の主張

- 投稿者は、対象がLinux版パッケージの0.35.1以上0.89.0未満で、修正版が0.89.0と説明しています。また、設定の再読み込みとエージェント再起動まで必要としています。投稿者の説明は独立した実機検証を示すものではありません。

## 裏取り・注意点

- JVNは対象をmackerel-agent for Linuxの0.35.1以上0.89.0未満、影響をログイン可能な利用者によるプラグイン実行権限でアクセスできるファイルの改変とし、修正版を0.89.0と記載しています。開発元の告知では、`mackerel-agent version`等によるバージョン確認、rpm/deb向け更新コマンド、更新後の`sudo systemctl daemon-reload`と`sudo systemctl restart mackerel-agent`を案内しています。更新できない場合は`/var/tmp/mackerel-agent`の権限を確認し、値が`777`ならエージェント停止、ディレクトリ削除、root:root・権限1777で再作成、エージェント起動、状態確認を行う手順です。開発元はディレクトリ削除で差分計算用ファイルも消え、一部メトリックが一時的に投稿されない場合があると注意しています。これは公式告知に記載された手順であり、ここでは実機適用・再現性を独立確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- JVN脆弱性情報 https://jvn.jp/en/vu/JVNVU96673373/index.html
開発元告知（手順・注意点） https://mackerel.io/ja/blog/entry/announcement/20261221

## 変更履歴

- 2026-12-22: 初回登録
