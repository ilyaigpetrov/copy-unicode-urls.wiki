#### Chromium's devtools

https://chromium.googlesource.com/chromium/src.git/+/38391374b79c006e85e3b9c912267a8d4daaa7cc/third_party/WebKit/Source/devtools/front_end/console/ConsoleViewMessage.js#1674 (`_tokenizeMessageText`).

```
var controlCodes = '\\u0000-\\u0020\\u007f-\\u009f';
var linkStringRegex = new RegExp(
  '(?:[a-zA-Z][a-zA-Z0-9+.-]{2,}:\\/\\/|data:|www\\.)[^\\s' + controlCodes + '"]{2,}[^\\s' + controlCodes +
    '"\')}\\],:;.!?]',
  'u');
```

#### Thunderbird

https://searchfox.org/comm-central/source/mozilla/netwerk/streamconv/converters/mozTXTToHTMLConv.cpp#237 (`bool mozTXTToHTMLConv::FindURLEnd(`)

```
```