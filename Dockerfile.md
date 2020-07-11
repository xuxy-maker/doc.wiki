#Dockerfile



http://docs.docker.jp/engine/reference/builder.html

------------


Dockerfileとは

「Dockerfile」ファイルは、プログラムのビルドでよく利用されるmakeツールの「Makefile」ファイルと同様に、Dockerコンテナーの構成内容をまとめて記述するシンプルなテキスト形式のファイルです。*




|命令        |用途  |
|-----------|----------------------------|
|FROM		|元となるDockerイメージの指定    |
|MAINTAINER	|作成者の情報                |
|RUN		|コマンドの実行	             |
|ADD		|ファイル／ディレクトリの追加 |
|CMD		|コンテナーの実行コマンド 1	 |
|ENTRYPOINT	|コンテナーの実行コマンド 2  |
|WORKDIR	|作業ディレクトリの指定	     |
|ENV		|環境変数の指定	             |
|USER		|実行ユーザーの指定          |
|EXPOSE		|ポートのエクスポート        |
|VOLUME		|ボリュームのマウント        |




##Dockerfileの一例
nginxサーバーを作るためのDockerfile

```

	FROM centos:6
	MAINTAINER soushi <webservice@soushi.jp>
	RUN rpm -ivh http://nginx.org/packages/centos/6/noarch/RPMS/nginx-release-centos-6-0.el6.ngx.noarch.rpm
	RUN yum -y install nginx
	ENTRYPOINT /usr/sbin/nginx -g 'daemon off;' -c /etc/nginx/nginx.conf
	RUN sed -i -e "/^http/a \ \ \ \ server \{\n\tlocation \/ \{\n\t\troot \/var\/www\;\n\t\}\n\n\ \ \ \ \}" /etc/nginx/nginx.conf

	# Define mountable directories.
	VOLUME ["/etc/nginx/sites-enabled", "/etc/nginx/certs", "/var/log/nginx", "/var/www"]

	# Define working directory.
	WORKDIR /etc/nginx

	# Define default command.
	CMD ["nginx"]

	# Expose ports.
	EXPOSE 80
	EXPOSE 443
	
```


コンテナが起動しない場合
1 ENTRYPOINTに引数を書く場合、それぞれをダブルクォーテーションで囲う。

!これは誤り
ENTRYPOINT ["/usr/bin/influxdb -config=/opt/influxdb/versions/0.8.8/config.toml"]
 正しくは下記のように書く
ENTRYPOINT ["/usr/bin/influxdb", "-config=/opt/influxdb/versions/0.8.8/config


