### LOG4CXX_L7DLOG

下記のマクロが、logger.h で定義されている。
```cpp
LOG4CXX_L7DLOG<n>(logger, level, key, p1, ... , p<n>);
// なぜか、LOG4CXX_L7DLOGには level のバリアントが存在しない。
```

このマクロは、Loggerに設定された、ResouceBundle からキーに対応する文字列を取得して、
フォーマット後に出力する。

ResouceBundle は、 ResourceBundle::getBundle(basename, locale) を使用するか、
PropertyResourceBundleを使ってプロパティファイルから読みだすことができる。

```L7D_en_US.properties
msg1=This is test number {0} with string argument {1}.
```

```
// load bundle from L7D_
ResouceBundlePtr bundle = ResourceBundle::getBundle("L7D", locale);

// set bundle to logger
logger->setResourceBundle(bundle);
LOG4CXX_L7DLOG2(root, Level::getDebug(), LOG4CXX_STR("key"), arg1);
```
