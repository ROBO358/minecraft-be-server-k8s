# minecraft-be-server-k8s

Kubernetes manifests for a Minecraft Bedrock Edition server using [`itzg/minecraft-bedrock-server`](https://github.com/itzg/docker-minecraft-bedrock-server).

Managed by Flux from [homelab-gitops](https://github.com/ROBO358/homelab-gitops).

## 接続情報

| 項目 | 値 |
|---|---|
| アドレス | `192.168.1.105` |
| ポート | `19132` (TCP / UDP) |

## 構成

| リソース | 内容 |
|---|---|
| Deployment | `itzg/minecraft-bedrock-server:stable`、strategy: Recreate |
| Service | LoadBalancer TCP / UDP 19132 (Cilium LB IPAM) |
| PVC | Longhorn 10Gi (`/data`)、毎日 Cloudflare R2 にバックアップ |
| CiliumNetworkPolicy | TCP / UDP ingress + HTTPS egress（バイナリDL用） |
| PrometheusRule | ダウン検知・再起動頻度・バックアップ停止アラート |

## サーバー設定

`manifests/deployment.yaml` の `env` を編集して反映する。設定変更後は Flux の apply または `kubectl apply -k manifests/` で適用。

詳細は [CLAUDE.md](./CLAUDE.md) を参照。

## バックアップ

毎日 4 時（JST）に、Longhorn が PVC を Cloudflare R2 に送り、30 世代を残す。サーバーは止めない。最後のバックアップから 36 時間たつか、一度も取れていないと、`MinecraftBEBackupStale` が Discord に届く。設定は homelab-gitops の `infrastructure/longhorn/config/` にある。

### world を戻す

admin の context が要る。

1. 戻したい時点のバックアップを選ぶ。

   ```sh
   kubectl get backups.longhorn.io -n longhorn-system --sort-by=.status.snapshotCreatedAt
   ```

2. 別の volume に復元し、サーバーが world を開けることを確かめる。world は `./worlds/restored/` に保存される。`BACKUP` を省くと最新を使う。動いているサーバーには影響しない。

   ```sh
   task restore-backup BACKUP=<名前>
   ```

3. 今の world も残すなら、`task download-world` で手元に保存する。
4. サーバーの world を置き換える。サーバーは作業の間だけ止まる。

   ```sh
   task upload-world LOCAL_WORLD_PATH="./worlds/restored/Bedrock level"
   ```

Longhorn を更新したら、手順 2 だけを実行して、復元できることを確かめる。
