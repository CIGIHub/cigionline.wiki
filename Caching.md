CIGIOnline uses redis as its caching backend. To connect to redis, log into heroku cli, and run:
```shell
> heroku redis:cli -a cigionline-staging --confirm cigionline-staging
```

To clear all cache, run:
```shell
> FLUSHALL
```

To find a specific cache key, use the `keys` command followed by a keyword pattern. For example, finding the key associated with the top bar cache:
```shell
> keys *top_bar*
1) :1:template.cache.top_bar.d41d8cd98f00b204e9800998ecf8427e
```

Clearing specific keys using the `del` command:
```shell
> del :1:template.cache.top_bar.d41d8cd98f00b204e9800998ecf8427e
1

```