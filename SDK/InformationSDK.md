# MultiX Zinnia Product SDK [*AVR] for Arduino IDE

このソフトウェア開発キットは、主に新世代のAVRファミリ
（Microchipブランド統合以降で発表されたもの）
について、Arduino IDEでの開発を支援するために構成されている。
AVR-GCC/AVR-LIBC を用いて書かれた C/C++/アセンブラ プログラムを
avrdude を用いて対象MCUにアップロードするまでの作業フローを提供する。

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
> 現在活性化中なのは `0.2.n`（AVR EA/EB系統対応、DU系統暫定対応）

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
- __MultiX Zinnia UPDI4AVR Firmware Builder__ [->HERE](https://github.com/askn37/multix-zinnia-updi4avr-firmware-builder)
  - __UPDI4AVR__ Firmware をサポートする [megaAVR] のサブセット。

> 共通基盤の AVR-GCC/AVR-LIBC toolchain は既知の AVR 8bit 系全種に対応している。\
> makeコマンドを別途用意すれば大抵の事はできるはず。（Windowsでも）

## 対象AVR

### [megaAVR] tinyAVR-0/1/2

|系統|pin|2KiB|4KiB|8KiB|16KiB|32KiB
|-|-|-|-|-|-|-|
|tinyAVR-0
||8 |__ATtiny202__|ATtiny402
||14|ATtiny204|ATtiny404|ATtiny804|ATtiny1604
||20|         |ATtiny406|ATtiny806|ATtiny1606
||24|         |         |ATtiny807|ATtiny1607
|tinyAVR-1
||8 |ATtiny212|__ATtiny412__
||14|ATtiny214|ATtiny414|__ATtiny814__|__ATtiny1614__
||20|         |__ATtiny416__|ATtiny816|__ATtiny1616__|__ATtiny3216__
||24|         |ATtiny417|ATtiny817|ATtiny1617|ATtiny3217
|tinyAVR-2
||14|         |ATtiny424|__ATtiny824__|ATtiny1624|ATtiny3224
||20|         |ATtiny426|ATtiny826|__ATtiny1626__|ATtiny3226
||24|         |ATtiny427|ATtiny827|__ATtiny1627__|ATtiny3227

- __Xplained mini ATtiny416__ : w/o bootloader
- __Curiosity Nano ATtiny1627__ : w/o bootloader

> __太字__ は実物確認済

### [megaAVR] megaAVR-0

|系統|pin|8KiB|16KiB|32KiB|48KiB
|-|-|-|-|-|-|
|megaAVR-0
||28|ATmega808|ATmega1608|ATmega3208|__ATmega4808__
||32|ATmega808|ATmega1608|ATmega3208|__ATmega4808__
||40|         |          |          |__ATmega4809__
||48|ATmega809|ATmega1609|ATmega3209|__ATmega4809__

- __Arduino UNO WiFi Rev.2__ : w/o bootloader
- __Arduino Nano Every__ : w/o bootloader

> __太字__ は実物確認済

### [modernAVR] AVR DA/DB/DD/DU/EA/EB

|系統|pin|8KiB|16KiB|32KiB|64KiB|128KiB
|-|-|-|-|-|-|-|
|AVR_DA
||28|        |         |AVR32DA28|AVR64DA28|__AVR128DA28__
||32|        |         |__AVR32DA32__|AVR64DA32|AVR128DA32
||48|        |         |AVR32DA48|AVR64DA48|AVR128DA48
||64|        |         |         |AVR64DA64|AVR128DA64
|AVR_DB
||28|        |         |AVR32DB28|AVR64DB28|__AVR128DB28__
||32|        |         |AVR32DB32|AVR64DB32|__AVR128DB32__
||48|        |         |AVR32DB48|AVR64DB48|__AVR128DB48__
||64|        |         |         |AVR64DB64|AVR128DB64
|AVR_DD
||14|        |AVR16DD14|__AVR32DD14__|AVR64DD14
||20|        |AVR16DD20|AVR32DD20|AVR64DD20
||28|        |AVR16DD28|AVR32DD28|__AVR64DD28__
||32|        |AVR16DD32|AVR32DD32|__AVR64DD32__
|AVR_DU
||14||AVR16DU14|AVR32DU14
||20||AVR16DU20|AVR32DU20
||28||AVR16DU28|AVR32DU28|__AVR64DU28__
||32||AVR16DU32|AVR32DU32|__AVR64DU32__
|AVR_EA
||28||AVR16EA28|AVR32EA28|AVR64EA28
||32||AVR16EA32|AVR32EA32|__AVR64EA32__
||48||AVR16EA48|AVR32EA48|__AVR64EA48__
|AVR_EB
||14||AVR16EB14|AVR32EB14
||20||AVR16EB20|AVR32EB20
||28||AVR16EB28|AVR32EB28
||32||__AVR16EB32__|AVR32EB32

- __Curiosity Nano AVR128DB48__ : w/o bootloader
- __Curiosity Nano AVR64EA48__ : w/o bootloader

> __太字__ は実物確認済\
> *斜体* は今後対応予定

### [reduceAVR]

- ATtiny4 ATtiny5 ATtiny9 __ATtiny10__
- *ATtiny20* *ATtiny40*
- *ATtiny102* __ATtiny104__ (試験的対応)

- __Xplained Nano ATtiny104__ (試験的対応)

> __太字__ は実物確認済\
> *斜体* は現在未対応（Variant選択なし）

## toolchain の配布元について

`package_multix_zinnia_index.json`を使用して SDK をセットアップすると、以下のツールチェインも自動的に取得・インストールされる。

インストールされる版はその時点での最新版であるが、Arduino IDE ボードマネージャーでのバージョン更新は以後行われず、その時点の版で固定される。
意識的に最新版へ更新するには、これらを使用する該当 SDK を一旦全てアンインストール／全て更新しなければならない。

### AVR-GCC + AVR-LIBC

AVR-GCC 本体と AVR-LIBC ライブラリは、Microchip社の一次配布元から提供されたものを使用する。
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

0.2.13以降

- https://askn37.github.io/archives/7.3.0-avr8-gnu-toolchain-240510-darwin_x86_64.tar.gz
- https://askn37.github.io/archives/7.3.0-avr8-gnu-toolchain-240510-windows_x86_64.tar.gz
- https://askn37.github.io/archives/7.3.0-avr8-gnu-toolchain-240510-linux_x86_64.tar.gz

0.2.10以降

- https://askn37.github.io/archives/7.3.0-avr8-gnu-toolchain-231214-darwin_x86_64.tar.gz
- https://askn37.github.io/archives/7.3.0-avr8-gnu-toolchain-231214-windows_x86_64.tar.gz
- https://askn37.github.io/archives/7.3.0-avr8-gnu-toolchain-231214-linux_x86_64.tar.gz

### AVRDUDE

AVRDUDE 実行バイナリは、Arduino社を一次配布元として提供される。
静的リンク化等の Arduino IDE用修正がされており、オリジナルとは必ずしも一致しない。
配布ライセンスは GPL 2.0 である。

リリース元 https://github.com/arduino/avrdude-packing/releases

0.2.6以降

- https://downloads.arduino.cc/tools/avrdude_7.2-arduino.1_Windows_32bit.tar.gz
- https://downloads.arduino.cc/tools/avrdude_7.2-arduino.1_macOS_64bit.tar.gz
- https://downloads.arduino.cc/tools/avrdude_7.2-arduino.1_Linux_ARM64.tar.gz
- https://downloads.arduino.cc/tools/avrdude_7.2-arduino.1_Linux_ARMv6.tar.gz
- https://downloads.arduino.cc/tools/avrdude_7.2-arduino.1_Linux_64bit.tar.gz
- https://downloads.arduino.cc/tools/avrdude_7.2-arduino.1_Linux_32bit.tar.gz

> 24/05/10 時点では依然として 7.3 には対応していないため、__AVR-DU/EA/EB__ 系統を SerialUPDI で扱うことはできない。

## 関連プロジェクト

これらはこの SDKから派生、あるいは一部を構成している。

- [Bootloaders for modernAVR (AVR-Dx/Ex)](https://github.com/askn37/multix-zinnia-sdk-modernAVR/tree/main/bootloaders)
- [Bootloaders for megaAVR / tinyAVR](https://github.com/askn37/multix-zinnia-sdk-megaAVR/tree/main/bootloaders)
- [UPDI4AVR Firmware (FW634B)](https://github.com/askn37/multix-zinnia-updi4avr-firmware-builder/tree/main/libraries/UPDI4AVR/examples/UPDI4AVR_FW634B)
- [UPDI4AVR-USB](https://github.com/askn37/UPDI4AVR-USB/) AVR-DUを使用したUSB接続バージョン
- [JTAG2UPDI Firmware (Clone)](https://github.com/askn37/jtag2updi)

## 更新履歴

- 0.2.14 (24/08/11)
  - (modernAVR/megaAVR) libraries から、TPI4AVR, UPDI4AVR submodule を除去（非標準化）
  - (modernAVR) __AVR-DU系列専用__ USB周辺機能に暫定対応
    - `<SerialUSB.h>` 基本的な USB-SERIAL通信クラス
    - `<USB/CDC.h>` 上記の下位実装（USB-CDC）

- 0.2.13 (24/05/12)
  - `7.3.0-avr8-gnu-toolchain-240510`に更新。
    - (modernAVR) __AVR16DU14/20/28/32__、__AVR32DU14/20/28/32__ 対応を追加。
    - (reduceAVR) __Xplained Nano ATtiny104__ に試験的対応。

- 0.2.12 (24/04/29)
  - 動作確認済に __AVR64DU28__ を追加。
  - `boot_ax/dx/ex`を 3.72 に更新。

- 0.2.11 (24/04/13)
  - __megaAVR__ : tinyAVR-0/1 の `<peripheral.h>` 定義ミスを修正、
  - __modernAVR__ : `platform.txt` のタイプミス修正。
    - 動作確認済に __AVR128DB28__、__AVR64DB28__ を追加。

- 0.2.10 (23/01/16)
  - `7.3.0-avr8-gnu-toolchain-231214`に更新。
    - __AVR64DU28/32__ に暫定対応。
    - 動作確認済に __AVR64EA32__、 __AVR64EA48__、 __AVR16EB32__、__ATtiny1627__, __ATtiny416__ を追加。
  - __Core Modules__ の `<api/UarfUART.h>`を微修正。`AVR_EVSYS=201`修正。
  - __Core Libraries__ の修正／追加と応用記述の追加。
    - `<ReadUART.h>`
    - `<UrowNVM.h>`
    - `<FlashNVM.h>`（BOOTROW 対応を追加）
  - Bootloader を FWV=3.71 に更新。

- 0.2.9 (23/12/11)
  - megaVAR/modernAVRについて、同梱ブートローダー全体を独自のArduino上位互換動作コードに変更。（`Optiboot`由来ソースコードを除去）
  - 同、CRCSCAN機能用CRC16/32検査値付与。
  - `<api/btools.h>`に`crc16_ccitt_false`関数を追加。

- 0.2.8 (23/11/24)
  - `7.3.0-avr8-gnu-toolchain-231113`に更新。
  - UPDI4AVR Firmware を`UPDI4AVR_FW634B`に変更。
    - `AVRDUDE 7.3`仕様に準拠。
    - HV制御は添付の`avrdude.conf.UPDI4AVR`を使用した場合に有効。
  - UPDI4AVR Software を`UPDI4AVR_FW606A`に変更。
    - `FW634B`からのバックポートにより、HV制御以外の機能性は概ね互換。

- 0.2.7 (23/10/18)
  - __AVR16EBxx__ に実験的対応
    - bootloader の正常動作は未確認
  - `dryrun`を書込器選択に追加。
  - `avrdude.conf`参照ルールの変更。
    - `arduino`/`UPDI4VAR`/`TPI4AVR`/`dryrun`を書込器に指定した場合のみ、ローカルの特別な設定ファイルを参照する。それ以外は規定の（tools/avrdude/etc内の）`avrdude.conf`を参照する。
    - この変更により、AVR_EA系統のようにまだ他の書込器で未対応／未検証のパーツ設定が分離された。

- 0.2.6 (23/10/16)
  - `7.2-arduino.1`に更新。
  - `7.3.0-avr8-gnu-toolchain-231004`に更新。
    - `Atmel.ATautomotive_DFP.2.0.214.atpack (2022-03-03)`追加。`ATtiny416auto`対応。
    - `Atmel.AVR-Ex_DFP.2.7.184 (2023-10-02)`対応。

- 0.2.5 (23/10/09)
  - AVR_EB系統の対応準備
  - `avrdude.conf.updi` 記述を avrdude 7.1 準拠に改正

- 0.2.4 (23/09/09)
  - `7.3.0-avr8-gnu-toolchain-230831`に更新。
    - `Atmel.ATmega_DFP.2.1.506 (2023-08-14)`対応。
    - `Atmel.AVR-Ex_DFP.2.6.181 (2023-08-24)`対応。
  - `programmers.txt`を改正。
    - `SerialUPDI`の`-xrtsdtr=High`オプションを有効化。

- 0.2.3 (23/07/09)
  - `7.3.0-avr8-gnu-toolchain-230628`に更新。
    - `Atmel.AVR-Ex_DFP.2.5.176 (2023-06-26)`対応。
    - `<avr/eeprom.h>`が`AVR_EA`でも正常動作するよう改善。
  - __AVR16EBxx__ 対応ヘッダが追加されたが、バリアントはまだサポートされていない。

- 0.2.2 (23/05/23)
  - `7.1-arduino.1`に更新。

- 0.2.1 (23/05/08)
  - `7.3.0-avr8-gnu-toolchain-230418`に更新。
    - `Atmel.AVR-Ex_DFP.2.4.168 (2023-04-18)`対応。
    - __注意__ : この版では未だ`<avr/eeprom.h>`が`AVR_EA`では正常動作しない。
  - __AVR16EAxx__、__AVR32EAxx__ をバリアント選択に追加。

- 0.2.0 (23/04/08)
  - `modernAVR`で`AVR_EA`対応。
    - 現時点の`AVR-LIBC`でビルド可能な __AVR64EA28/32/48__ をバリアント選択に追加。
    - __AVR64EA32__ を動作検証済表に追加。
    - 専用ブートローダー`optiboot_ex1`を追加。
    - `<api/FlashNVM.h>`に`AVR_EA`対応を追加。
    - __注意__ : 現時点の`AVR-LIBC`では`<avr/eeprom.h>`が`AVR_EA`で正常動作しない。

- 0.1.4 (23/04/01)
  - `7.3.0-avr8-gnu-toolchain-230322`に更新。
    - `Atmel.AVR-Ex_DFP.2.3.163 (2023-03-22)`対応。
  - `avrdude.conf.updi`を改正。
    - `UPDI4AVR`の既定速度を`9216000`bpsに変更。（多くのUSB-USART変換で扱える最大の安全速度）
    - `AVR_DA/DB_DD`の`EEPROM page-size`を16に訂正。

- 0.1.3 (23/03/15)
  - `avrdude.conf.updi`を改正。
    - `modernAVR`/`megaAVR`を共通化。
    - 書込器使用時の`EEPROM`書込異常対応。（`page-size`を8に統一）
    - `fuses`/`lock`のファイル指定書込異常対応。（`page-size`を1に統一）
  - `programmers.txt`を改正。
    - `SerialUPDI`の非公式な選択肢を削除。

- 0.1.2 (23/02/25)
  - `TaskChanger`の暗黙的`yield`グローバルフック書換を廃止。
  - `nop`と`wdt_reset`マクロを追加。
  - 動作確認済品種に`ATtiny1626`を追加。
  - `megaAVR`ボードマネージャの一部の不確実な`Serial`マクロを修正。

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
