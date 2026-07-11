# SerialUSB クラスリファレンス

AVR DUファミリ専用の USB-CDC (VCOM) シリアル通信クラス。
使用するには`<SerialUSB.h>`をインクルードする。
下位実装に`<USB/CDC.h>` `<api/macro_api.h>` を使用する。

## 用例

```cpp
#include <SerialUSB.h>

/* Serial マクロを上書きすると UART用の記述の多くをそのまま利用できる */
#undef Serial
#define Serial SerialUSB

void setup (void) {
  pinModeMacro(LED_BUILTIN, OUTPUT);

  /* USB-CDCでキャラクタデバイス型通信ポートを開く */
  Serial.begin(/* BAUD引数は使用されないので省略 */);
  while (!Serial);  /* USBホストと通信可能になるまで待機する */
  Serial.println(F("<SerialUSB startup>"));
  Serial.print(F("F_CPU=")).println(F_CPU, DEC);
  Serial.print(F("_AVR_IOXXX_H_=")).println(_AVR_IOXXX_H_);
}

void loop (void) {
  /* ブロッキングと文字落ちを避けるため、読み書き両方が許可の場合のみ実行 */
  while (Serial.available() > 0 && Serial.availableForWrite() > 0) {
    int _c = Serial.read();
    Serial.write(_c);
    /* 改行を検出するたびにLED状態をトグルする */
    if (_c == '\n') digitalWrite(LED_BUILTIN, TOGGLE);
  }
}
```

## 説明

`<SerialUSB.h>`は、USB 2.0 Full-Speed (12Mbps) 対応の USB-CDC 通信を導入できるクラスモジュールだ。`read()/write()` メソッドによるキャラクタデバイス USBシリアル通信を提供する。これらのメソッドはブロッキング動作（ハードウェアフロー）であるため、`read()`はホスト側がキャラクタを送るまで、`write()`はホスト側がキャラクタを受け取るまで、主プロセスの進行は抑止される。これを嫌ってノンブロック動作とするには、それぞれ`available()`で読み込み可能か、`availableForWrite()`で書き込み可能かを事前に調べるのが良い。

基本的には通常の UART `Serial` クラスと使い方は変わらないので `print()/println()` メソッドも通常通り使用できる。

上記の単純な実演サンプルでは、コードサイズ 3KiB以下、メモリ消費 0.3KiB以下である。

双方向キャラクタデバイス通信でのスループットは、実効1Mbps 程度まで可能である。

- 単方向であれば 2M〜5Mbps 程度は発揮可能（双方の処理性能にも依存）

## 対応OS と 制約

__Microchip AVR-DU__ シリーズにのみ、インストールして実行／利用することができる。他のチップには対応せず動作しない。

Windows／macosとも、通常の OS標準組込ドライバで認識される。追加の`.inf`ファイル組込等は必要ない。
使用される USBベンダーID／プロダクトID、および供給者識別符号は __AVR-DU__ シリーズ限定であるため Microchip社発行の、USB-CDC 通信用の汎用標識を使用している。

- USB-CDC VID: `0x04D8` + PID:`0x0B15`
- 供給者識別符号: `Microchip Technology Inc.`

Windowsの場合、自動選択される `USBser.sys` ドライバの制約により、通信切断時のファイルハンドル自動再接続は行われない。
該当ファイルハンドルをクローズするまで、COMポートの再使用はできない。

- SUSPEND／RESUME は通信断を伴うので、標準`USBser.sys`ドライバでは ファイルハンドル再オープンが必要。\
- 電源投入のまま USBポートを抜くと通信復帰までの間ミリ秒間隔で SUSPEND／RESUME 割込を繰り返し発生するため、ハードウェア／ソフトウェアともに対応が必要。現実には VBUS 電圧検出機能を備えていなければ、実用的な省電力化はできない。

## 使用上の注意

__AVR-DU__ シリーズの`F_CPU`設定は、最低 12MHz（12000000L）以上でなければならない。

> ただし __AVR64DU32__ の初期ロットシリコン（Rev. A3）は最高 20MHz以下でないと正常動作が保証されないので注意。

割込ベクタ（IRQ）を使用する。故に全体割込が禁止された状態（`ATOMIC_BLOCK`内や、割込ベクタ処理内）ではデッドロックが発生するため、各メソッドを使用してはならない。

> [!WARNING]
> 現在の実装では既定で、ホストPCから baud=1200bps を与えると強制チップリセットが発生する。これは Arduino IDE と連動するのに要求された機能であり、意図的なものである。
> これを無効にするには`setUse1200touch(false)`を使用する。

## <SerialUSB.h>

- [place of folder](https://github.com/askn37/MacroMicroAPI_lib/tree/main/src)

依存性：`<avr/io.h>` `<api/macro_api.h>` `<api/Print.h>` `<USB/CDC.h>`

### SerialUSB\_Class& begin (void)

USB0周辺機能をセットアップする。

```cpp
#include <SerialUSB.h>

/* 標準の記述 */
SerialUSB.begin();

/* 次のように Serial マクロを SerialUSB に書き換えると以後は */
/* UART用の記述の多くを流用できる */
#undef Serial
#define Serial SerialUSB
```

実際にホストPCとの通信パイプが確立するには、チップ内蔵の 48 MHz PLL（周波数逓倍器）の起動安定化時間も含むため、0.5〜1秒程度の遅延が発生する。
従って SerialUSB に何か読み書きするをする前には、以下の記述が必要になる。

```cpp
/* 通信可能になるまで主処理をブロッキングする */
while (!SerialUSB);

/* あるいは、ノンブロッキングで主処理を継続するには条件分岐する */
/* USB切断後も主処理を走行させ続けるのを保証するには、すべてこのように記述するのが良い */
if (SerialUSB) { /* 読み書き処理 */ }

/* 次のようにbeginとwrite/printを続けて記述すべきではない */
/* 通信接続成功前に書き込んだデータは暗に破棄される */
SerialUSB.begin().println(F("<startup>"));
```

> [!CAUTION]
> チップ内蔵の USBバス駆動用電圧LDO有効化の有無は回路設計に依存するため `begin()` では行わない。必要なら事前に以下のコードで有効化する。\
> `SYSCFG_VUSBCTRL = SYSCFG_USBVREG_bm;`\
> このLDOが 3.3Vの出力を維持するには、主電源が 4.35V〜5.5Vでかつ 2.1mA 以上でなければならない。

> [!WARNING]
> チップに内蔵された USB用PLLは、主クロックが 12 MHz 以上でないと動作しない。
> 故に `F_CPU` に `12000000L` 未満を事前定義してはならない。

> [!TIP]
> USB周辺機能の内蔵動作タイミングクロックは、ホストPCからのUSBパケット通信（keepalive）により常に自動で補正される。従ってチップへの主クロック供給用に、外部水晶発振器（Xtal）を用意する必然性はない。

### SerialUSB_Class& initiate (void)

これらは`begin()` の別名である。

### SerialUSB\_Class& begin (const uint32\_t /* unused */)

### SerialUSB_Class& initiate (const uint16\_t /* unused */)

これらは`begin()` の別名であるが、`CONSOLE_BAUD`等のボーレート定数値をひとつ許可する。初期化ボーレート値はホストPC側から指定されるため本来不要だが、他のUSART通信クラスとの互換性を保つためにある。

同時にこれらのメソッドは、ホストPCとの USB通信が確立するまで主処理をブロッキングする。つまり以下の記述は等価である。`Serial`マクロを`SerialUSB`インスタンスで置き換えている場合、従来の記述をそのまま流用できることになる。

```cpp
#include <SerialUSB.h>

/* 本来の記述 */
SerialUSB.begin();
while (!SerialUSB);
SerialUSB.println(F("\n<startup>"));

/* 一般的な UART 初期化に倣った記述 */
#undef Serial
#define Serial SerialUSB
Serial.begin(CONSOLE_BAUD).println(F("\n<startup>"));
```

> 必然的に USBポートを結線せずに MPUを起動した場合、主処理はこの記述で一時停止状態になる。

### void end (void)

USB通信を停止し、ホストPCとの通信パイプを切断する。通信再開には `begin()` 操作からやり直す。

```cpp
SerialUSB.end();
```

> [!CAUTION]
> USB周辺回路への内部LDO電源供給を有効化していて、これも停止するには `end()` の後に以下のコードを記述する。特に DeepSleep を行う際に有用。\
> `SYSCFG_VUSBCTRL = 0;`

### void reboot (void)

USB通信を停止し、ホストPCとの通信パイプを切断し、MPUに対してソフトウェアリセットを発行する。この記述のみクラスメソッドではなく、独立した関数であることに注意されたい。（`MicroAPI`の同名関数の再定義）

```cpp
#undef Serial
#define Serial SerialUSB

/* この記述は UART でも USB でも同様に機能する */

Serial.println(F("<Hit ENTER to continue>"));
while( Serial.read() != '\n' ) yield();

Serial.println(F("<Going reset>"));
Serial.flush();
reboot();
```

> 割込ベクタ内では使用できない。

### void setUse1200touch (bool \_bool)

Arduino IDE と連動するために、1200bpsで開閉した際にチップリセットを発生する機能がある。規定値は true。
このチップリセットを抑制する（1200bps通信を通常通り有効化する）には false を指定する。

```cpp
/* Disable Arduino IDE support for `upload.use_1200bps_touch` */
SerialUSB.setUse1200touch(false);
```

### size\_t write (const uint8_t \_c)

1キャラクタを出力する。送信緩衝バッファが空いていなければ空くまで（ブロッキングして）待つ。常に1を返す。

### size\_t write (const uint8\_t\* \_buffer, size\_t \_length)

指定のバッファから指定の量を書き出す。書けた量を返す。すべて書けるまで（ブロッキングして）待つ。

> [!WARNING]
> 指定バッファ長に（`INT_MAX`以外の）制限はないが、このメソッドを使用中にホストPCとの接続が断たれるとデッドロックに陥る可能性がある。

### int read (void)

受信バッファの先頭から 1キャラクタを得る。バッファが空なら `-1` を返す。読めなければ読めるまで（ブロッキングして）待つ。

### void setTimeout (uint16\_t \_timeout)

`readBytes()`メソッドのタイムアウト時間を設定する。指定単位はミリ秒だが、ホストPCとの通信状況で増減することがある。少なくとも`20`以上の指定が必要。

### size\_t readBytes (void\* \_buffer, size_t \_limit, char \_terminate = 0, uint8_t \_swevent = 0)

指定の`_buffer`に、最大`_limit`文字数、あるいは`_terminate`指定キャラクタ出現までを取得する。取得されたキャラクタ数を返す。`_buffer`の最後に`\0`は補完されないことに注意。

`_terminate`指定キャラクタは取得内容に含まれる。しかし`\0`は指定できない。受信キャラクタが`\0`であればそれは含まれる。そして BREAK と見做して受信待機を打ち切るだろう。メソッド実行中に USB通信が建たれたら BREAKして制御に戻る。

このメソッドのタイムアウト時間は `setTimeout(N)` メソッドで事前に設定することができる。初期値は`0`なので、何の処理もせずに BREAKする。

`_swevent`が`0`以外であるなら、それは事象システム EVSYS ストローブ指令と解釈され、最初の受信キャラクタ検出の瞬間に EVSYS_SWEVENTA レジスタへ代入し、任意の事象イベントを発火することが出来る。

> 各ビットが`EVSYS`チャネル番号[0-7]に対応。チャネル8番以上には対応していない。\
> 発火イベントが割込を惹起する場合はそちらの実行が優先され、そして受信落ちを経験するだろう。だが全体割込禁止中でもこのメソッドが機能することは留意されたい。

```cpp
SerialUSB.setTimeout(100);

size_t length;
char buff[INTERNAL_SRAM_SIZE / 4];
length = SerialUSB.readBytes(&buff, sizeof(buff), '\n');
if (length) SerialUSB.write(&buff, length);
```

### void flush (void)

送信バッファが空になるのを（ブロッキングして）待つ。

### void clear (void)

受信バッファを空にする。USBバスが STOP/RESUME 後の通信再開時に、ホストPCから送信待機中だったデータが送られてくる場合があるが、これを破棄するのに有用。

### size\_t available (void)

受信バッファに格納されているデータ長を（ノンブロッキングで）返す。受信バッファ長は 64byte 固定である。

### size\_t availableForWrite (void)

送信バッファが空きサイズを（ノンブロッキングで）返す。送信バッファ長は 64byte 固定である。
空いていなければ（前の送信実行中であれば）`0`を返す。

### int peek (void)

受信バッファ内にある最後の 1キャラクタを（ノンブロッキングで）返す。受信バッファが空であれば `-1` を返す。

### bool find (const uint8\_t \_c = '\n')

受信バッファ内に（ノンブロッキングで）指定の 1キャラクタが見つかれば真を返す。
キャラクタを指定しなければ`\n`を探す。

### Print& print (...)

print文とその派生メソッドは[`<api/Print.h>`](https://github.com/askn37/askn37.github.io/wiki/Micro_API#apiprinth)を参照のこと。

### void setSerialState (USB::CDC::SerialState\_t& \_serialstate)

ホストPC側に通知するシリアル通信状態を、構造体で設定する。
送信されるタイミングは以下の `USB::CDC` コールバック後である。

```cpp
namespace USB::CDC {
  void cb_bus_event_start (void);
  void cb_cdc_set_sendbreak (uint16_t _sendbreak);
  void cb_cdc_clear_sendbreak (void);
}
```

用法；

```cpp
#include <USB/CDC.h>

USB::CDC::SerialState_t SerialState;

SerialState.bOverRun = 0;
SerialUSB.setSerialState(SerialState);
```

構造体定義は以下に示す；

```cpp
namespace USB::CDC {
  /* CDC SerialState : 2 bytes */
  typedef struct {              /* DTE    DCE       */
    bool     bRxCarrier  : 1;   /* DCD <- CD        */
    bool     bTxCarrier  : 1;   /* DSR <- ER or DTR */
    bool     bBreak      : 1;
    bool     bRingSignal : 1;   /*  RI <- RI        */
    bool     bFraming    : 1;   /* Frame Error   */
    bool     bParity     : 1;   /* Parity Error  */
    bool     bOverRun    : 1;   /* Overrun Error */
    bool     reserve     : 1;
    uint8_t  reserved;
  } PACKED SerialState_t;
}
```

### USB::CDC::LineState\_t& getLineState (void)

ホストPC側から通知されるシリアル通信*状態*を、構造体で取得する。受信した通知内容は以下の `USB::CDC` コールバック前に更新される。

```cpp
namespace USB::CDC {
  void cb_cdc_set_linestate (LineState_t* _linestate);
}
```

用法；

```cpp
#include <USB/CDC.h>

USB::CDC::LineState_t LineState;

LineState = SerialUSB.getLineState();
if (!LineState.bStateDTR) { /* DTR DOWN (ON) */ }
```

構造体定義は以下に示す；

```cpp
namespace USB::CDC {
  /* CDC ControlLineState : 1 bytes */
  typedef struct {
    bool     bStateDTR   : 1;   /* DTR -> DSR or DCD */
    bool     bStateRTS   : 1;   /* RTS -> CTS        */
  } PACKED LineState_t;
}
```

### USB::CDC::LineEncoding\_t& getLineEncoding (void)

ホストPC側から通知されるシリアル通信*情報*を、構造体で取得する。
受信した通知内容は以下の `USB::CDC` コールバック前に更新される。

```cpp
namespace USB::CDC {
  void cb_cdc_set_lineencoding (LineEncoding_t* _lineencoding);
}
```

用法；

```cpp
#include <USB/CDC.h>

USB::CDC::LineEncoding_t LineEncoding;

LineState = SerialUSB.getLineEncoding();
if (LineEncoding.dwDTERate == 1200) { /* ... */ }
```

定数および構造体定義は以下に示す；

```cpp
namespace USB::CDC {
  enum LineEncoding_enum {
    StopBits_1   = 0
  , StopBits_1H  = 1
  , StopBits_2   = 2
  , Parity_None  = 0
  , Parity_Odd   = 1
  , Parity_Even  = 2
  , Parity_Mark  = 3
  , Parity_Space = 4
  };

  /* CDC Line Coding : 7 bytes */
  typedef struct {
    uint32_t dwDTERate   = 9600U;
    uint8_t  bCharFormat = StopBits_1;
    uint8_t  bParityType = Parity_None;
    uint8_t  bDataBits   = 8;   /* 5,6,7,8,16(9) */
  } PACKED LineEncoding_t;
}
```
