##### with-logchar
- `utf-8(default)`
- `wchar_t`
- `unichar`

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



