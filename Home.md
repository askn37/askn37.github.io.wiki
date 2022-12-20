# Multix Zinnia Product

## Multix Zinnia Product SDK [*AVR] for Arduino IDE

このソフトウェア開発キットは、主に新世代のAVRファミリ
（Microchipブランド統合以降で発表されたもの）
について、Arduino IDEでの開発を支援するために構成されている。
AVR-GCC/AVR-LIBC を用いて書かれた C/C++/アセンブラ プログラムを
avrdude を用いて対象MCUにアップロードするまでの作業フローを提供する。

__警告: Arduino互換APIは提供されない。__

- [__SDK紹介__](https://github.com/askn37/askn37.github.io/wiki/InformationSDK) -- 概要
  - [__Multix Zinnia Product SDK [megaAVR]__](https://github.com/askn37/multix-zinnia-sdk-megaAVR)
    - megaAVR-0 と tinyAVR-0/1/2 系統。（Atmelブランド世代）
  - [__Multix Zinnia Product SDK [modernAVR]__](https://github.com/askn37/multix-zinnia-sdk-modernAVR)
    - AVR DA/DB/DD 系統。（Microchipブランド世代）
  - [__Multix Zinnia Product SDK [reduceAVR]__](https://github.com/askn37/multix-zinnia-sdk-reduceAVR)
    - 旧世代AVRのうち TPI方式に対応した系統。（Atmelブランド世代）
- [__BuildOptions__](https://github.com/askn37/askn37.github.io/wiki/SDK_BuildOptions) -- IDEサブメニューで変更できるビルド設定
- __Core Modules リファレンス__
  - [Macro_API](https://github.com/askn37/askn37.github.io/wiki/Macro_API)
  - [Micro_API](https://github.com/askn37/askn37.github.io/wiki/Micro_API)
  - [HarfUART](https://github.com/askn37/askn37.github.io/wiki/HarfUART) -- 割込を使わない半二重非同期UARTクラス
  - [TWIM](https://github.com/askn37/askn37.github.io/wiki/TWIM) -- 割込を使わない二線式I2C主装置クラス
- __Core Libraries リファレンス__ -- マイクロコントローラーデバイス応用開発支援
  - [FlashNVM](https://github.com/askn37/askn37.github.io/wiki/FlashNVM) -- フラッシュメモリ自己書換支援ツール
  - [FontSets](https://github.com/askn37/askn37.github.io/wiki/FontSets) -- OLED/LCD用英数フォント
  - [GPS_RMC](https://github.com/askn37/askn37.github.io/wiki/GPS_RMC) -- 簡易的GPS位置/時刻情報取得支援クラス
  - [SoftwareUART](https://github.com/askn37/askn37.github.io/wiki/SoftwareUART) -- 割込を使わない半二重非同期UARTクラス（ソフトウェア動作）
  - [TaskChanger](https://github.com/askn37/askn37.github.io/wiki/TaskChanger) -- 協調的マルチタスク支援ツール
  - [TimeoutTimer](https://github.com/askn37/askn37.github.io/wiki/TimeoutTimer) -- タイムアウトタイマー支援ツール
  - [XRTC_PCF85063A](https://github.com/askn37/askn37.github.io/wiki/XRTC_PCF85063A) -- I2CカレンダーICクラス
  - [bcddatetime](https://github.com/askn37/askn37.github.io/wiki/bcddatetime) -- BCD時間表現とMJD通日可換支援
- __M5 Modules リファレンス__ -- 半田付不要のラピッドプロトタイピング支援
  - M5_ENV3_QMP6988
  - M5_ENV3_SHT3X
  - M5_HUB_PCA9548AP
  - M5_NCIR_MLX90614
  - M5_OLED_SH1107
  - M5_TOF_VL53L0X
- __様々なサンプルスケッチ__
- __Appendix__
  - [modernAVR 周辺機能比較一覧](https://github.com/askn37/askn37.github.io/wiki/Peripheral)
  - [Bootloaders for modernAVR](https://github.com/askn37/multix-zinnia-sdk-modernAVR/tree/main/bootloaders)
  - [Bootloaders for megaAVR / tinyAVR](https://github.com/askn37/multix-zinnia-sdk-megaAVR/tree/main/bootloaders)
  - [UPDI4AVR Firmware](https://github.com/askn37/UPDI4AVR)
  - [TPI4AVR Firmware](https://github.com/askn37/TPI4AVR)

> __reduceAVR__ はここに上げたほとんどの機能とライブラリを使用できないことに注意。
