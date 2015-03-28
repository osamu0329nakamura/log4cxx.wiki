PropertyResourceBundleを使ってプロパティファイルから読みだすことができる。

getBundle(basename, locale);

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
