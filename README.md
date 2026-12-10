# Audivert：動画から音声を抽出・MP3／FLAC／WAV に一括変換できる Windows 用 無料音声変換ソフト（BPM 計測つき）

Audivert（オーディバート）は、動画や音声ファイルを MP3・FLAC・WAV・AAC などの各種オーディオ形式にまとめて変換できる、無料の音声変換ソフト（オーディオコンバーター）です。
MP4・MKV などの動画から音声だけを抽出したり（MP4 → MP3 など）、曲の BPM（テンポ）を計測してタグに書き込んだりもできます。
変換する前に、音質が落ちるかどうかを ✅ / ℹ️ / ⚠️ でひと目で確認できます。広告なし・オフラインで動作します。

開発: Keyaki Software　／　バージョン: 1.1.0

[English](#english)

![Audivert：動画・音声ファイルを MP3・FLAC・WAV などにまとめて変換。MP4 などの動画から音声だけを抽出できます](docs/images/ja-convert.png)

## 入手方法

### Microsoft Store 版（おすすめ）

<a href="https://apps.microsoft.com/detail/9PJWF8QM8C6Q?hl=ja-jp&gl=JP&ocid=pdpshare"><img src="https://get.microsoft.com/images/ja%20dark.svg" alt="Microsoft Store から入手" width="200"></a>

インストールや更新はストアが行います。新しいバージョンも自動で届きます。x64 と ARM64 の両方に対応しています。

### このリポジトリの版（インストール不要）

ストアを使えない環境向けの版です。変換や BPM 検出の機能はストア版と同じで、インストールせずに使えます。

1. [ここから ZIP をダウンロード](https://github.com/KeyakiSoftware/Audivert-Win32/archive/refs/heads/main.zip)します（このページ右上の「Code」→「Download ZIP」と同じものです）。
2. ZIP を右クリック →「プロパティ」→ 下の「許可する」にチェックを入れて「OK」を押します（起動時の警告を減らせます）。
3. ZIP を好きな場所に展開します。
4. 展開した中の **`Audivert` フォルダーにある `Audivert.exe`** を起動します。

- `Audivert.exe` は同じフォルダーのファイル（変換に使う FFmpeg を含みます）を使って動きます。**exe だけを取り出さず、`Audivert` フォルダーごと**置いてください。デスクトップから起動したい場合は、`Audivert.exe` のショートカットを作ってください。
- 初めて起動したときに「Windows によって PC が保護されました」と表示された場合は、「詳細情報」→「実行」を押してください。
- アプリ内の「更新の確認」は、ストア版でのみ使えます。

#### 更新

自動では更新されません。新しいバージョンを同じ手順でダウンロードし、`Audivert` フォルダーを入れ替えてください。設定やプリセットは別の場所に保存されているので、そのまま引き継がれます。

#### アンインストール

`Audivert` フォルダーを削除します。設定・プリセット・ログも消す場合は、`%LOCALAPPDATA%\Audivert` フォルダーも削除してください。

| 曲の BPM（テンポ）を自動で計測 | 音質の劣化が変換前にわかる |
|---|---|
| ![BPM の計測：テンポを信頼度とともに表示し、タグに書き込める](docs/images/ja-bpm.png) | ![音質の判定：非可逆→非可逆の再圧縮などで劣化する場合は変換前に警告](docs/images/ja-quality.png) |

## 動作環境

- Windows 10（バージョン 1809 以降）／ Windows 11
- このリポジトリの版は x64（64 ビット）版のみです。ARM64 の PC では Microsoft Store 版をお使いください。

## 主な機能

### 動画・音声ファイルを、各種オーディオ形式に変換

- MP4・MKV・WebM などの動画から、音声だけを取り出して保存できます。音声トラックが複数ある場合は、トラックごとに書き出します
- ファイルやフォルダーをドラッグ＆ドロップして一括変換（サブフォルダー、iTunes からのドロップにも対応）
- タグとカバー画像を引き継ぎます
- よく使う設定はプリセットとして保存できます

### BPM 検出

- 曲のテンポ（BPM）を自動で計測し、一覧に信頼度とともに表示します
- 倍・半分の取り違えは、右クリックメニューの ×2 / ÷2 でワンクリックで直せます
- 計測した BPM は、確認のうえ元のファイルのタグに書き込めます（MP3・FLAC・M4A・WAV・AIFF ほか）。DJ や選曲、プレイリスト作りに便利です

### 音質を守る変換

- 再エンコードが不要なときは、音声をそのままコピーします（例：動画の AAC → .m4a）
- 可逆形式では、元のサンプルレート・ビット深度・チャンネル数をそのまま保ちます
- サンプルレートの変換には高品質なリサンプラー（SoX）を使い、ビット深度を下げるときはディザをかけます
- 劣化の有無を、変換前に表示します

| 表示 | 意味 |
|---|---|
| ✅ 非劣化 | 音質はまったく変わりません |
| ℹ️ 元のまま | 元が非可逆形式のため、元以上の劣化はありません |
| ⚠️ 劣化 | 非可逆形式への変換などで、音質が落ちます |

### そのほか

- 上級者向けに、実行される ffmpeg コマンドの確認と、追加の引数の入力ができます
- 日本語と英語に対応、ライト／ダークテーマ

## 対応する形式

| | 形式 |
|---|---|
| 出力 | FLAC、ALAC、WAV（16 / 24 / 32bit・32bit float）、AIFF、WavPack、TTA、MP3、AAC、Ogg Vorbis、Opus、WMA、AC3 |
| 入力 | WAV、MP3、FLAC、M4A（AAC / ALAC）、Ogg Vorbis、Opus、WMA、AIFF、APE、WavPack、TTA、AC3、DTS、MKA、CAF、AMR、MP4 / MKV / WebM などの動画 ほか |

## プライバシー

- インターネットには接続しません。変換はすべてお使いの PC の中で行い、ファイルの内容が外部に送られることはありません。
- 設定・プリセットは、パソコン内の `%LOCALAPPDATA%\Audivert` にだけ保存します。ログは既定ではファイルに書きません。
- 広告はありません。

## ご注意

- 変換で元のファイルを上書きすることはありません。BPM のタグは、確認のダイアログで「はい」を選んだときだけ元のファイルに書き込みます。
- Ogg・Opus・WAV に変換するときは、カバー画像は引き継がれません（FFmpeg の制約です）。
- アプリを管理者として実行すると、エクスプローラーからのドラッグ＆ドロップが効きません（Windows の仕様です）。

## 不具合のご報告・ご要望

[Issues](https://github.com/KeyakiSoftware/Audivert-Win32/issues) からお寄せください。

開発を応援していただける場合は、[Ko-fi](https://ko-fi.com/keyaki_software) からご支援いただけます（アプリの「☕ Ko-fiで支援」からも開けます）。

## 利用条件

- Audivert は無料で利用できます。機能制限はありません。
- 本ソフトウェアの逆コンパイル、逆アセンブル、その他のリバースエンジニアリングを禁止します（適用される法律で明示的に認められる範囲、および下記の LGPL が認める範囲を除きます）。
- 本ソフトウェアは現状有姿で提供され、Keyaki Software は本ソフトウェアの使用によって生じたいかなる損害についても責任を負いません。
- 本ソフトウェアは FFmpeg（LGPL v3 以降）と TagLib#（LGPL v2.1）を利用しています。本ソフトウェアの利用条件は、これらについて LGPL が利用者に与える権利を制限しません。特に、これらのコンポーネントを改変すること、およびその改変のデバッグに必要な範囲で Audivert をリバースエンジニアリングすることを妨げません。
- 利用しているオープンソースソフトウェアのライセンスは、アプリの「情報・ライセンス」画面、または `Audivert\THIRD_PARTY_NOTICES.md` で確認できます。同梱している FFmpeg のバージョンとソースコードの入手先は `Audivert\ffmpeg\BUILDINFO.txt` に記載しています。

© Keyaki Software. FFmpeg は Fabrice Bellard の商標です。iTunes は Apple Inc. の商標です。

---

## English: free audio converter for Windows (MP4 to MP3, FLAC, WAV, BPM detection)

Audivert is a free audio converter for Windows. It batch converts video and audio files to MP3, FLAC, WAV, AAC and other audio formats, extracts the audio from MP4, MKV and other videos, and detects the BPM (tempo) of your tracks. Before converting, it shows at a glance whether quality will be lost. No ads; everything runs offline on your PC.

![Audivert: batch convert video and audio files to MP3, FLAC, WAV and more, and extract audio from MP4 videos](docs/images/en-convert.png)

![Audivert: detect the BPM of every track and write it to the tags](docs/images/en-bpm.png)

### Get Audivert

**Microsoft Store (recommended)** — installs and updates automatically (x64 and ARM64):

<a href="https://apps.microsoft.com/detail/9PJWF8QM8C6Q"><img src="https://get.microsoft.com/images/en-us%20dark.svg" alt="Get it from Microsoft" width="200"></a>

**Portable version (this repository)** — no installation required, x64 only:

1. [Download the ZIP](https://github.com/KeyakiSoftware/Audivert-Win32/archive/refs/heads/main.zip).
2. Right-click the ZIP, choose Properties, check "Unblock" and click OK.
3. Extract it and run `Audivert.exe` in the `Audivert` folder. Keep the whole `Audivert` folder together; the exe does not run on its own.
4. If Windows shows "Windows protected your PC", click "More info" and then "Run anyway".

To update, download the new version and replace the `Audivert` folder. To uninstall, delete the `Audivert` folder and, if you also want to remove settings, presets and logs, `%LOCALAPPDATA%\Audivert`. The in-app update check is available in the Microsoft Store version only.

### Requirements

Windows 10 (version 1809 or later) or Windows 11. The portable version is x64 only; on ARM64 PCs, use the Microsoft Store version.

### Features

- Convert video and audio files to FLAC, ALAC, WAV (16/24/32-bit, 32-bit float), AIFF, WavPack, TTA, MP3, AAC, Ogg Vorbis, Opus, WMA and AC3
- Extract the audio from MP4, MKV, WebM and other videos, one file per audio track
- BPM detection with one-click ×2 / ÷2 correction; write the measured BPM to the original files' tags after confirmation
- Stream copy when re-encoding is unnecessary; lossless outputs keep the original sample rate, bit depth and channels
- Clear ✅ No quality loss / ℹ️ No further loss (source is lossy) / ⚠️ Lossy indicators
- Drag & drop batch conversion, tags and cover art preserved, presets
- Japanese and English UI, light and dark themes

### Notes

- Audivert does not connect to the internet. Your files never leave your PC.
- Conversion never overwrites your source files. BPM tags are written only when you confirm.
- Cover art is not carried over to Ogg, Opus or WAV output (an FFmpeg limitation).
- Drag & drop from File Explorer does not work when the app runs as administrator (a Windows limitation).

### License

Audivert is free to use. You may not decompile, disassemble or otherwise reverse engineer this software, except to the extent expressly permitted by applicable law or by the LGPL as described below. This software is provided "as is", and Keyaki Software is not liable for any damages arising from its use.

Audivert uses FFmpeg (LGPL v3 or later) and TagLib# (LGPL v2.1). Nothing in these terms restricts the rights granted to you by the LGPL for those components. In particular, you may modify them and reverse-engineer Audivert to the extent necessary to debug such modifications. Licenses for the open source software used in Audivert can be found in the app under "About & licenses", or in `Audivert\THIRD_PARTY_NOTICES.md`. The bundled FFmpeg version and where to get its source code are listed in `Audivert\ffmpeg\BUILDINFO.txt`.

Bug reports and feature requests: [Issues](https://github.com/KeyakiSoftware/Audivert-Win32/issues)
