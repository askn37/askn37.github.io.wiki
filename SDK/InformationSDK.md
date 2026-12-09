# MultiX Zinnia Product SDK [*AVR] for Arduino IDE

このソフトウェア開発キットは、主に新世代のAVRファミリ（Microchipブランド統合以降で発表されたもの）について、Arduino IDEでの開発を支援するために構成されている。
AVR-GCC/AVR-LIBC を用いて書かれた C/C++/アセンブラ プログラムを avrdude を用いて対象MCUにアップロードするまでの作業フローを提供する。

__警告: Arduino互換APIは提供されない。__

[[MultiX Zinnia Product : WiKi]へ移動](https://github.com/askn37/askn37.github.io/wiki)

## 導入方法

- Arduino IDE の「環境設定」「追加のボードマネージャーのURL」に以下のリンクを追加
  - [`https://askn37.github.io/package_multix_zinnia_index.json`](https://askn37.github.io/package_multix_zinnia_index.json)
- 「ボードマネージャー」ダイアログパネルを開き、検索欄に "multix" と入力
- 目的のアーキテクチャを選択して「インストール」\
  `megaAVR` / `modernAVR` / `reduceAVR`

### Developer Preview

- 上記リンクは更新がある程度まとまってから差し替えられるため、公開リポジトリより古い場合がある。
なる早で Arduino IDE に更新を取り込みたい場合は、下記リンクを使用されたい。
  - [`https://askn37.github.io/package_multix_zinnia_index_preview.json`](https://askn37.github.io/package_multix_zinnia_index_preview.json)

> `main`リポジトリがそのまま主開発ブランチで、ある程度の区切り毎に`X.Y.Z`ブランチが記録されるスタイル。\
> 現在活性化中なのは `0.4.n`（AVR DU系統対応）

- `avrdude`と`AVR-GCC/LIBC`は複数のSDK（アーキテクチャ別）
で共有するため更新競合状態になることがある。
競合中のSDKは更新ボタンを押すとそれが残りただ1つになるまで無効化（自動削除）されるので、
その後で改めて無効になったSDKを選んで再インストールする必要がある。

## 対応するホストOS

- Windows (32bit/64bit)
- macOS (64bit)
- Linux (主にintel系64bit)

## 対応AVRアーキテクチャ

現在この SDK は複数の異なる対象アーキテクチャ向けにリポジトリを分けて提供される。\
ボードメニュー/サブメニュー以下の選択はそれぞれを参照のこと。

- __MultiX Zinnia Product SDK [megaAVR]__ [->HERE](https://github.com/askn37/multix-zinnia-sdk-megaAVR)
  - megaAVR-0 と tinyAVR-0/1/2 系統。（Atmelブランド世代）
- __MultiX Zinnia Product SDK [modernAVR]__ [->HERE](https://github.com/askn37/multix-zinnia-sdk-modernAVR)
  - AVR DA/DB/DD/EA 系統。（Microchipブランド世代）
- __MultiX Zinnia Product SDK [reduceAVR]__ [->HERE](https://github.com/askn37/multix-zinnia-sdk-reduceAVR)
  - 旧世代AVRのうち TPI方式に対応した系統。（Atmelブランド世代）

> 共通基盤の AVR-GCC/AVR-LIBC toolchain は既知の AVR 8bit 系全種に対応している。\
> makeコマンドを別途用意すれば大抵の事はできるはず。（Windowsでも）

## 対象AVR

### [megaAVR] tinyAVR-0/1/2

| 系統      | pin | 2KiB          | 4KiB          | 8KiB          | 16KiB          | 32KiB          |
| --------- | --- | ------------- | ------------- | ------------- | -------------- | -------------- |
| tinyAVR-0 |     |               |               |               |                |                |
|           | 8   | __ATtiny202__ | ATtiny402     |               |                |                |
|           | 14  | ATtiny204     | ATtiny404     | ATtiny804     | ATtiny1604     |                |
|           | 20  |               | ATtiny406     | ATtiny806     | ATtiny1606     |                |
|           | 24  |               |               | ATtiny807     | ATtiny1607     |                |
| tinyAVR-1 |     |               |               |               |                |                |
|           | 8   | ATtiny212     | __ATtiny412__ |               |                |                |
|           | 14  | ATtiny214     | ATtiny414     | __ATtiny814__ | __ATtiny1614__ |                |
|           | 20  |               | __ATtiny416__ | ATtiny816     | __ATtiny1616__ | __ATtiny3216__ |
|           | 24  |               | ATtiny417     | ATtiny817     | ATtiny1617     | ATtiny3217     |
| tinyAVR-2 |     |               |               |               |                |                |
|           | 14  |               | ATtiny424     | __ATtiny824__ | ATtiny1624     | ATtiny3224     |
|           | 20  |               | ATtiny426     | ATtiny826     | __ATtiny1626__ | ATtiny3226     |
|           | 24  |               | ATtiny427     | ATtiny827     | __ATtiny1627__ | ATtiny3227     |

- __Xplained mini ATtiny416__ : w/o bootloader
- __Curiosity Nano ATtiny1627__ : w/o bootloader

> __太字__ は実物確認済

### [megaAVR] megaAVR-0

| 系統      | pin | 8KiB      | 16KiB      | 32KiB      | 48KiB          |
| --------- | --- | --------- | ---------- | ---------- | -------------- |
| megaAVR-0 |     |           |            |            |                |
|           | 28  | ATmega808 | ATmega1608 | ATmega3208 | __ATmega4808__ |
|           | 32  | ATmega808 | ATmega1608 | ATmega3208 | __ATmega4808__ |
|           | 40  |           |            |            | __ATmega4809__ |
|           | 48  | ATmega809 | ATmega1609 | ATmega3209 | __ATmega4809__ |

- __Arduino UNO WiFi Rev.2__ : w/o bootloader
- __Arduino Nano Every__ : w/o bootloader

> __太字__ は実物確認済

### [modernAVR] AVR DA/DB/DD/DU/EA/EB/LA/SD

| 系統     | pin | 8KiB | 16KiB         | 32KiB         | 64KiB         | 128KiB         |
| -------- | --- | ---- | ------------- | ------------- | ------------- | -------------- |
| AVR_DA   |     |      |               |               |               |                |
|          | 28  |      |               | AVR32DA28     | AVR64DA28     | __AVR128DA28__ |
|          | 32  |      |               | __AVR32DA32__ | AVR64DA32     | AVR128DA32     |
|          | 48  |      |               | AVR32DA48     | AVR64DA48     | AVR128DA48     |
|          | 64  |      |               |               | AVR64DA64     | AVR128DA64     |
| AVR_DA-S |     |      |               |               |               |                |
|          | 28  |      |               | AVR32DA28S    | AVR64DA28S    | AVR128DA28S    |
|          | 32  |      |               | AVR32DA32S    | AVR64DA32S    | AVR128DA32S    |
|          | 48  |      |               | AVR32DA48S    | AVR64DA48S    | AVR128DA48S    |
|          | 64  |      |               |               | AVR64DA64S    | AVR128DA64S    |
| AVR_DB   |     |      |               |               |               |                |
|          | 28  |      |               | AVR32DB28     | AVR64DB28     | __AVR128DB28__ |
|          | 32  |      |               | AVR32DB32     | AVR64DB32     | __AVR128DB32__ |
|          | 48  |      |               | AVR32DB48     | AVR64DB48     | __AVR128DB48__ |
|          | 64  |      |               |               | AVR64DB64     | AVR128DB64     |
| AVR_DD   |     |      |               |               |               |                |
|          | 14  |      | AVR16DD14     | __AVR32DD14__ | AVR64DD14     |                |
|          | 20  |      | AVR16DD20     | AVR32DD20     | AVR64DD20     |                |
|          | 28  |      | AVR16DD28     | AVR32DD28     | __AVR64DD28__ |                |
|          | 32  |      | AVR16DD32     | AVR32DD32     | __AVR64DD32__ |                |
| AVR_DU   |     |      |               |               |               |                |
|          | 14  |      | AVR16DU14     | AVR32DU14     |               |                |
|          | 20  |      | AVR16DU20     | AVR32DU20     |               |                |
|          | 28  |      | AVR16DU28     | __AVR32DU28__ | __AVR64DU28__ |                |
|          | 32  |      | AVR16DU32     | AVR32DU32     | __AVR64DU32__ |                |
| AVR_EA   |     |      |               |               |               |                |
|          | 28  |      | AVR16EA28     | AVR32EA28     | AVR64EA28     |                |
|          | 32  |      | AVR16EA32     | AVR32EA32     | __AVR64EA32__ |                |
|          | 48  |      | AVR16EA48     | AVR32EA48     | __AVR64EA48__ |                |
| AVR_EB   |     |      |               |               |               |                |
|          | 14  |      | AVR16EB14     | AVR32EB14     |               |                |
|          | 20  |      | AVR16EB20     | AVR32EB20     |               |                |
|          | 28  |      | AVR16EB28     | AVR32EB28     |               |                |
|          | 32  |      | __AVR16EB32__ | AVR32EB32     |               |                |
| AVR_LA   |     |      |               |               |               |                |
|          | 14  |      | *AVR16LA14*   | AVR32LA14     |               |                |
|          | 20  |      | *AVR16LA20*   | AVR32LA20     |               |                |
|          | 28  |      | *AVR16LA28*   | AVR32LA28     |               |                |
|          | 32  |      | *AVR16LA32*   | __AVR32LA32__ |               |                |
| AVR_SD   |     |      |               |               |               |                |
|          | 14  |      |               | AVR32SD14     |               |                |
|          | 20  |      |               | AVR32SD20     |               |                |
|          | 28  |      |               | AVR32SD28     |               |                |
|          | 32  |      |               | __AVR32SD32__ |               |                |

- __Curiosity Nano ATtiny1617__ : w/o bootloader
- __Curiosity Nano ATtiny1627__ : w/o bootloader
- __Curiosity Nano AVR128DB48__ : w/o bootloader
- __Curiosity Nano AVR64DD32__ : w/o bootloader
- __Curiosity Nano AVR64DU32__ : w/o bootloader
- __Curiosity Nano AVR64EA48__ : w/o bootloader
- __Curiosity Nano AVR64EB32__ : w/o bootloader
- __Curiosity Nano AVR32LA32__ : w/o bootloader
- __Curiosity Nano AVR32SD32__ : w/o bootloader

> __太字__ は実物確認済\
> *斜体* は今後対応予定\
> *AVR_Sxファミリへの対応は（gcc用ATpackが提供されていないため）未定*

### [reduceAVR]

- ATtiny4 ATtiny5 ATtiny9 __ATtiny10__
- __ATtiny20__ __ATtiny40__
- ATtiny102 __ATtiny104__

- __Xplained Nano ATtiny104__

> __太字__ は実物確認済\
> 既発売の全種対応済

## toolchain の配布元について

`package_multix_zinnia_index.json`を使用して SDK をセットアップすると、以下のツールチェインも自動的に取得・インストールされる。

### AVR8-GCC + AVR8-LIBC

AVR8-GCC 本体と AVR8-LIBC ライブラリは、Microchip社の一次配布元から提供されたものを使用する。
これに Microchip社提供のデバイスサポートファイル（AT Pack）の一部を統合して、二次配布元から提供される。
配布ライセンスは GPL 2.0 である。

- 一次配布元 : https://www.microchip.com/en-us/tools-resources/develop/microchip-studio/gcc-compilers/
  - C/C++ cross compiler
  - Assembler and linker
  - C-libraries for developing C/C++ programs
- 追加パッケージ配布元 : https://packs.download.microchip.com/
  - Microchip ATautomotive Series Device Support
  - Microchip ATmega Series Device Support
  - Microchip ATtiny Series Device Support
  - Microchip AVR-Dx Series Device Support
  - Microchip AVR-Ex Series Device Support
  - *（xmegaサポート更新は統合されていない）*
- 二次配布元 : https://github.com/askn37/askn37.github.io/tree/main/archives

> 0.4以降の toolcahin は Microchip社提供元を直接利用する。ただしWindows用は配布ファイルが破損していてJava等で展開できないため修正版を[https://askn37.github.io/](https://askn37.github.io/)から取得する。またmacos版はIntel用しかないためRosetta 2が必要。<br/>
> ATpack は Microchip社提供元から得て(Arduino IDEが認識できるよう)Zip再変換したパッケージを[https://askn37.github.io/](https://askn37.github.io/)から再配布している。<br/>

0.4.0以降

- https://ww1.microchip.com/downloads/aemDocuments/documents/DEV/ProductDocuments/SoftwareTools/avr8-gnu-toolchain-osx-3.7.0.518-darwin.any.x86_64.tar.gz
- https://ww1.microchip.com/downloads/aemDocuments/documents/DEV/ProductDocuments/SoftwareTools/avr8-gnu-toolchain-3.7.0.1796-win32.any.x86_64.zip
  - https://askn37.github.io/archives/avr8-gnu-toolchain-3.7.0.1796-win32.any.x86_64.fix.zip
- https://ww1.microchip.com/downloads/aemDocuments/documents/DEV/ProductDocuments/SoftwareTools/avr8-gnu-toolchain-3.7.0.1796-linux.any.x86_64.tar.gz

- https://askn37.github.io/archives/Microchip.AVR8-atpack-20260817.zip
- https://askn37.github.io/archives/Microchip.AVR8-atpack-20260522.zip
- https://askn37.github.io/archives/Microchip.AVR8-atpack-20260521.zip

> *avr-gcc >= 7.8.0 C11/C++17*<br/>

0.3.0以降 (ATpack内蔵)

- https://askn37.github.io/archives/7.3.0-avr8-gnu-toolchain-241029-darwin_x86_64.tar.gz
- https://askn37.github.io/archives/7.3.0-avr8-gnu-toolchain-241029-windows_x86_64.tar.gz
- https://askn37.github.io/archives/7.3.0-avr8-gnu-toolchain-241029-linux_x86_64.tar.gz

0.2.13以降 (ATpack内蔵)

- https://askn37.github.io/archives/7.3.0-avr8-gnu-toolchain-240510-darwin_x86_64.tar.gz
- https://askn37.github.io/archives/7.3.0-avr8-gnu-toolchain-240510-windows_x86_64.tar.gz
- https://askn37.github.io/archives/7.3.0-avr8-gnu-toolchain-240510-linux_x86_64.tar.gz
 
- *これ以前は公開終了*

### AVRDUDE

0.4.x以後の AVRDUDE 実行バイナリは、avrdudes開発元のリソースから直接取得する。
配布ライセンスは GPL 2.0 である。

リリース元 https://github.com/avrdudes/avrdude/

> macos版はIntelバイナリのみであるため、Rosseta 2が必要になる。macos28以後の利用者は、MacPortsやHomebrewを用いて各自手元環境でソースからビルドおよび手動インストールが必要になる。

0.4.3以降 - *0.4.0~2 は 8.1*

- https://github.com/avrdudes/avrdude/releases/download/v8.2/avrdude_v8.2_macOS_64bit.tar.gz
- https://github.com/avrdudes/avrdude/releases/download/v8.2/avrdude_v8.2_Windows_32bit.tar.gz
- https://github.com/avrdudes/avrdude/releases/download/v8.2/avrdude_v8.2_Linux_ARMv6.tar.gz
- https://github.com/avrdudes/avrdude/releases/download/v8.2/avrdude_v8.2_Linux_ARM64.tar.gz
- https://github.com/avrdudes/avrdude/releases/download/v8.2/avrdude_v8.2_Linux_64bit.tar.gz
- https://github.com/avrdudes/avrdude/releases/download/v8.2/avrdude_v8.2_Linux_32bit.tar.gz


0.4.x未満の AVRDUDE 実行バイナリは、Arduino社を一次配布元として提供される。
静的リンク化等の Arduino IDE用修正がされており、オリジナルとは必ずしも一致しない。
配布ライセンスは GPL 2.0 である。

リリース元 https://github.com/arduino/avrdude-packing/releases

> macos版はIntelバイナリのみであるため、Rosseta 2が必要になる。macos28以後の利用者は、MacPortsやHomebrewを用いて各自手元環境でソースからビルドおよび手動インストールが必要になる。

0.3.0以降

- https://downloads.arduino.cc/tools/avrdude_8.0-arduino.1_Windows_32bit.tar.gz
- https://downloads.arduino.cc/tools/avrdude_8.0-arduino.1_macOS_64bit.tar.gz
- https://downloads.arduino.cc/tools/avrdude_8.0-arduino.1_Linux_ARM64.tar.gz
- https://downloads.arduino.cc/tools/avrdude_8.0-arduino.1_Linux_ARMv6.tar.gz
- https://downloads.arduino.cc/tools/avrdude_8.0-arduino.1_Linux_64bit.tar.gz
- https://downloads.arduino.cc/tools/avrdude_8.0-arduino.1_Linux_32bit.tar.gz

0.2.6以降

- https://downloads.arduino.cc/tools/avrdude_7.2-arduino.1_Windows_32bit.tar.gz
- https://downloads.arduino.cc/tools/avrdude_7.2-arduino.1_macOS_64bit.tar.gz
- https://downloads.arduino.cc/tools/avrdude_7.2-arduino.1_Linux_ARM64.tar.gz
- https://downloads.arduino.cc/tools/avrdude_7.2-arduino.1_Linux_ARMv6.tar.gz
- https://downloads.arduino.cc/tools/avrdude_7.2-arduino.1_Linux_64bit.tar.gz
- https://downloads.arduino.cc/tools/avrdude_7.2-arduino.1_Linux_32bit.tar.gz

## 関連プロジェクト

これらはこの SDKから派生、あるいは一部を構成している。

- [Bootloaders for modernAVR (AVR-Dx/Ex)](https://github.com/askn37/multix-zinnia-sdk-modernAVR/tree/main/bootloaders)
- [Bootloaders for megaAVR / tinyAVR](https://github.com/askn37/multix-zinnia-sdk-megaAVR/tree/main/bootloaders)
- [UPDI4AVR Firmware (FW634B)](https://github.com/askn37/multix-zinnia-updi4avr-firmware-builder/tree/main/libraries/UPDI4AVR/examples/UPDI4AVR_FW634B)
- [UPDI4AVR-USB](https://github.com/askn37/UPDI4AVR-USB/) AVR-DUを使用したUSB接続バージョン
- [JTAG2UPDI Firmware (Clone)](https://github.com/askn37/jtag2updi)

## USB4AVR-USB プログラムライター

0.3.0以降では、既定のプログラムライターが [UPDI4AVR-USB](https://github.com/askn37/UPDI4AVR-USB/) に更新された。
このソフトウェアは __Curiosity Nano AVR64DU32__ などの AVR-DUシリーズ搭載ボードに書き込むことで、UPDI、TPI、PDI 計3種のプログラミング方式をサポートする USB接続方式プログラムライターとして使用する事ができ、AVRDUDE 8.0以降からは PICKit4 (jtag3updi、jtag3tpi、jtag3pdi) 互換相当として認識される。
また専用設計の周辺回路を加えることで、UPDI と TPI の高電圧(HV)プログラミングも可能にする。

## EDBG USB Bootloader for AVR-DU series (euboot)

0.3.0以降では AVR-DUシリーズ専用に、USB Bootloader (euboot) が用意された。
AVRDUDE 8.0からは EDBGプロトコルを介した jtag3updi 互換相当として認識され、全メモリ領域の読み出しと、FUSE、LOCKBIT、Boot予約領域以外の書き換えができる。
また `boot_ax/dx/ex`3.72 同等のスニペット拡張を持ち、自己フラッシュ領域書き換え、および BOOTROW特殊領域の書き換えを支援する。

## 更新履歴

0.4.13 (26/12/07)
- (modernAVR/board) 一部の MENU FUSEが bootloaderに反映されない問題
- (euboot) v3.72.52 に改訂

0.4.12 (26/11/14)
- (board) 構成不良を修正
- (lib) 一部関数の属性変更
- (lib) USB/Utils 追加
- (lib) USB/CDC 修正
- (bootloader) v3.74 に改訂
- (euboot) v3.72.51 に改訂

0.4.11 (26/10/22)
- (board) 構成不良を修正
- (lib) USB/CDC 修正

0.4.10 (26/09/17)
- (core) 機能追加: `api/CVT.h`
- (*AVR) IDE2.x 修正
- (*AVR) Refactoring Variants

0.4.9 (26/09/07)
- (*AVR) `boards.txt`と`platform.txt`の改修（FUSE周り）

0.4.8 (26/09/01)
- (modernAVR) `boards.txt`に`Curiosity Nano`プリセットカテゴリを新設
- (modernAVR) Microchip.AVR8-atpack を`20260817` に更新
- (lib) サンプルスケッチ修正

0.4.7 (26/08/20)
- `euboot`を 3.72.50 に更新
- `boards.txt` の若干の修正
- (lib) 新規サンプルスケッチの追加

0.4.6 (26/08/20)
- `AVRXX_noloader...upload.maximum_size`のミスを修正
- (MicroAPI) `pinBitmask` マクロを追加

0.4.5 (26/08/10)
- (core) 使用者定義設定（`usrdef.h`）を追加

0.4.4 (26/08/05)
- __AVR32SD14/20/28/32__ に対応
- Microchip.AVR8-atpack を`20260522` に更新

0.4.3 (26/07/30)
- AVRDUDEを`8.2-avrdude`に更新
- メニューからBODとUPDI関係を非表示に変更（`.fuse`ファイルでの設定を推奨）
- カスタムリンカスクリプトを`variants`へ移動

0.4.2 (26/07/12)
- アップデート: `MacroMicroAPI_core` `MacroMicroAPI_lib`

0.4.1 (26/07/09) (modernAVR)
- `euboot@3.72.49`アップデート
- *AVR DU with USB Bootloader* で実験的な自動リセット付きスケッチアップロードに対応（Arduino Leonard/Pro Micro/Every Nano と同様の挙動）

0.4.0 (26/07/05)
- toolchainを`avr8-gcc/7.3.0-avr8-gnu-toolchain`に変更
  - [Microchip社の公開版](https://www.microchip.com/en-us/tools-resources/develop/microchip-studio/gcc-compilers)(atpackを含まない)を直接利用する
  - ただしWindows版のZipファイルには不具合（Javaで展開できない等）があったため、[https://askn37.github.io/](https://askn37.github.io/)から正常修正版を取得する
- atpack を `tools` アーカイブに分離変更
  - Microchip社の公開版はそのままでは Arduino IDEで扱えないため、[https://askn37.github.io/](https://askn37.github.io/)から修正版を取得する
  - 現時点では AVR_Lx/Sx ファミリには対応していない。特に AVR_Sx用の gcc/dev パッケージは準備されていない。（XC8が必要）
- AVRDUDEを`8.1-avrdude`に変更
  - [avrdudesの公開版](https://github.com/avrdudes/avrdude/releases)を直接利用する
  - Apple社のライセンス制限に基づき、Apple Silicon 用 amr64-darwin 版は存在せず、Rosetta 2 トランスレータを使用する。必要なら MacPorts や Homebrew から入手した実行ファイルと手動で置換する必要がある。
- リンカスクリプトを gcc15 準拠に更新
- bootloadersの修正と `hex`ファイルの増備、`bin`ファイル配布廃止
  - 計6種類の *Curiocity Nano* にも対応する

0.3.0
- AVRDUDEを`8.0-arduino.1`に更新。
- toolchainを`7.3.0-avr8-gnu-toolchain-241029`に更新。
- AVR-DUシリーズ専用`euboot`を同梱。
- AVR-DA-Sシリーズ、および AVR32EBxx シリーズのビルドに追加対応。

0.2.14 (24/08/11)
- (modernAVR/megaAVR) libraries から、TPI4AVR, UPDI4AVR submodule を除去（非標準化）
- (modernAVR) __AVR-DU系列専用__ USB周辺機能に暫定対応
  - `<SerialUSB.h>` 基本的な USB-SERIAL通信クラス
  - `<USB/CDC.h>` 上記の下位実装（USB-CDC）

0.2.13 (24/05/12)
- `7.3.0-avr8-gnu-toolchain-240510`に更新。
  - (modernAVR) __AVR16DU14/20/28/32__、__AVR32DU14/20/28/32__ 対応を追加。
  - (reduceAVR) __Xplained Nano ATtiny104__ に試験的対応。

*これ以前は公開終了*

## 関連リンク

- [[MultiX Zinnia Product : WiKi]](https://github.com/askn37/askn37.github.io/wiki)
- [[AVR.JP]](https://avr.jp)(日本語訳)
- [[AVR-LIBC]](https://cega.jp/avr-libc-jp/)(日本語訳)

## 許諾

各構成要素はそれぞれ異なる配布ライセンスに属する。条件はそれぞれの規約に従う。

- BSD License
  - avr-libc
- GNU General Public License v2.0
  - avr-gcc
  - avrdude
- MIT License
  - other original document and code
