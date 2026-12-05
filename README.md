# ServerStudy

自宅サーバー（Hyper-V + Ubuntu Server）でサーバーサイドを勉強する記録。

- [用語集](glossary.md)

## 詳しいメモ

| フォルダ | 内容 |
|---|---|
| [virtualization/](virtualization/) | 仮想化・OS |
| [linux/](linux/) | Linux の操作 |
| [network/](network/) | ネットワーク |
| [ssh/](ssh/) | ssh |
| [web/](web/) | Web |
| [security/](security/) | 公開・セキュリティ |
| [container/](container/) | コンテナ（Docker） |

## 今の構成

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/architecture-container-dark.png">
  <img src="diagrams/architecture-container.png" alt="自宅サーバーの構成図：訪問者は HTTPS で Cloudflare に届き、トンネルで Ubuntu の cloudflared、nginx を通って、Docker のコンテナで動く健康診断 API へ流れる。隣にこれから足す予定の Hit & Blow（Java）。管理は自分の端末から Tailscale 経由の ssh だけ" width="100%">
</picture>

（[stack-diagram](https://github.com/caru-ini/stack-diagram) で作成。元の HTML は [diagrams/architecture-container.html](diagrams/architecture-container.html)。コンテナにする前の図は [diagrams/architecture.html](diagrams/architecture.html)）

```
iPhone ─ Wi-Fi ─ Windows（192.168.11.10:8080）
                    │ ポートフォワーディング
                    │ NATSwitch（192.168.100.0/24）
                    └ Ubuntu Server 26.04.1 LTS（192.168.100.10）── nginx（80）

iPhone・Mac（どこからでも）═ Tailscale ═ Ubuntu（100.114.194.19）

世界中のブラウザ ─HTTPS─ Cloudflare ═ トンネル ═ cloudflared（Ubuntu）─ nginx（localhost:80）
  https://test.hiromu-lab.dev                                              ├ test   → Hello のページ
  https://status.hiromu-lab.dev/api/status                                 └ status → コンテナ（127.0.0.1:8001）健康診断 API
```

## 通信経路

「どこから・どこへ・何番」の一覧（通信要件表）。**この表に載っていない通り道は、存在してはいけない。**

| どこから | どこへ | ポート | 用途 | 通り道 |
|---|---|---|---|---|
| 自宅 Wi-Fi の機器 | Windows `192.168.11.10` | 8080 | HTTP | Windows が Ubuntu の 80 番に転送 |
| Windows | Ubuntu `192.168.100.10` | 22 | ssh | NATSwitch |
| Windows | Ubuntu `192.168.100.10` | 80 | HTTP | NATSwitch |
| Tailscale の機器（iPhone、Mac など） | Ubuntu `100.114.194.19` | 22, 80 | ssh, HTTP | Tailscale |
| インターネット | `test.hiromu-lab.dev` | 443 | HTTPS | Cloudflare → トンネル → nginx の 80 番（→ [手順](security/cloudflare-tunnel-setup.md)） |
| インターネット | `status.hiromu-lab.dev` | 443 | HTTPS（API、合言葉が必要） | Cloudflare → トンネル → nginx の 80 番 → Docker のコンテナ `127.0.0.1:8001`（→ [健康診断 API](web/status-api.md)、[コンテナ](container/docker-status-api.md)） |
| インターネット | 自宅のグローバル IP | どれも | - | 入口なし（ルーターも ufw も閉じたまま） |

- 「HTTP」は、ブラウザでも `curl` でも iOS の `URLSession` でも同じ。扉から見ると区別はない
- ✅ ufw でデフォルト拒否にして、この表の通り道だけを許可している（→ [ファイアウォール（ufw）](security/firewall.md)）
- ✅ ssh は鍵でしか入れない（→ [ssh の強化](ssh/hardening.md)）
- 確認方法：設定は `sudo ufw status verbose`、中で開いているポートは `sudo ss -tlnp`、外からは `curl.exe --max-time 5` や Mac の `nc -vz IP ポート`

## ロードマップ

- [x] Hyper-V に Ubuntu Server を入れる
- [x] Windows から ssh で接続する
- [x] nginx で Web ページを表示する
- [x] ポートフォワーディングで iPhone から見る
- [x] 内部仮想スイッチを作って IP を固定する
- [x] Tailscale で、自分だけどこからでも入れるようにする
- [x] ssh の強化とファイアウォール
- [x] 自作の Web アプリ（API）を作って、nginx の裏で動かす（健康診断 API）
- [x] ドメイン + Cloudflare Tunnel で HTTPS 公開する（`https://test.hiromu-lab.dev`）
- [x] Mac からも Tailscale 経由で ssh できるようにする
- [ ] 運用保守（自動アップデート、ログ、バックアップ、デプロイ手順）
- [ ] コンテナ化：nginx と健康診断 API を Docker の箱で動かす（docker compose）
  - [x] 健康診断 API を Dockerfile でコンテナにする（→ [メモ](container/docker-status-api.md)）
  - [x] 公開中の `status.hiromu-lab.dev` をコンテナにつなぎ替える（[#2](https://github.com/hiromuota166/ServerStudy/issues/2)）
  - [ ] docker compose で nginx・健康診断 API・Hit & Blow（Java）をまとめて動かす
- [ ] Kubernetes：Ubuntu に k3s を入れて箱を任せ、Mac の `kubectl` から操作する
- [ ] Terraform（または OpenTofu）：Cloudflare の DNS やトンネルの設定をコードで管理する
