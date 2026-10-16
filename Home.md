# MultiX Zinnia Product

## MultiX Zinnia Product SDK [*AVR] for Arduino IDE

このソフトウェア開発キットは、主に新世代のAVRファミリ
（Microchipブランド統合以降で発表されたもの）
について、Arduino IDEでの開発を支援するために構成されている。
AVR-GCC/AVR-LIBC を用いて書かれた C/C++/アセンブラ プログラムを
avrdude を用いて対象MCUにアップロードするまでの作業フローを提供する。

__警告: Arduino互換APIは提供されない。__

- [__SDK紹介__](https://github.com/askn37/askn37.github.io/wiki/InformationSDK) -- 概要
  - [__MultiX Zinnia Product SDK [megaAVR]__](https://github.com/askn37/multix-zinnia-sdk-megaAVR)
    - megaAVR-0 と tinyAVR-0/1/2 系統。（Atmelブランド世代）
  - [__MultiX Zinnia Product SDK [modernAVR]__](https://github.com/askn37/multix-zinnia-sdk-modernAVR)
    - AVR DA/DB/DD/EA 系統。（Microchipブランド世代）
  - [__MultiX Zinnia Product SDK [reduceAVR]__](https://github.com/askn37/multix-zinnia-sdk-reduceAVR)
    - 旧世代AVRのうち TPI方式に対応した系統。（Atmelブランド世代）
- [__BuildOptions__](https://github.com/askn37/askn37.github.io/wiki/SDK_BuildOptions) -- IDEサブメニューで変更できるビルド設定 :up:
- __[Core Modules](https://github.com/askn37/MacroMicroAPI_core) リファレンス__
  - [Macro_API](https://github.com/askn37/askn37.github.io/wiki/Macro_API)
  - [Micro_API](https://github.com/askn37/askn37.github.io/wiki/Micro_API)
    - [糖衣構文](https://github.com/askn37/askn37.github.io/wiki/SyntaxSugar)
    - [[reduceAVR] 補足](https://github.com/askn37/askn37.github.io/wiki/reduceAVR)
  - [HarfUART](https://github.com/askn37/askn37.github.io/wiki/HarfUART) -- 割込を使わない半二重非同期UARTクラス
  - [TWIM](https://github.com/askn37/askn37.github.io/wiki/TWIM) -- 割込を使わない二線式I2C主装置クラス
  - [FreeStanding/CVT作成支援](https://github.com/askn37/askn37.github.io/wiki/CVT)
- __[Core Libraries](https://github.com/askn37/MacroMicroAPI_lib) リファレンス__ -- マイクロコントローラーデバイス応用開発支援
  - [FlashNVM](https://github.com/askn37/askn37.github.io/wiki/FlashNVM) -- フラッシュメモリ自己書換および BOOTROW領域読み書き支援ツール
  - [FontSets](https://github.com/askn37/askn37.github.io/wiki/FontSets) -- OLED/LCD用英数フォント
  - [GPS_RMC](https://github.com/askn37/askn37.github.io/wiki/GPS_RMC) -- 簡易的GPS位置/時刻情報取得支援クラス
  - [OLED_SSD1306](https://github.com/askn37/askn37.github.io/wiki/OLED_SSD1306) -- OLEDパネル(I2C)制御用疑似コンソールクラス
  - [ReadUART](https://github.com/askn37/askn37.github.io/wiki/ReadUART) -- 受信割込を使う準全二重非同期UARTクラス
  - [SoftwareUART](https://github.com/askn37/askn37.github.io/wiki/SoftwareUART) -- 割込を使わない半二重非同期UARTクラス（ソフトウェア動作）
  - [TaskChanger](https://github.com/askn37/askn37.github.io/wiki/TaskChanger) -- 協調的マルチタスク支援ツール
  - [TimeoutTimer](https://github.com/askn37/askn37.github.io/wiki/TimeoutTimer) -- タイムアウトタイマー支援ツール
  - [UrowNVM](https://github.com/askn37/askn37.github.io/wiki/UrowNVM) -- USERROW領域書き換え支援ツール
  - [XRTC_PCF85063A](https://github.com/askn37/askn37.github.io/wiki/XRTC_PCF85063A) -- I2CカレンダーICクラス
  - [bcddatetime](https://github.com/askn37/askn37.github.io/wiki/bcddatetime) -- BCD時間表現とMJD通日可換支援
  - [SerialUSB](https://github.com/askn37/askn37.github.io/wiki/SerialUSB) -- 基本的なUSBシリアル通信クラス（AVR-DU系列専用）
  - [USB/CDC](https://github.com/askn37/askn37.github.io/wiki/USB_CDC) -- USB-CDC基本実装（AVR-DU系列専用）
- __[Core Libraries](https://github.com/askn37/MacroMicroAPI_lib) サンプルスケッチ__
  - 多彩な方法で「Lチカ」応用記述
    - [基本的な遅延ループで"Blink"実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Blink%20variations/Blink_01_Basic)
    - [TCB計時機で"Blink"実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Blink%20variations/Blink_02_delay)
    - [PIT周期割込で"Blink"実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Blink%20variations/Blink_03_PIT)
    - [PIT周期割込＋CPU休止で"Blink"実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Blink%20variations/Blink_04_PIT_sleep)
    - [PWM信号を生成して"Blink"実演（CPU不使用）](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Blink%20variations/Blink_05_PIT_PWM)
    - [PFM信号を生成して"Blink"実演（ホタル明滅：CPU不使用）](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Blink%20variations/Blink_06_PFM)
    - [PITでPFM信号生成して"Blink"実演（ホタル明滅）](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Blink%20variations/Blink_07_PIT_PFM)
    - [RTC計時機で"Blink"実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Blink%20variations/Blink_08_delay_SLOW)
    - [TaskChangerで"Blink"実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Blink%20variations/Blink_09_TaskChanger)
    - [CPUを512Hzの超低速駆動で"Blink"実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Blink%20variations/Blink_10_ULP)
  - 不揮発メモリ制御応用記述
    - [SRAMによる疑似不揮発メモリ実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/EEPROM%20and%20NVM/SRAM_persistent)
    - [EEPROMを読み書きする実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/EEPROM%20and%20NVM/EEPROM_sample)
    - [フラッシュメモリ領域を読み書きする実演その1](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/EEPROM%20and%20NVM/FlashNVM_sample)
    - [フラッシュメモリ領域を読み書きする実演その2](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/EEPROM%20and%20NVM/FlashNVM_fillspace)
    - [自分自身を消去してブートローダーだけを残す実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/EEPROM%20and%20NVM/SelfErase)
    - [USERROW領域を読み書きする実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/EEPROM%20and%20NVM/USERROW_sample)
    - [BOOTROW領域を読み書きする実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/EEPROM%20and%20NVM/BOOTROW_sample)
    - [ソースコード内での特殊メモリ初期化と HEXファイル生成の実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/EEPROM%20and%20NVM/MemSpace)
  - 様々な計時器/計数器応用記述
    - [コード実行時間を計測するベンチマーク実演（TCB2組32bit計数器使用）](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Timer%20applications/Benchmark)
    - [フォトICで照度を計測表示するシリアルプロッタ実演（S9705用）](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Timer%20applications/PHIC_S9705)
    - [フォトICで得た照度でLEDの明滅速度を変化させる実演（S9705用）](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Timer%20applications/PHIC_S9705_PFM)
    - [サーボモーターをPWM制御する実演（FS0403用）](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Timer%20applications/Servo_TCB2)
    - [タイムアウトブロック実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Timer%20applications/TimeoutTimer)
    - [協調的マルチタスク実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Timer%20applications/TaskChanger)
  - UART制御応用記述
    - [単純な組込ハードウェア実装UARTの実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/UART%20and%20USART/HardwareUART_Echo)
    - [リードバッファ付き組込ハードウェア実装UARTの実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/UART%20and%20USART/ReadUART_Echo)
    - [単純なソフトウェア実装UARTの実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/UART%20and%20USART/SoftwareUART_Echo)
    - [AVR_DD14/20品種での USART1_TXD 端子代替方法の実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/UART%20and%20USART/Special_AVR_DD14)
    - [GPIOキャプチャによる簡易ロジックアナライザー](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Timer%20applications/Logic_Analyzer)
  - I2C制御応用記述
    - [TWI/I2Cバス捜索の実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Two%20Wire%20Interfaces/TWI_BUS_Scan)
    - [OLEDディスプレイ（SSD1306 128x64 pixel）キャラクタコンソール実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Two%20Wire%20Interfaces/OLED_SSD1306_128x64)
    - [OLEDディスプレイ（SH1106 128x64 pixel）キャラクタコンソール実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Two%20Wire%20Interfaces/OLED_SH1106_128x64)
    - 外部カレンダーRTC `PCF85063A`の応用記述
      - [アラーム割込によるCPU休止解除の実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Two%20Wire%20Interfaces/External_RTC/XRTC_Interrupt)
      - [シリアルモニターからのUARTによる時刻設定の実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Two%20Wire%20Interfaces/External_RTC/XRTC_ConsoleAdjust)
      - [UART式GPSからの時刻設定の実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Two%20Wire%20Interfaces/External_RTC/XRTC_GPS_Adjust)
      - [12時間表示モード時刻の実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Two%20Wire%20Interfaces/External_RTC/XRTC_12HourMode)
      - [400年カレンダー時刻の実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Two%20Wire%20Interfaces/External_RTC/XRTC_CenturyDays)
      - [CPU動作周波数校正の実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Two%20Wire%20Interfaces/External_RTC/XRTC_FreqCalibHF)
      - [外部RTCと内蔵RTCでのPFM信号生成"Blink"実演（ホタル明滅）](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Two%20Wire%20Interfaces/External_RTC/XRTC_Blink_PFM)
  - USB周辺機能（AVR-DU系列専用）
    - [SerialUSBの基本的な実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/USB%20for%20AVR-DU%20series/SerialUSB_Echo)
    - [SerialUSBの基本的な実演:イベント表示付き](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/USB%20for%20AVR-DU%20series/SerialUSB_Echo_and_Event)
  - その他の応用記述
    - [全外部端子による"Blink"実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Miscellaneous/Blink_PINALL)
    - [外部バイナリファイルをコード中にインポートする実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Miscellaneous/Import_BinFile)
    - [標準C言語ライブラリを含まない純粋C言語記述の実演](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Miscellaneous/NativeC)
- __[M5 Modules](https://github.com/askn37/M5_Modules_lib) サンプルスケッチ__ -- 半田付不要のラピッドプロトタイピング支援
  - [ENV III環境センサー（U001-C）実演](https://github.com/askn37/M5_Modules_lib/tree/main/examples/M5_ENV3)
  - [TOF測距センサー（U010）実演](https://github.com/askn37/M5_Modules_lib/tree/main/examples/M5_TOF)
  - [NCIR非接触温度センサー（U028）実演](https://github.com/askn37/M5_Modules_lib/tree/main/examples/M5_NCIR)
  - [OLEDディスプレイ（U119）キャラクタコンソール実演](https://github.com/askn37/M5_Modules_lib/tree/main/examples/M5_OLED_Console)
  - [OLEDディスプレイ（U119）周波数表示実演](https://github.com/askn37/M5_Modules_lib/tree/main/examples/M5_OLED_Freq)
  - [NCIR非接触温度センサー＋OLEDディスプレイ表示（U028+U119）実演](https://github.com/askn37/M5_Modules_lib/tree/main/examples/M5_NCIR_OLED)
  - [Mini GPS/BDS（U032）NMEA表示実演](https://github.com/askn37/M5_Modules_lib/tree/main/examples/M5_GPS_NMEA)
  - [Mini GPS/BDS（U032）緯度経度表示実演](https://github.com/askn37/M5_Modules_lib/tree/main/examples/M5_GPS_LatLon)
- __[[reduceAVR] Core Libraries](https://github.com/askn37/multix-zinnia-sdk-reduceAVR/tree/main/libraries/reduceAVR/examples) サンプルスケッチ__
  - 多彩な方法で「Lチカ」応用記述
    - [[reduceAVR] 遅延ループ時間待機による"Blink"実演](https://github.com/askn37/multix-zinnia-sdk-reduceAVR/tree/main/libraries/reduceAVR/examples/Blink%20variations/Blink_01_Basic)
    - [[reduceAVR] タイマー出力による"Blink"実演](https://github.com/askn37/multix-zinnia-sdk-reduceAVR/tree/main/libraries/reduceAVR/examples/Blink%20variations/Blink_02_TIM0_PWM)
    - [[reduceAVR] WDT周期割込による"Blink"実演](https://github.com/askn37/multix-zinnia-sdk-reduceAVR/tree/main/libraries/reduceAVR/examples/Blink%20variations/Blink_03_WDT)
    - [[reduceAVR] 2種の周期割込による"Blink"実演（ホタル明滅）](https://github.com/askn37/multix-zinnia-sdk-reduceAVR/tree/main/libraries/reduceAVR/examples/Blink%20variations/Blink_04_Interrupt_PFM)
    - [[reduceAVR] 2種の周期割込による"Blink"実演（ホタル明滅）Rev.B](https://github.com/askn37/multix-zinnia-sdk-reduceAVR/tree/main/libraries/reduceAVR/examples/Blink%20variations/Blink_05_8bit_PFM)
  - UART制御応用記述
    - [[reduceAVR] 単純な組込ハードウェア実装UARTの実演（ATtiny102/104専用）](https://github.com/askn37/multix-zinnia-sdk-reduceAVR/tree/main/libraries/reduceAVR/examples/UART%20and%20USART/TinyUART)
  - その他の応用記述
    - [[reduceAVR] “UPDI Reset Plus” Firmware](https://github.com/askn37/multix-zinnia-sdk-reduceAVR/tree/main/libraries/reduceAVR/examples/Miscellaneous/UPDI_Reset_Plus)
- __FAQ and HACK__
  - [AVR-LIBC ヘッダーファイル要約](https://github.com/askn37/askn37.github.io/wiki/AVR_LIBC_Header)
  - [ADC 設定テンプレート](https://github.com/askn37/askn37.github.io/wiki/ADC_Template)
  - [CCL注文論理回路応用例](https://github.com/askn37/askn37.github.io/wiki/CCL_LUT)
  - [DCDCコンバーター](https://github.com/askn37/askn37.github.io/wiki/DCDC_Converter) :new:
  - [タイマー設定テンプレート](https://github.com/askn37/askn37.github.io/wiki/Timer_Template)
  - [USART 分数ボーレート発生器](https://github.com/askn37/askn37.github.io/wiki/USART_BAUD)
  - **USB Control for AVR-DU**
    - [AVR DU 系列の USB 周辺機能実装](https://github.com/askn37/askn37.github.io/wiki/USB_Peripheral) :new:
- __Appendix__
  - [modernAVR 周辺機能比較一覧](https://github.com/askn37/askn37.github.io/wiki/Peripheral)
  - [ICSPコネクタ端子配列](https://github.com/askn37/askn37.github.io/wiki/ICSP_Connector)
  - [Bootloaders for modernAVR](https://github.com/askn37/multix-zinnia-sdk-modernAVR/tree/main/bootloaders) - AVR-Dx/Ex/Lx/Sx 系統用 Arduino 互換ブートローダー
  - [Bootloaders for megaAVR / tinyAVR](https://github.com/askn37/multix-zinnia-sdk-megaAVR/tree/main/bootloaders) - tinyAVR-0/1/2、megaAVR-0 系統用 Arduino 互換ブートローダー
  - [UPDI4AVR-USB](https://github.com/askn37/UPDI4AVR-USB/) - UPDI/PDI/TPI/ISP プログラムライター
  - [JTAG2UPDI Firmware (Clone)](https://github.com/askn37/jtag2updi/) - UPDI プログラムライター
  - *以下は更新凍結中 : 参考リンク*
    - [UPDI4AVR Software](https://github.com/askn37/UPDI4AVR-Software/)
    - [UPDI4AVR Firmware (FW634B)](https://github.com/askn37/multix-zinnia-updi4avr-firmware-builder/tree/main/libraries/UPDI4AVR/examples/UPDI4AVR_FW634B)
    - [TPI4AVR Software](https://github.com/askn37/TPI4AVR/)

> __reduceAVR__ は上述のほとんどの機能とライブラリを使用できないことに注意。

