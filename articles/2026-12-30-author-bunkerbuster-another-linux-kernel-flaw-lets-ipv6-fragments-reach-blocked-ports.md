---
name: "BunkerBuster: another Linux kernel flaw lets IPv6 fragments reach blocked ports"
genre: "article"
url: "https://kyberkit.com/en/articles/linux-bunkerbuster-ipv6-fragments-cve-2026-157642"
published: "2026-12-30"
flags: ["unverified"]
risk_notes: "ディストリビューション別の修正状況は記事の2026-12-30時点の記述です。Debian Security Trackerは2027-01-01確認時点でbookwormとtrixieの修正版を掲載しているため、現況の判断には各配布元の最新情報を確認してください。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2138113480838549561"]
fetched_at: "2027-01-01T12:05:35.911972+00:00"
---

# BunkerBuster: another Linux kernel flaw lets IPv6 fragments reach blocked ports

## テーマ

- LinuxカーネルのCVE-2026-157642（BunkerBuster）について、IPv6フラグメントを再構成する際にトランスポートヘッダーの位置を誤って扱い、ファイアウォールが検査する宛先ポートとカーネルが配送するポートが食い違う仕組みを解説する記事。影響条件、確認方法、更新と緩和策をまとめています。

## 著者の主張

- Kyberkitは、IPv6フラグメントが外部から到達し、conntrackで再構成され、ファイアウォールが何らかの通信を許可する構成で問題が成立し得ると説明しています。記事は、`uname -r`で稼働カーネルを確認して配布元の勧告と照合すること、`ip -6 addr show scope global`でグローバルIPv6アドレスを確認すること、`lsmod | grep nf_defrag_ipv6`で関連モジュールを調べることを案内しています。修正カーネルへの更新後に再起動すること、サービスをファイアウォールだけに依存させないこと、条件を確認した上でIPv6無効化や境界機器でのIPv6フラグメント破棄を検討することも提案しています。Ubuntu 24.04とArch Linuxでの再現、SSHへの接続実演は、記事が引用するIkotas Labsの報告です。

## 裏取り・注意点

- Kyberkit記事には公開日2026-12-30と「自らは検証していない」旨の記載があります。Ikotas Labsの一次資料は2026-12-28付で、UbuntuおよびArch Linuxでの再現、影響条件、修正が含まれる上流カーネル版を報告しています。Debian Security Trackerは2027-01-01確認時点でbookwormとtrixieの修正版を掲載しており、記事中の配布状況は掲載時点の情報として扱ってください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Kyberkit記事: https://kyberkit.com/en/articles/linux-bunkerbuster-ipv6-fragments-cve-2026-157642
Ikotas Labs一次資料: https://ikotaslabs.com/en/news/2026-12-28
Debian Security Tracker: https://security-tracker.debian.org/tracker/CVE-2026-157642

## 変更履歴

- 2027-01-01: 初回登録
