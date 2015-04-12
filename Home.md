[[object]]

[[ビルド]]

##### with-logchar
``log4cxx:logchar`` の typedef を切り返る。

- `utf-8(default)` `std::string`
- `wchar_t`        `std::wstring`
- `unichar`        `std::basic_string<unsigned short>`

LOG4CXX_STR(x) は wchar_t なら、 L##x になる。
つまり、LOG4CXX_STR("hoge") は L"hoge" に変換される。

### character API

- `enable-char`
- `enable-wchar_t`
- `enable-unichar`
- `enable-cfstring`



##### with-charset
see [CharsetDecoder::createDefaultDecoder()](https://github.com/osamu0329nakamura/log4cxx/blob/master/src/main/cpp/charsetdecoder.cpp#L420)
- ``auto(default)`` use `class LocaleCharSetDecoder/Encoder`
- ``utf-8``         use `class UTF8CharsetDecoder/Encoder`
- ``iso-8859-1``    use `class ISOLatinCharsetDecoder/Encoder`
- ``usascii`        use `class USASCIICharsetDecoder/Encoder`



