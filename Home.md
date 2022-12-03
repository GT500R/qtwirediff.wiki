# Build environment
Follow the [Wireshark Developer’s Guide](https://www.wireshark.org/docs/wsdg_html/) to set up the build environment. (Because qtwirediff will be copied to the Wireshark directory to use tshark, its libraries and general Qt libraries, it shall be built with the same build tools and versions as Wireshark.)
1. [Install Microsoft Visual Studio](https://www.wireshark.org/docs/wsdg_html_chunked/ChSetupWindows.html#ChSetupMSVC)
2. [Install Qt](https://www.wireshark.org/docs/wsdg_html_chunked/ChSetupWindows.html#ChSetupQt)

# AppData
qtwirediff stores sessions of diffs in a file under `%LocalAppData%\qtwirediff\cache\sessions`

# tshark dependencies
qtwirediff requires tshark, its libraries and general Qt libraries in the Wireshark directory to run. These dependencies are listed here. (This might be helpful for users who want to have a minimal standalone/portable qtwirediff "installation" independent of their Wireshark installation.)

This list is based on **Wireshark v4.0.1**
* /platforms
  * qwindows.dll
* /styles
  * qwindowsvistastyle.dll
* brotlicommon.dll
* brotlidec.dll
* cares.dll
* comerr64.dll
* glib-2.0-0.dll
* gmodule-2.0-0.dll
* iconv-2.dll
* intl-8.dll
* k5sprt64.dll
* krb5_64.dll
* libffi-6.dll
* libgcc_s_seh-1.dll
* libgcrypt-20.dll
* libgmp-10.dll
* libgnutls-30.dll
* libgpg-error-0.dll
* libhogweed-4.dll
* liblzma.dll
* libnettle-6.dll
* libp11-kit-0.dll
* libsmi-2.dll
* libtasn1-6.dll
* libwinpthread-1.dll
* libwireshark.dll
* libwiretap.dll
* libwsutil.dll
* libxml2.dll
* lua52.dll
* lz4.dll
* nghttp2.dll
* pcre.dll
* Qt5Core.dll
* Qt5Gui.dll
* Qt5Widgets.dll
* _**qtwirediff.exe**_
* pcre2-8.dll
* snappy.dll
* tshark.exe
* zlib1.dll
* zstd.dll