# Docker基本コマンド一覧


Dockerイメージの操作
	イメージの取得（pull）
	イメージの作成（Dockerfileから）
	イメージの一覧表示
	イメージの詳細表示
	イメージのタグ設定
	イメージの削除
Dockerコンテナの生成、起動、停止
	コンテナの表示（状態確認）
	コンテナの生成
	コンテナの生成と起動
	停止したコンテナの起動
	稼働しているコンテナの停止
	コンテナの削除
	ネットワーク関連の設定をしてコンテナ実行
	共有ディレクトリを指定してコンテナ実行
そのほかの便利コマンド
	稼働しているコンテナでプロセスの実行
	コンテナの状況を確認
	コンテナ名を変更
	コンテナ差分を確認
	生成したコンテナをイメージとして保存する



## Dockerイメージの操作
### イメージの取得（pull）

$ sudo docker pull nvidia/cuda


### イメージの作成（Dockerfileから）

$ docker build -t test ./(Dockerfileが存在するディレクトリ)


### イメージの一覧表示

$ docker images


### イメージの詳細表示 

docker inspect イメージID　もしくは　リポジトリ名:タグ名


$ docker inspect 1cc6f1613121
$ docker inspect nvidia/cuda:latest


### イメージのタグ設定

```
$ sudo docker tag nvidia/cuda:latest cuda-test:0.2

$ sudo docker images
REPOSITORY                                                             TAG                            IMAGE ID            CREATED             SIZE
cuda-test                                                              0.2                            1cc6f1613121        6 weeks ago         2.24GB
nvidia/cuda                                                            latest                         1cc6f1613121        6 weeks ago         2.24GB

```

### イメージの削除
$ sudo docker rmi nvidia/cuda:latest
Untagged: nvidia/cuda:latest
Untagged: nvidia/cuda@sha256:2c7a92b1ca05a770addc715ed247c8235f1d9e96b8b032feaa426cd8f4c7535e
$ sudo docker images
REPOSITORY                                                             TAG                            IMAGE ID            CREATED             SIZE
cuda-test       



## Dockerコンテナの生成、起動、停止

###コンテナの表示（状態確認）
起動しているコンテナを表示

$ docker ps
起動停止関係なく生成されているコンテナを表示

$ docker ps -a
生成されているコンテナのIDのみ表示

$ docker ps -aq


###コンテナの生成
[使い方]

　docker create イメージID　もしくは　リポジトリ:タグ

$ docker create cuda-test:0.2
f28e686dc171ddeb493928f0a118c0d1c64fce58a14aa330d70c9a84915b39ad
$ docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                     PORTS               NAMES
f28e686dc171        cuda-test:0.2       "/bin/bash"              7 seconds ago       Created                                        kind_khorana
文字
通り生成(create)するだけなので、プロセスの実行(run)はしない。STATUSがcreatedになっており、runningではないことからも判断できる。

####コンテナの生成と起動
runコマンドでは上記のcreateとは異なり、コンテナの生成とプロセスの起動まで実施する。

[使い方]

　docker run -it --name=コンテナ名　コンテナイメージ名　実行したいコマンド(任意)

$ docker run -it --name="test-login" ubuntu:16.04 /bin/bash
上記の例では、bashを実行してコンテナの環境にログインできる。 オプションの意味は以下。

-i : コンテナの標準入出力を有効にする
-t：擬似ターミナルを有効にする(ttyの確保)
--name：コンテナに好きな名前をつける

実行したいコマンドは任意であるため指定しなくてもOK。指定しなかった場合は、Dockerfileで指定したコマンドが実行されるなど別の動きとなる。Dockerfileでもコマンドを指定していなかった場合は何も稼働しないので注意。

また、実行したいコマンドをバックグラウンドで実行するには -d オプションをつける。たとえばwebサーバなどを起動しておきたい時に使う。

$ docker run -d httpd

####停止したコンテナの起動
createにて生成しただけでプロセスを起動していないコンテナなどを起動する場合に使う。

[使い方]

　docker start コンテナID もしくは コンテナ名



####稼働しているコンテナの停止
[使い方]

　docker stop コンテナID もしくは コンテナ名

####コンテナの削除
[使い方]

　docker rm コンテナ名　もしくは　コンテナID

$ docker rm kind_khorana
コンテナの全消しする場合は以下のコマンドを実行する。

$ docker rm $(docker ps -aq)



###ネットワーク関連の設定をしてコンテナ実行
docker run によってコンテナを起動する時に以下のオプションを利用してネットワークの設定を付与できる。

-p ホストポート:コンテナポート
　　ホストとコンテナのポートを紐付けるポートフォワードの設定

--expose=ポート番号
　　指定したコンテナポートを解放

--add-host=ホスト名:IPアドレス
　　コンテナのhostsファイルにホスト名とIPアドレスを設定

--hostname=ホスト名
　　コンテナ自身のホスト名を指定

--net=host
　　コンテナがホストOSのネットワークを使う。この設定によりホストOSに接続できる端末はコンテナにもアクセスできるようになる。

設定例は以下。ホストポート8080とコンテナポート80をポートフォワードし、外部からのアクセスを通す。

$ docker run -p 8080:80 httpd




###共有ディレクトリを指定してコンテナ実行
ホストとコンテナでディレクトリを共有するためには-vオプションを利用する。

[使い方]

　docker run -v ホストのディレクトリ:コンテナのディレクトリ イメージ名

実行例は以下。

docker run -v /home/testprod/:/home/docker_test/ ubuntu
この設定でホストの/home/testprod/以下のファイルを編集すると、コンテナの/home/docker_test/以下のファイルも更新されるようになる。ディレクトリではなくファイルを指定して共有することも可能。



##そのほかの便利コマンド


###稼働しているコンテナでプロセスの実行
稼働中のコンテナに対して追加のプロセスを実行したいときに使う。

[使い方]

　docker exec -it コンテナIDもしくはコンテナ名 実行したいプロセス


たとえば稼働中のコンテナにsshでアクセスしログやリソース状況を確認したい時に使える。

$ docker exec -it コンテナ名 /bin/bash



###コンテナの状況を確認
[使い方]

　docker top コンテナIDもしくはコンテナ名

###コンテナ名を変更
[使い方]

　docker rename 元のコンテナ名 新しいコンテナ名

###コンテナ差分を確認
diffコマンドによってコンテナイメージで生成されたときと現在のコンテナの環境の差分を表示できる。

[使い方]

　docker diff コンテナIDもしくはコンテナ名

$ docker diff test_container
C /root
A /root/.bash_history
C /usr
C /usr/local
C /usr/local/etc
左側のラベルは、Aが追加（Add）、Dが削除（Delete）、Cが変更（Change）を表している。 何も差分がないときは何も表示されない。

このdiffを定期的に監視し、差分を検知したらイメージを作成する、とすれば環境の変更に対して自動でイメージ作成することができる。

###生成したコンテナをイメージとして保存する
[使い方]

　docker commit コンテナIDもしくはコンテナ名 イメージ名:タグ

