---
name: "グループウェアをオンプレミスで構築する｜データベースなしの PHP で自社サーバーに置く設計"
genre: "article"
url: "https://exbridge.jp/vibeblog/2026-12-17-groupware-on-premise-jisha-server-php.html"
published: "2026-12-17"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/xb_bittensor/status/2133451154201706625"]
fetched_at: "2026-12-25T08:18:51.046048+00:00"
---

# グループウェアをオンプレミスで構築する｜データベースなしの PHP で自社サーバーに置く設計

## テーマ

- Kurage Vibe Groupware と Core を例に、PHPで動くオンプレミスのグループウェアの設計と確認方法を解説する記事。JSON台帳の更新、ログイン、AI向けMCPの読み取り権限、改修後の検証を扱う。

## 著者の主張

- 著者は、JSONの読み取りから更新までをロック内に収め、読み取れない台帳を空データで上書きしない設計を紹介する。Coreでは KVGWC_AUTH で認証方式を選び、Google Workspace のドメインや Microsoft 365 のテナントIDを設定する。AI向けの読み取り範囲は人が確認し、改修後は php scripts/check_kvgwc.php を実行し、kvgw では php scripts/check_kvgw.php も実行するよう説明している。

## 裏取り・注意点

- 記事本文で設計と手順の説明を確認した。unverified。実用性・再現性は独立に確認していない。著者は .htaccess が効かない環境もあるとして、配置後にデータディレクトリへのアクセスが403になるか確認し、公開される場合は KVGWC_DATA_DIR で公開フォルダ外へ移すよう案内している。バックアップの復元、部署別の権限、実際の人数での応答も確認事項として挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 株式会社エクスブリッジ、小嶋 篤（BittensorMan）、2026年12月17日公開。記事本文 https://exbridge.jp/vibeblog/2026-12-17-groupware-on-premise-jisha-server-php.html

## 変更履歴

- 2026-12-25: 初回登録
