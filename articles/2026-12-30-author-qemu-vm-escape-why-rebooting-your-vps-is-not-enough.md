---
name: "QEMU VM escape: why rebooting your VPS is not enough"
genre: "article"
url: "https://kyberkit.com/en/articles/qemu-vhost-net-cve-2026-137688-vm-escape"
published: "2026-12-30"
flags: ["unverified"]
risk_notes: "記事のパッケージ状況は2026-12-30時点の記述であり、変動し得る。Proxmox VEの11.1.3-5は不完全で11.1.3-7を使うべきという記事の補足は、Red HatのCVE資料だけでは裏付けられない。記事は自身で手順の実機検証をしていないと明記している。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2138113480838549561"]
fetched_at: "2027-01-01T12:06:47.404414+00:00"
---

# QEMU VM escape: why rebooting your VPS is not enough

## テーマ

- QEMUのvhost-net実装にあるCVE-2026-137688について、影響するVM構成、侵害兆候の確認、修正版への更新後に必要なVMの完全停止・起動、およびlibvirtでvhost-netを無効化する手順を説明する記事。

## 著者の主張

- 著者は、QEMU 5.1.0以降でvirtio-netとvhost-netを使う構成が影響を受けるとし、VM内から再起動するだけではホスト側のQEMUプロセスが古いコードを使い続けるため不十分だと説明する。Proxmox VE 9ではpve-qemu-kvm 11.1.3-7への更新後に各VMを完全停止・起動するか、修正済みノードへライブ移行するよう案内。修正版がないlibvirt環境向けには、VMを停止して各virtioインターフェースに<driver name='qemu'/>を設定し、起動後にQEMUプロセスのvhost-net利用有無を確認する手順を掲載している。ネットワーク性能低下とホストCPU負荷増加の可能性、確認候補となるクラッシュ・不審なプロセス・アカウント等も挙げる。

## 裏取り・注意点

- Red HatのCVE資料は、vhost-net経路を使うvirtio-netゲストで解放済みQEMUヒープへの書き込みが起こり、QEMUプロセス内のコード実行が実証されたこと、RHEL 6・7・8.4は影響を受けないことを説明している。同資料はlibvirtで<backend type='qemu'/>を使う回避手順と、VMの完全停止・起動が必要なこと、CPU負荷増加とスループット低下の可能性も示す。Red Hatはこの回避策の効果について独立検証されていないと明記する。記事自身も、攻撃成功率は発見者による報告であり再現していないと明記。パッケージ状況は記事の2026-12-30時点の整理で、現在の状態を示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://kyberkit.com/en/articles/qemu-vhost-net-cve-2026-137688-vm-escape
Red Hat CVE情報・回避手順: https://access.redhat.com/security/cve/cve-2026-137688
Red Hat Bugzilla記録: https://bugzilla.redhat.com/show_bug.cgi?id=CVE-2026-137688

## 変更履歴

- 2027-01-01: 初回登録
