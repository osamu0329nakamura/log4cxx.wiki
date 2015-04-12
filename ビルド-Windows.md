1. apr-util-1.5.4 をダウンロードして、展開
2. apr-utilにディレクトリ名を変更

apr-util/include/apr_ldap.hw の下記の行を変更

```c
#define APR_HAS_LDAP		    1
```

```c
#define APR_HAS_LDAP		    0
```

1. apr-1.5.1 をダウンロードして、展開
2. aprにディレクトリ名を変更


