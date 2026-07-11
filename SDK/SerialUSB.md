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

割込ベクター（IRQ）は何ら定義しない。各メソッドが主処理から定期的に呼ばれることで、割込フラグに応じた処理が実行される。
故に全体割込が禁止された状態（`ATOMIC_BLOCK`内や、割込ベクタ処理内）ではデッドロックが発生するため、各メソッドを使用してはならない。

> [!WARNING]
> 現在の実装では既定で、ホストPCから baud=1200bps を与えると強制チップリセットが発生する。これは Arduino IDE と連動するのに要求された機能であり、意図的なものである。

## <SerialUSB.h>

- [place of folder](https://github.com/askn37/MacroMicroAPI_lib/tree/main/src)

依存性：`<avr/io.h>` `<api/macro_api.h>` `<api/Print.h>` `<USB/CDC.h>`

### SerialUSB\_Class& begin (const uint32\_t /* unused */)

### SerialUSB\_Class& begin (void)

USB0周辺機能をセットアップする。初期化ボーレート値はホストPC側から指定されるため不要だが、他のUSART通信クラスとの互換性のため一つの定数ラベルを許容する。

```cpp
/* 標準の記述 */
SerialUSB.begin();

/* 定数を指定しても無視される */
SerialUSB.begin(CONSOLE_BAUD);
/* CONSOLE_BAUD は UART で有効 */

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

### SerialUSB_Class& initiate (const uint16\_t /* unused */)

### SerialUSB_Class& initiate (void)

これらは`begin()` の別名である。

### void end (void)

USB通信を停止し、ホストPCとの通信パイプを切断する。通信再開には `begin()` 操作からやり直す。

```cpp
SerialUSB.end();
```

> [!CAUTION]
> USB周辺回路への内部LDO電源供給を有効化していて、これも停止するには `end()` の後に以下のコードを記述する。特に DeepSleep を行う際に有用。\
> `SYSCFG_VUSBCTRL = 0;`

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

## <USB/CDC.h>

- [place of folder](https://github.com/askn37/MacroMicroAPI_lib/tree/main/src/USB)

依存性：`<avr/io.h>` `<api/macro_api.h>`

`USB::CDC`名前空間は`<SerialUSB.h>`の下位実装で、抽象化されていない低レベル関数とワーク構造体用の定義、コールバック関数などを実装している。

> [!WARNING]
> 現在の実装では既定で、ホストPCから baud=1200bps を与えると強制チップリセットが発生する。これは Arduino IDE と連動するのに要求された機能であり、意図的なものである。\
> この一点以外は、AVR_DUチップを一般化された USB-UART 双方向変換器として実用化できる全ての機能を備えている。

### イベントコールバック関数

USB通信での各種の発生イベントは、コールバック関数を介して、ユーザーコードにリアルタイムで伝達される。`USB::CDC`名前空間に属するそれぞれの規定のコールバック関数には __weak__ 属性が付されているので、ユーザーコードで任意に上書き実体登録ができる。受け渡し変数には __volatile__ 属性を付加すべきだ。また割込中での呼び出しであるため、実行コードは必要最小限としなけれればならない。

以下に再登録可能なコールバック関数のリストを示す。これらのプロトタイプ宣言は`<USB/CDC.h>`で見ることができる。

- void cb_bus_event_sof (void);
- void cb_bus_event_suspend (void);
- void cb_bus_event_resume (void);
- void cb_bus_event_reset (void);
- void cb_bus_event_stalled (void);
- void cb_bus_event_underflow (void);
- void cb_bus_event_overflow (void);
- void cb_bus_event_start (void);
- void cb_bus_event_stop (void);
- bool cb_bus_check (void);
- void cb_cdc_set_lineencoding (LineEncoding_t* _lineencoding);
- void cb_cdc_set_linestate (LineState_t* _linestate);
- void cb_cdc_set_sendbreak (uint16_t _sendbreak);
- void cb_cdc_clear_sendbreak (void);

これらの再定義は`USB::CDC`名前空間内に記述する。

```cpp
volatile uint16_t _ss = 0;
namespace USB::CDC {
  void cb_cdc_set_sendbreak (uint16_t _sendbreak) { _ss = _sendbreak; }
}
```

### void cb\_bus\_event\_sof (void)

SOFトークン受信通知。この割込が有効であれば、少なくとも 1ms に1回以上通知される。バルク転送中は 1ms に10回以上発生する場合もある。

ただし`USB::CDC`実装においてはそれが必要な場合しか SOF割込を有効にしないため、これが期待通り動作することはない。

### void cb\_bus\_event\_suspend (void)

SUSPEND遷移通知。これを受信したら、USBデバイスは可及的速やかに低電力状態へ移行すべきである。バスパワー装置に対しては 2mA 以下の電流しか供給されなくなる可能性がある。

> VBUS状態取得`cb_bus_check()`を別途実装しないのであれば、利用価値はない。

### void cb\_bus\_event\_resume (void)

RESUME遷移通知。USBデバイスは通常電力状態への復帰を試みることができる。これに先立って`USB::CDC`実装は USB通信の再開を開始する。

> VBUS状態取得`cb_bus_check()`を別途実装しないのであれば、利用価値はない。

- `USB::CDC`実装においては USB通信線リセット検出と区別されず、現在の USBアドレスは破棄され、初期化エニュメレーションの開始準備を行う。

### void cb\_bus\_event\_reset (void)

USB通信線リセット検出通知。これに先立って`USB::CDC`実装は現在割り当てられている USBアドレスを破棄し、初期化エニュメレーションの開始準備を行う。

### void cb\_bus\_event\_stalled (void)

USB通信線失速状態検出通知。`USB::CDC`実装（およびその機能拡張）が`STALLED`状態をホストに通達すると、それが解消されるまで継続して通知される可能性がある。

### void cb\_bus\_event\_underflow (void)

バッファアンダーフロー発生通知。入力エンドポイントにて`NAK`状態が継続すると生じる。つまり現在まだ解消していない`NAK`状態なのに更に`NAK`になろうとした、ということである。

### void cb\_bus\_event\_overflow (void)

バッファオーバーフロー発生通知。出力エンドポイントにて`NAK`状態が継続すると生じる。つまり現在まだ解消していない`NAK`状態なのに更に`NAK`になろうとした、ということである。

### void cb\_bus\_event\_start (void)

通信開始状態通知。アプリケーションが USB-CDC通信路を使用可能な状態になると生じる。

### void cb\_bus\_event\_stop (void)

通信停止状態通知。アプリケーションが USB-CDC通信路を使用不可の状態になると生じる。

### bool cb\_bus\_check (void)

VBUS状態取得要求。VBUS電圧が規定範囲内なら true を返却すべきである。これが false であれば、`read()`は常に -1、`write()` は常に 0を返して、失敗するだろう。既定では VBUS状態確認機能を持たないので、常に true を返す weak 関数で代替されている。

### void cb\_cdc\_set\_lineencoding (LineEncoding\_t* \_lineencoding)

LineEncoding変更要求。ホストから送られた `LineEncoding_t` 構造体へのポインタが渡される。この構造体のメンバーは以下ように読み出せる。

```cpp
void cb_cdc_set_lineencoding (LineEncoding_t* _lineencoding) {
  uint32_t baudrate   = _lineencoding->dwDTERate;   // 9600UL、115200UL など
  uint8_t  formatt    = _lineencoding->bCharFormat; // StopBits_1、StopBits_2
  uint8_t  parity     = _lineencoding->bParityType; // Parity_None、Parity_Even など
  uint8_t  databits   = _lineencoding->bDataBits;   // 5、7、8、9、16 など
}
```

Windowsでも macosでも、このイベントは連続して複数回（一般に4回以上）発生する。それらは連続して同じ値であることも、最後の1回だけが異なることもある。したがってユーザーアプリケーション側には、重複した要求を省く実装が必要になるかもしれない。

### void cb\_cdc\_set\_linestate (LineState\_t* \_linestate)

LineState変更要求。ホストから送られた `LineState_t` 構造体へのポインタが渡される。この構造体のメンバーは以下のように読み出せる。

```cpp
void cb_cdc_set_linestate (LineState_t* _linestate) {
  bool dtr = _linestate->bStateDTR;   // DTR出力状態を変更ずべき 0=HIGH、1=LOW
  bool rts = _linestate->bStateRTS;   // RTS出力状態を変更ずべき 0=HIGH、1=LOW
}
```

### void cb\_cdc\_set\_sendbreak (uint16\_t \_sendbreak)

ブレーク状態変更要求。ホストから送られたブレーク信号継続時間（ミリ単位）が渡される。ただし 0xFFFF（65535）は次のブレーク状態解除要求があるまで、継続しなければならない。他はアイドル信号状態に戻すまでの時間を指定する。

- ここで言う BREAK とは、物性的には（転送先の）UART-TxD 出力を`LOW`状態で維持すべきことを示す。

### void cb\_cdc\_clear\_sendbreak (void)

ブレーク状態解除要求。直ちにブレーク信号状態を解除して、アイドル信号状態に復するべき。

- ここで言う IDOL とは、物性的には（転送先の）UART-TxD 出力を`HIGH`またはオープンドレイン解放状態にすべきことを示す。
