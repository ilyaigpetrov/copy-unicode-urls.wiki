This page is for testing of copy-unicode-url extension which I develop.

https://github.com/ilyaigpetrov/ilyaigpetrov.github.io/wiki/Test-%25-and-%3F
-> `decodeURL` ->
https://github.com/ilyaigpetrov/ilyaigpetrov.github.io/wiki/Test-%-and-%3F <- when opened this GitHub url returns 500 in FireFox or 400 in Chrome.

![gh-percent-foo-chrome-400](https://github.com/ilyaigpetrov/copy-unicode-urls/assets/1090811/57fd114a-b7ab-4d76-9a16-c4cab3f0fcb7)

![gh-percent-foo-ffx-500](https://github.com/ilyaigpetrov/copy-unicode-urls/assets/1090811/97813689-ddcc-49c6-9e20-b315e3ca567e)

[RFC 3986](https://datatracker.ietf.org/doc/html/rfc3986) says:

```
   Because the percent ("%") character serves as the indicator for
   percent-encoded octets, it must be percent-encoded as "%25" for that
   octet to be used as data within a URI.  Implementations must not
   percent-encode or decode the same string more than once, as decoding
   an already decoded string might lead to misinterpreting a percent
   data octet as the beginning of a percent-encoding, or vice versa in
   the case of percent-encoding an already percent-encoded string.
```