破滅派で必要なバッチ処理の設定。

WP_Cronの代替処理。

```
* * * * * cd /var/www/vhosts/hametuha.com; php /var/www/vhosts/hametuha.com/wp-cron.php > /dev/null 2>&1
```

ニュース記事のPVを更新する（廃止予定）

```
5 3 * * * cd /var/www/vhosts/hametuha.com; /usr/local/bin/wp hamenew update_pv --from='2016-06-01' > /dev/null 2>&1
```

KDPの売上を報酬として形上する。

```
5 4 25 * * cd /var/www/vhosts/hametuha.com; /usr/local/bin/wp sales kdp > /dev/null 2>&1
```

ニュースの寄稿報酬を計上する。

```
25 4 25 * * cd /var/www/vhosts/hametuha.com; /usr/local/bin/wp sales news > /dev/null 2>&1
```