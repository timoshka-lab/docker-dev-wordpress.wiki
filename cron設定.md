# cronの利用方法
- 定期実行の対象ファイルを用意し、該当するコンテナにマウントします。<br />（appコンテナ用には、マウント済みのディレクトリーとして `wordpress/cron` を用意しています）
- `docker/storage/cron/crontabs/root` ファイルに定期実行の設定を追加します。

## `crontabs/root` ファイルの仕様

### 書式
```
<分> <時> <日> <月> <曜日> /cronjob <サービス名> <コンテナ内の実行ユーザー> <コマンド>
```

* 日時の部分は通常のCRONと同じ仕様です。
* サービス名は、`docker-compose.yml` ファイル内のサービス名となります。
* コマンド内に含まれるファイルパスには、コンテナ内の絶対パスをご利用下さい。
* `wordpress/cron` ディレクトリーまでの絶対パスは `/var/www/html/wordpress/cron` となります。

### サンプル
#### Appコンテナ内でPHPファイルの実行
```
* * * * * /cronjob app www-data php /var/www/html/wordpress/cron/my-script.php
```

#### shebangを含むPHPファイルの実行
```
* * * * * /cronjob app www-data /var/www/html/wordpress/cron/my-script.php
```

#### WP-CLIコマンドの実行
```
* * * * * /cronjob app www-data /usr/local/bin/wp core update --minor --path=/var/www/html/wordpress/public
```

#### WEBサーバーコンテナ内でbashスクリプトを実行
```
* * * * * /cronjob web nginx /cron/clear_proxy_cache.sh
```

`docker-compose.yml` にマウントするボリュームを追加します。

```diff
  web:
    ...
    volumes:
+     - ./docker/storage/nginx/cron:/cron
      - ./docker/storage/nginx/certs:/etc/nginx/certs
```

## デバッグ方法

下記コマンドでcronコンテナのログをリアルタイムで確認できます。（出力を停止するには、Ctrl+C をご利用下さい）

```bash
docker compose logs cron -f
```

