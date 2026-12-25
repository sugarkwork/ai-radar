---
name: "Linuxサーバー構築で最初にやること｜Ubuntu 22.04 に SSH を入れたあと、git・Docker・スリープ止め・ufw の順で整える"
genre: "article"
url: "https://exbridge.jp/vibeblog/2026-12-23-linux-server-kouchiku-saisho-ni-yaru-koto.html"
published: "2026-12-23"
flags: ["unverified"]
risk_notes: "unverified。記事の手順は実機で再現確認していない。Dockerグループへの追加は強い権限を与えるため運用者を限定する。NodeSourceのスクリプトを管理者権限で実行する手順は内容を確認してから使用する。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/xb_bittensor/status/2136256192645386581"]
fetched_at: "2026-12-25T05:06:56.876045+00:00"
---

# Linuxサーバー構築で最初にやること｜Ubuntu 22.04 に SSH を入れたあと、git・Docker・スリープ止め・ufw の順で整える

## テーマ

- Ubuntu Desktop 22.04を社内サーバーにする初期設定。SSH、git、Docker、Python、スリープ停止、時刻、ufwの設定を順に説明。Claude Codeに渡す手順と確認方法も掲載する。

## 著者の主張

- 小嶋篤氏はUbuntu 22.04.5 LTSの小型PCを社内サーバーにした事例として紹介。SSH接続後に基本パッケージとDockerを導入し、スリープ関連のtargetをmask、起動先をmulti-user.targetに変更、日本時間を設定する。ufwはOpenSSHを許可してから有効化する。別端末でSSH再接続を確認し、必要に応じてApache・PHP・SQLiteや社内HTTPSの設定を追加する手順を示す。

## 裏取り・注意点

- unverified。作者の事例と手順は記事で確認した。実機での再現性は未確認。SSHのポートや既存のファイアウォール設定が異なる環境では許可ルールを確認し、再接続できるまで既存接続を維持する。Docker導入後の再ログイン、Windows側の証明書登録とhosts変更に管理者権限が要る点にも注意。HTTPS用の証明書生成の詳細は記事内で完結していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 株式会社エクスブリッジ、執筆者 小嶋 篤、2026年12月23日公開。https://exbridge.jp/vibeblog/2026-12-23-linux-server-kouchiku-saisho-ni-yaru-koto.html

## 変更履歴

- 2026-12-25: 初回登録
