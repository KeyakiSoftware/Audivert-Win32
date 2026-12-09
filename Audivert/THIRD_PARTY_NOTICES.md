# THIRD PARTY NOTICES / サードパーティ ライセンス表記

Audivert（© Keyaki Software）は、以下のサードパーティ製ソフトウェアを利用・同梱しています。
Audivert uses and/or redistributes the following third-party software.

---

## 1. FFmpeg（ffmpeg.exe / ffprobe.exe / av*.dll / sw*.dll）

- Project: https://ffmpeg.org/
- License: **GNU Lesser General Public License (LGPL) version 3 or later**
  - The bundled build is configured with `--enable-version3` and **without** `--enable-gpl` and `--enable-nonfree`.
  - 同梱ビルドは `--enable-version3` を含み、`--enable-gpl` と `--enable-nonfree` は含みません。
- Copyright (c) 2000-2026 the FFmpeg developers. FFmpeg is a trademark of Fabrice Bellard, originator of the FFmpeg project.
- Binary build: BtbN/FFmpeg-Builds, "lgpl-shared" variant — https://github.com/BtbN/FFmpeg-Builds
  - The exact asset name, release date, version line and FFmpeg commit are recorded in `ffmpeg/BUILDINFO.txt`, which is shipped next to the binaries and shown in the app (About & licenses).
  - 使用したビルドのアセット名・日付・バージョン・コミットは、同梱の `ffmpeg/BUILDINFO.txt` に記録し、アプリの「情報・ライセンス」画面にも表示しています。
- Source code / ソースコードの入手先:
  - FFmpeg: https://ffmpeg.org/download.html#get-sources (the commit is linked in `BUILDINFO.txt`)
  - Build scripts and the source of every bundled library: https://github.com/BtbN/FFmpeg-Builds
  - On request, Keyaki Software will provide the corresponding source code for the bundled FFmpeg build for at least three years from distribution.
    同梱した FFmpeg ビルドに対応するソースコードは、配布から少なくとも 3 年間、ご要望に応じて提供します。
- FFmpeg is shipped as separate executables and shared libraries (DLLs). Audivert calls it as an external process and does not link to it. You may replace it with a build of your own: Settings → ffmpeg → folder.
  FFmpeg は独立した実行ファイルと DLL として同梱し、外部プロセスとして呼び出しています（リンクはしていません）。設定画面から、ご自身のビルドに差し替えられます。
- The full LGPL text is shipped as `ffmpeg/LICENSE.txt` and shown in the app.

### Libraries included in the FFmpeg build / FFmpeg ビルドに含まれる主なライブラリ

The BtbN LGPL build statically includes, among others, the following libraries (each under its own license, all compatible with LGPLv3 redistribution):

| Library | License |
|---|---|
| LAME (libmp3lame) | LGPL-2.0-or-later |
| libopus | BSD-3-Clause |
| libvorbis / libogg | BSD-3-Clause |
| libsoxr | LGPL-2.1-or-later |
| twolame | LGPL-2.1-or-later |
| opencore-amr | Apache-2.0 |
| libopenmpt | BSD-3-Clause |
| libgme | LGPL-2.1-or-later |
| chromaprint | LGPL-2.1-or-later |
| zlib | Zlib |
| liblzma (xz) | 0BSD / Public domain |
| libxml2 | MIT |
| Video / image / network libraries (dav1d, aom, vpx, svt-av1, rav1e, openh264, kvazaar, vvenc, theora, openjpeg, webp, jxl, zimg, libass, freetype, harfbuzz, fribidi, fontconfig, libbluray, curl, libssh, srt, rist, zmq, etc.) | BSD / MIT / ISC / LGPL / Apache-2.0 (see the BtbN build scripts) |

The complete list for each build is shown by `ffmpeg -buildconf` (also visible in the app).

---

## 2. TagLib# (TagLibSharp)

- Project: https://github.com/mono/taglib-sharp
- License: **GNU Lesser General Public License v2.1**
- Used as a separate assembly (`TagLibSharp.dll`) to write BPM tags. It may be replaced by a compatible build.
- Source: https://github.com/mono/taglib-sharp

---

## 3. CommunityToolkit.Mvvm

- Project: https://github.com/CommunityToolkit/dotnet
- License: MIT
- Copyright (c) .NET Foundation and Contributors

---

## 4. Windows App SDK / WinUI 3

- Project: https://github.com/microsoft/WindowsAppSDK
- License: Microsoft Software License Terms for the Windows App SDK (redistributable runtime), MIT for the open-source parts
- Copyright (c) Microsoft Corporation

## 5. .NET

- Project: https://github.com/dotnet/runtime
- License: MIT
- Copyright (c) .NET Foundation and Contributors

---

## About the app's own license terms / 本アプリのライセンス条項について

Nothing in the license terms of Audivert (including the Microsoft Store Standard Application License Terms) restricts the rights granted to you by the LGPL for FFmpeg and TagLib#. In particular, you may modify those components and reverse-engineer Audivert to the extent necessary to debug such modifications.

Audivert のライセンス条項（Microsoft Store 標準アプリケーション ライセンス条項を含む）は、FFmpeg と TagLib# について LGPL が利用者に与える権利を制限しません。特に、これらのコンポーネントを改変すること、およびその改変のデバッグに必要な範囲で Audivert をリバースエンジニアリングすることを妨げません。

---

## MIT License (for components listed as MIT)

```
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

The full texts of the LGPL v2.1 and v3 are available at https://www.gnu.org/licenses/lgpl-2.1.html and https://www.gnu.org/licenses/lgpl-3.0.html.
