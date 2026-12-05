# 健康診断 API を Docker のコンテナで動かす

issue：[#1](https://github.com/hiromuota166/ServerStudy/issues/1)（コンテナで動かす）、[#2](https://github.com/hiromuota166/ServerStudy/issues/2)（公開中の URL をコンテナにつなぎ替える）

## ひとことで言うと
systemd で動かしていた [健康診断 API](../web/status-api.md) を、Dockerfile を書いてコンテナにした。
最初は今までの方（`127.0.0.1:8000`）を止めずに、コンテナを `127.0.0.1:8001` で並べて動かして比べた（#1）。
そのあと nginx の行き先をコンテナに切り替えて、systemd の方は止めた（#2）。今の `status.hiromu-lab.dev` はコンテナが返している。

```
前： nginx（80）→ uvicorn（127.0.0.1:8000、systemd）
今： nginx（80）→ コンテナ（127.0.0.1:8001）→ uvicorn（コンテナの中の 0.0.0.0:8000）
```

## なぜコンテナにするのか

| 今の困りごと | コンテナにすると |
|---|---|
| アプリ同士で Python や Java のバージョンがぶつかる。Ubuntu を更新したら Python も変わって、全部こわれることがある | アプリごとに自分専用の Python や Java を持てる |
| サーバー上で `main.py` を直接書き換えるので、戻せない・作り直せない | イメージを差し替えるだけ。前のイメージに戻すのも簡単。Dockerfile があれば作り直せる |
| 1つのアプリが乗っ取られると、cloudflared の鍵なども同じ Ubuntu にあるので届いてしまう | 被害がコンテナの中で止まりやすい |

## 言葉

| Docker | 意味 | iOS でいうと |
|---|---|---|
| Dockerfile | 箱の作り方を書いたファイル | Xcode のプロジェクト設定 |
| イメージ | Dockerfile から作った、できあがりの箱 | アーカイブした `.ipa` |
| コンテナ | イメージを起動して動いているもの。1つのイメージからいくつでも起動できる | iPhone で起動中のアプリ |

Dockerfile は **自分で書いたアプリごとに1つ** 書く。nginx や cloudflared のような他人のソフトは、公式のイメージをそのまま使う。

## VM とコンテナの入れ子

```
自宅 PC（Windows 11）
└─ Hyper-V
   └─ VM：Ubuntu Server
      ├─ Ubuntu に直接入れるもの（サーバーを管理する道具）
      │   ・OpenSSH / Tailscale / ufw / Docker
      └─ Docker の上で動くコンテナたち（アプリ）
          ・健康診断 API   ・（これから）Java のアプリ、nginx、cloudflared …
```

| | VM | コンテナ |
|---|---|---|
| たとえ | 土地の上に建てた **建物** | 建物の中の **部屋** |
| 中身 | OS まるごと | アプリと、それに要る道具だけ |
| カーネル（OS の中心） | 建物ごとに自分のもの | 同じ建物の部屋で **共有** |
| 増やすとき | マシンを増やしたいとき（k3s の練習で何台も用意する、など） | アプリを増やしたいとき |

## 1. Docker を入れる

- 公式の手順で Docker Engine を入れた：https://docs.docker.com/engine/install/ubuntu/
- `sudo docker run hello-world` で確認
- `sudo` なしで `docker` を打つと `permission denied ... docker.sock` になる。`hiromu` を `docker` グループに入れると `sudo` なしで使える
  - ただし **docker グループ ≒ root と同じ力**
  - グループに入ったら、**ssh を `exit` して入り直さないと反映されない**。`groups` で確認

## 2. `requirements.txt` を作る

```
cd ~/status-api
source .venv/bin/activate          # venv の pip を使う
pip freeze > requirements.txt      # 画面に出る一覧をファイルに書き込む
```

- 最初 `pip freeze requirements.txt` と打った → **ファイルはできない**。`pip freeze` は画面に出すだけで、ファイルに書くにはシェルの `>` を使う
- venv に入らずに実行すると、Ubuntu 全体の一覧が出てしまう
- venv を使うのは **ここだけ**。コンテナはもともと「このアプリ専用の Python」なので、中では venv はいらない

## 3. Dockerfile と .dockerignore

`~/status-api/Dockerfile`：

```dockerfile
FROM python:3.14.4-slim

WORKDIR /app

COPY ./requirements.txt /app/

RUN pip install -r requirements.txt

COPY . /app

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

`~/status-api/.dockerignore`：

```
/.venv
```

| 行 | 意味 |
|---|---|
| `FROM` | 土台のイメージ。`3.14.4` まで細かく決めると、いつビルドしても同じ Python になる（`latest` だと変わる） |
| `WORKDIR /app` | コンテナの中の作業フォルダ。この後の `COPY` や `RUN` はここが基準 |
| `COPY ./requirements.txt /app/` | ライブラリの一覧だけを先に入れる。**左が手元、右が箱の中**（どこから → どこへ） |
| `COPY . /app` | ビルドコンテキスト（下で説明）の中身を全部コピー。`.dockerignore` に書いたものは除く |
| `RUN` | イメージを作るときに1回だけ実行する |
| `CMD` | コンテナが起動したときに実行するコマンド。systemd の `ExecStart` にあたる |

### イメージの中身：透明なシートの束

Dockerfile の1行ごとに、**その行で増えたファイルだけを描いた透明なシート（レイヤー）**が1枚できる。重ねて上から見ると1つの `/` に見える（SwiftUI の `ZStack` のような重なり方）。

```
 シート5  COPY . /app                 /app/main.py ...
 シート4  RUN pip install             /usr/local/lib/python3.14/site-packages/fastapi/ ...
 シート3  COPY ./requirements.txt     /app/requirements.txt
 シート2  WORKDIR /app                /app/（空のフォルダ）
 シート1  FROM python:3.14.4-slim     /bin/...  /usr/local/bin/python3 ...
```

- **「ライブラリが焼き付けられる」＝ シート4**。`pip install` で増えた fastapi などのファイルが、そのまま1枚のシートとして保存される
- 起動のたびに `pip install` はしない。シートを重ねて `/` として見せるだけ
- シートは書き換えられない。起動すると一番上に空の書き込み用シートが1枚乗り、動いている箱の中で変えたものはそこにだけ書かれる。`docker rm` で消える
- 実物を見る：`docker inspect -f '{{.State.Pid}}' status-api` で番号を出して、`sudo ls /proc/<番号>/root/usr/local/lib/python3.14/site-packages`
- `CMD` だけは build のときに何もしない。「起動したら uvicorn」というメモを貼るだけ

### 並び順：変わりにくいものを先に（ビルドキャッシュ）

`docker build` は下のシートから順に「前と同じなら使い回す（`CACHED`）」。**1枚でも作り直しになったら、その上は全部作り直し**。

最初は `COPY . /app` → `RUN pip install` の順だった。これだと `main.py` を1文字直しただけで `pip install`（12 秒）までやり直しになる。

```
前の並び                          main.py を直すと
 RUN pip install                  ✕ 作り直し（下が変わったから）
 COPY . /app                      ✕ 作り直し
 WORKDIR / FROM                   ○ 使い回し

今の並び                          main.py を直すと
 COPY . /app                      ✕ 作り直し（コピーするだけなので一瞬）
 RUN pip install                  ○ 使い回し
 COPY ./requirements.txt          ○ 使い回し
 WORKDIR / FROM                   ○ 使い回し
```

- `requirements.txt` ≒ iOS の `Package.resolved`。Swift のファイルを直しても SPM のパッケージは取り直さないのと同じ
- `COPY` が2回になるのは、この形の決まった書き方。「変わりにくい材料」と「変わりやすい材料」を2回に分けて渡している
- Docker は日付ではなく **中身** で比べる。`touch main.py` では作り直しにならない
- つまずいた所：`RUN pip install` を `COPY` より前に出しただけだと、箱の中にまだ `requirements.txt` がなくて失敗する。`COPY ./requirements.txt` だけだと「どこへ」がなくて失敗する

### つまずいた所

- `CMD ["python", "main.py"]` → `main.py` は `app` を作るだけで終わる。**`CMD` が終わるとコンテナも止まる**。systemd と同じく uvicorn で起動する
- `WORKDIR /` → Linux の一番上のフォルダに `main.py` が散らばる。アプリ専用の `/app` にする
- `--host 127.0.0.1` のまま → コンテナの中の 127.0.0.1 は **コンテナ自身**。外から `-p` で入ってきた通信が届かない。中は `0.0.0.0` で広く受けて、**ホストの入口（`-p`）で絞る**
- `.dockerignore` がないと `.venv` までイメージに入る
- **API キーの入ったファイルをアプリのフォルダに置かない**。`COPY .` でイメージに入ってしまう

## 4. ビルドする

```
sudo docker build -t status-api-slim .
sudo docker images
```

- 最後の `.` は **ビルドコンテキスト**（材料にするフォルダ）。ないと `requires 1 argument`
- `-t` を付け忘れると、名前のない **dangling イメージ** になって `docker images` に出てこない（ログに `naming to moby-dangling@...`）
- `-t` で名前だけ付けると、タグは自動で `:latest`。「最新」という意味ではなく「タグを書かなかったとき」の名前
- 2回目のビルドは一瞬。Dockerfile の1行ごとの結果を取っておいて（キャッシュ）、変わっていなければ使い回す
- 最近の Docker では `docker build` の中身は `buildx`。エラーに `docker buildx build` と出ても同じもの
- build し直しただけでは、動いているコンテナは古いイメージのまま。`docker rm -f status-api` → `docker run` で入れ替える（＝デプロイの基本の流れ）

### slim で小さくなった

| イメージ | DISK USAGE（展開後） | CONTENT SIZE（圧縮、ダウンロードの大きさ） |
|---|---|---|
| `python:3.14.4` を土台 | 1.67GB | 430MB |
| `python:3.14.4-slim` を土台 | **232MB** | **59.2MB** |

- 大きさのほとんどは土台の分。フル版にはコンパイラなどの開発用の道具まで入っている
- slim は Python を動かすのに要るものだけ。中の道具が少ない ＝ 攻撃に使われるものも少ない
- fastapi・uvicorn・psutil は組み立て済みで配られているので slim で入る。入れるときにコンパイルが要るライブラリだと slim では `pip install` が失敗することがある

## 5. 起動する

```
sudo docker run --name status-api -p 127.0.0.1:8001:8000 --env-file /etc/status-api.env -d status-api-slim
```

| オプション | 意味 |
|---|---|
| `--name status-api` | コンテナの名前 |
| `-p 127.0.0.1:8001:8000` | ホストの `127.0.0.1` の 8001 番 → コンテナの 8000 番 |
| `--env-file /etc/status-api.env` | systemd と同じ合言葉のファイルを渡す。キーはイメージに入らない |
| `-d` | 裏で動かす。付けないと画面がログに占領され、`Ctrl+C` でコンテナも止まる |

### つまずいた所

- **オプションはイメージ名より前**。`docker run [OPTIONS] IMAGE [COMMAND]` なので、イメージ名より後ろはコンテナの中で実行するコマンドになる
  - `docker run status-api-slim --name ...` → `exec: "--name": executable file not found`（`--name` というプログラムを探してしまった）
  - 記事の新旧に関係なく、ずっとこの決まり。迷ったら `docker run --help` の `Usage` 行を見る
- `--env-file status-api-slim` → `--env-file` は **すぐ後ろの1つをファイルのパスとして持っていく**。イメージ名を取られて `requires at least 1 argument`
- env を渡さずに起動 → `KeyError: 'STATUS_API_KEY'` で落ちる
- 失敗したコンテナも **止まったまま残る**。同じ名前で作ると `Conflict. The container name "/status-api" is already in use`
  - これは HTTP の **409 Conflict**。`docker` コマンドは裏の Docker 本体（daemon）に API でお願いしているだけ（`Error response from daemon`）
  - `sudo docker ps -a` で確認、`sudo docker rm status-api` で消す
- `--env-file` は `"` も値の一部として読む（systemd は外して読む）。`STATUS_API_KEY="..."` と書いてあると 401 になる

### `-p` に 127.0.0.1 を付ける理由（大事）

`-p 8001:8000` だけだと **全部のアドレス（`0.0.0.0`）で待ち受ける**。しかも **Docker が開けたポートは ufw を素通りすることがある**（Docker が自分でパケットの通り道を書き換えるため）。
→ https://docs.docker.com/engine/network/packet-filtering-firewalls/

```
sudo ss -tlnp | grep 8001
```

| `-p` の書き方 | `ss` の左側 | 意味 |
|---|---|---|
| `8001:8000` | `0.0.0.0:8001` | どこからでも受ける（ufw で閉じたつもりでも届くかも） |
| `127.0.0.1:8001:8000` | `127.0.0.1:8001` | サーバーの中からだけ |

- 右側の `0.0.0.0:*` は相手側の欄で、「相手はまだ決まっていない」という意味。開いているわけではない
- `docker-proxy` は「8001 番に来たものをコンテナの 8000 番へ渡す係」
- 入門記事は自分のパソコンで試す前提のことが多く、`127.0.0.1` を付けていない。**公開しているサーバーでは一段きびしくする**

## 6. 確かめる

```
curl -H "X-API-Key: <キー>" http://127.0.0.1:8001/api/status   # コンテナ → JSON
curl -i http://127.0.0.1:8001/api/status                        # キーなし → 401 {"detail":"unauthorized"}
curl -H "X-API-Key: <キー>" http://127.0.0.1:8000/api/status   # systemd の方も → JSON
```

### 気づいたこと：コンテナの中から見ても、値が Ubuntu 全体と同じ

8000 番（systemd）と 8001 番（コンテナ）の JSON は、メモリの total（3397MB）、CPU の数（3）、ディスク（60.7GB）、起動してからの時間（240.3 時間）まで同じだった。

- メモリ・CPU・起動時間は、psutil が `/proc` から読む。`/proc` は **カーネル** が見せている情報で、コンテナは Ubuntu とカーネルを **共有** しているので同じ値が見える
- ディスクも、コンテナのファイルが Ubuntu と同じディスクの上にあるので同じ
- VM だったら、中から見えるのは VM に割り当てた分だけ。**VM とコンテナの分かれ方の強さの違い** が数字で見えた

## よく使うコマンド

| コマンド | 何をするか |
|---|---|
| `docker build -t 名前 .` | 今のフォルダを材料にイメージを作る |
| `docker images` | イメージの一覧と大きさ |
| `docker rmi 名前` | イメージを消す |
| `docker run [オプション] イメージ` | コンテナを作って起動する |
| `docker ps` / `docker ps -a` | 動いているコンテナ / 止まっているものも含めた一覧 |
| `docker logs 名前` | コンテナのログ（`-f` で流れ続けるログを見る） |
| `docker stop 名前` / `docker rm 名前` | 止める / 消す |
| `docker exec -it 名前 sh` | コンテナの中に入る |
| `docker rm -f 名前` | 動いていても止めてから消す |
| `docker update --restart unless-stopped 名前` | 動いているコンテナに restart policy を付ける |
| `docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' 名前` | restart policy を見る |
| `docker history イメージ` | レイヤー（シート）の一覧と大きさ |
| `docker exec 名前 printenv 変数名 \| head -c 1` | 環境変数の1文字目だけ見る（キー全体を画面に出さない） |

## 7. 公開中の URL をコンテナにつなぎ替える（#2）

### 構成図

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../diagrams/architecture-container-dark.png">
  <img src="../diagrams/architecture-container.png" alt="コンテナ化したあとの構成図：nginx から 8001 番で Docker の中の健康診断 API（Python 3.14）につながる。隣に、これから足す予定の Hit & Blow（Java 21）のコンテナがある。psutil は Ubuntu の /proc を読む" width="100%">
</picture>

（元の HTML は [diagrams/architecture-container.html](../diagrams/architecture-container.html)）

- nginx の行き先が `:8001`（Docker が開けた入口）になり、その先はコンテナの中の uvicorn `:8000`
- 健康診断 API（Python 3.14）と Hit & Blow（Java 21、予定）は、**別々の箱で、それぞれ自分の言語のバージョンを持つ**
- psutil の矢印は Docker の枠の外に出て `/proc` に届く。カーネルを Ubuntu と共有しているので、Ubuntu 全体の値が見える

### 手順と、止まらない順番

```
① コンテナに restart policy を付ける            → 止まらない
② nginx の proxy_pass を 8000 → 8001 にして reload → 止まらない（reload は止めずに読み直す）
③ 外から叩いて、docker logs に届いたのを確かめる   → 止まらない
④ systemd の status-api を stop と disable        → 止まらない（もう誰も 8000 を使っていない）
⑤ sudo reboot で確かめる                         → ここだけ止まる
```

**新しい方を横で動かしておいて、入口（nginx）の矢印だけ付け替える** ＝ **ブルーグリーンデプロイ**。戻すときも矢印を戻すだけ。

```
            nginx（入口）
           ／        ＼
  ブルー：systemd     グリーン：コンテナ
  127.0.0.1:8000      127.0.0.1:8001
```

#### ① restart policy

```
docker update --restart unless-stopped status-api
docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' status-api   # unless-stopped
```

| | 落ちたとき | サーバー再起動 | 自分で `docker stop` したあとに再起動 |
|---|---|---|---|
| `always` | 起こし直す | 起動する | 起動する |
| `unless-stopped` | 起こし直す | 起動する | **起動しない**（止めたままにしてくれる） |

- `docker update` は動いているコンテナにそのまま効く。`docker restart` はいらなかった
- `docker ps` には restart policy は出ない。`docker inspect` で見る

#### ② nginx を切り替える

```
sudo cp /etc/nginx/sites-available/status /etc/nginx/sites-available/status.bak   # 戻す用
sudo nano /etc/nginx/sites-available/status                                       # proxy_pass を 8001 に
sudo nginx -t && sudo systemctl reload nginx
```

- `nginx -t` も `sudo` が要る。なしだと `syntax is ok` の後に `/run/nginx.pid ... Permission denied` → `test failed`（書き方ではなく権限の問題）
- `reload` は単体のコマンドではない。systemd に「nginx を reload して」と頼む `systemctl reload nginx`
- `&&` は「左が成功したときだけ右を実行」。壊れた設定を読ませる事故を防ぐ
- `sites-available` に置いた `.bak` は、`sites-enabled` にリンクしない限り nginx は読まない

#### ③ 届いたか確かめる

```
docker logs -f status-api      # サーバーで流しっぱなしにして
curl -H "X-API-Key: <キー>" https://status.hiromu-lab.dev/api/status   # スマホや Mac から
```

`"GET /api/status HTTP/1.0" 200 OK` が流れれば、コンテナに届いている。

- `HTTP/1.0`：nginx は奥に渡すとき、指定しないと HTTP/1.0 で話す。スマホ ↔ Cloudflare とは別の会話
- **ログに出る送り主の IP が変わった**
  - systemd のとき：本当の送り主（スマホのグローバル IP）が出ていた。uvicorn は「127.0.0.1 から来たなら `X-Forwarded-For` ヘッダーを信じる」初期設定で、渡してくる nginx が 127.0.0.1 だったから
  - コンテナのとき：`172.17.0.1`（`docker0` の Ubuntu 側の住所）が出る。渡してくる相手が 127.0.0.1 ではないので、ヘッダーを信じない
  - 本当の送り主をログに残すなら、nginx で `CF-Connecting-IP` を使う（CLAUDE.md の「余裕があれば」）
  - **グローバル IP の入ったログは公開する場所に貼らない**

#### ④ systemd の方を止める

```
sudo systemctl disable --now status-api
systemctl is-active status-api     # inactive
systemctl is-enabled status-api    # disabled
```

| コマンド | 今動いているもの | 再起動したとき |
|---|---|---|
| `stop` | 止める | **また起動する** |
| `disable` | 止めない | 起動しない |
| `disable --now` | 止める | 起動しない |

- `systemctl status` の `Loaded: ... ; enabled;` が自動起動、`Active:` が今の状態
- 最初 `disable statu-api` と打ちまちがえて `Unit statu-api.service does not exist`。Tab で補完すると防げる
- unit ファイルと venv は消していない。戻すときは nginx を 8000 に戻して `sudo systemctl enable --now status-api`

#### ⑤ 再起動する

`sudo reboot` の直後は JSON が返らず、数秒後に返った。部品が順番に起き上がるから。

```
Ubuntu 起動 → systemd（PID 1）が順に起こす
  ├ nginx
  ├ cloudflared → Cloudflare にトンネルをつなぎ直す（数秒かかる）
  └ Docker 本体（docker.service が enabled）
      └ unless-stopped のコンテナを起動 → 健康診断 API
```

| まだ起きていないもの | スマホに返るもの |
|---|---|
| Ubuntu 全体、または cloudflared | Cloudflare のエラーページ |
| コンテナだけ | 502 Bad Gateway |

- コンテナを起こすのは Docker、**Docker を起こすのは systemd**
- 1台だと再起動中は必ず止まる。本番はサーバーを2台以上にして1台ずつ再起動する
- デプロイ（`docker rm -f` → `docker run`）のときも数秒止まる。止めたくなければ今回と同じブルーグリーン。これを自動でやるのが Kubernetes のローリングアップデート

## 次

- 2つ目のアプリ（Hit & Blow、Java）ができたら、**docker compose** で nginx・健康診断 API・Hit & Blow をまとめて動かす
- ログに本当の送り主を残す（`CF-Connecting-IP`）
