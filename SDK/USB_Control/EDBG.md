# EDBG-based Protocol 概略

UPDI4AVR や euboot で対応している CMSIS-DAP／EDBGプロトコルの概略。
おおむね AVRDUDE から発行されるコマンドに絞って実装されている。
非対応のコマンドに対しては適時 OK か FAILED を返すが、応答しなくなることはない。

一方で FWが古い JTAGICE3や mEDBGでは非対応コマンドで応答に詰まることが多く、注意を要する。
そうなると電源を入れ直すまで回復しない。

なお最終目的の制御コマンドまでは、何段ものプロトコル様式で包まれ、それぞれの段階でマルチバイト値のエンディアン型（LSB／MSB先行）が異なる。

## CMSIS-DAP

CMSIS-DAP規約コマンドのいくつかは、多くの EDBGボードで応答が得られる。

| Req | 2nd | 3rd | Request                                     |
| --- | --- | --- | ------------------------------------------- |
| $00 | ↓   | -   | DAP_Info                                    |
|     | $01 | -   | Get the Vendor Name (string)                |
|     | $02 | -   | Get the Product Name (string)               |
|     | $03 | -   | Get the Serial Number (string)              |
|     | $04 | -   | Get the CMSIS-DAP Protocol Version (string) |
|     | $05 | -   | Get the Target Device Vendor (string)       |
|     | $06 | -   | Get the Target Device Name (string)         |
|     | $07 | -   | Get the Target Board Vendor (string)        |
|     | $08 | -   | Get the Target Board Name (string)          |
|     | $09 | -   | Get the Product Firmware Version (string)   |
|     | $FF | -   | Get the Maximum Packet Size (short)         |
| $01 | ↓   | ↓   | DAP_HostStatus                              |
|     | $00 | ↓   | Connect LED                                 |
|     | $01 | ↓   | Running LED                                 |
|     |     | $00 | LED OFF                                     |
|     |     | $01 | LED ON                                      |
| $02 | ↓   | -   | DAP_Connect                                 |
|     | $00 | -   | Default mode                                |
|     | $01 | -   | SWD mode                                    |
|     | $02 | -   | JTAG mode                                   |
| $03 | -   | -   | DAP_Disconnect                              |

| Res | 2nd | Description / Value |
| --- | --- | ------------------- |
| $00 | $01 | BYTE                |
|     | $02 | SHORT (LSB先行)     |
|     | $NN | String (NN byte)    |
| $0x | $00 | OK                  |
|     | $FF | FAILED              |

### DAP_Info

$00 の 2バイト目の $01..$09 はそれに対応する ASCII 文字列が取得できる。
未設定（空文字列）なら Len==$00 が返る。

2バイト目が $FF は CMSIS-DAP パケットサイズを取得する。
望まれる期待値は 0x0040 か 0x0200。（LSB先行）

```
> 00 FF         // Get maximum Packet Size
< 00 02 40 00   // Result (short) 0x0040
```

問題は、HID通信型（CMSIS-DAP v1.x準拠）の場合、このコマンドを発行するには "固定パケットサイズ" を事前に知っていなければ利用できないことだ。
詰まるところ HID通信用の "固定パケットサイズ" を知るには、面倒でも USB記述子を調べるのが正しい。

> hidapiだけでは USB記述子を読めないため libusbも併用しなければならない。
一方で libusbだけでは HID用エンドポイントに直接アクセスできない（ふつうOSで握られている）ので、簡潔な実装を作りにくい。
hidapi だけで完結するには、通信対象の VID:PID（および Serial Number）を決め打ちで指定するしかない。

### DAP_HostStatus

$01 は対応しているボードであれば LED のオン／オフを任意に制御できる。
要求の 2バイト目で、接続中と走行中いずれかの LED 状態を指定する。
視覚的に "Lチカ" ができるので、接続試験に便利。

```
> 01 00 01      // Set Connect LED ON
< 01 00         // OK
```

### DAP_Connect / DAP_Disconnect

$02 は物理層の接続モードを変更する。EDBGプロトコル使用時はモード0を指定。
他のモードは ARM デバイス制御用。
通常は EDBG制御開始前に、このコマンドを発行する。

mEDBG／TPI等の幾つかの古い実装では使用されていない。

```
> 02 00         // Open Connect Default mode
< 02 00         // OK
```

$03 は物理槽の接続切断を指令する。通常は制御アプリケーションの終了／切断前に発行される。

```
> 03            // Close Disconnect
< 03 00         // OK
```

### AVR_CMD

ハンドシェイクによる EDBGペイロード送信。フラグメントは2個のニブル、サイズは MSB先行のワード値。
フラグメントの上下ニブルが同値なら最後の分割ペイロードと解釈され、応答に 0x01 が返される。
分割は通常、パケットサイズ内で最大化するので 60または 508バイト粒度となる。

> フラグメント $00 は使用しないので、最大分割数は 15 である。

| Req | Fragment | Size         | Payload |
| --- | -------- | ------------ | ------- |
| $80 | BYTE(1)  | SHORT(2) MSB | N byte  |

| Res | Result | Description |
| --- | ------ | ----------- |
| $80 | $00    | Success     |
|     | $01    | Complete    |

```
// 例えば 100バイトのペイロードを送る場合

> 80 12 00 3C <最初の60バイト>
< 80 00
> 80 22 00 28 <残りの40バイト>
< 80 01
```

### AVR_RSP

ハンドシェイクによる EDBGペイロード受信。ペイロード分割規則は AVR_CMD と同じ。
ポーリングであるため ボード側で準備ができていない場合は フラグメント項に 0x00 が返されるか、あるいは USB層で NAK が返されるので、単に再要求することになる。

| Dir | CMD |
| --- | --- |
| Req | $81 |

| Dir | CMD | Result | Description |
| --- | --- | ------ | ----------- |
| Res | $81 | $00    | No Data     |
|     |     | $NM    | Fragment    |

```
// 例えば 80バイトのペイロードを得る場合

> 81          （AVR_RSP要求）
< 81 00       （装置からの返却なし）
> 81          （ポーリング）
< 81 12 00 3C <最初の60バイト>
> 81
< 81 22 00 14 <残りの20バイト>
```

> NAK実装型では OSドライバー層で応答の ブロッキング／ノンブロッキング／タイムアウトが自動処理されるため、アプリケーションでポーリングを実装する必要はなく、USBバス占有率も低い。通信速度効率が低下するソフトウェアポーリング型の装置実装は、現在では稀有である。

## EDBG Header

常に AVR_CMD（送信）と AVR_RSP（受信）で 1組となる。
要求は 5バイト、応答は 4バイトのヘッダを持つ。
応答は要求から PV項を抜いた形式になり、それ以外の冒頭 4バイトは常に送受信で同じ値に一致させなければならない。

> この SOF で始まるペイロードを、JTAG3様式という。

```
| 0   | 1  | 2,3      | 4     | 5...    |
> SOF | PV | Sequence | Scope | Payload |

| 0   | 1,2      | 3     | 4...    |
< SOF | Sequence | Scope | Payload |
```

- SOF - Start of Frame - 常に 0x0E。
- PV - Protocol version - 常に 0x00。
- Seq - Sequence ID - 要求発行毎の通番。short値。要求／応答で常に一致させる。
- Scope - Protocol handler ID - ペイロードのデータ様式を示すID。要求／応答で常に一致させる。

| Scp | Name         | Compatibility | Description                                                  |
| --- | ------------ | ------------- | ------------------------------------------------------------ |
| $00 | DISCOVERY    | -             | 支援される機能セットを検出するための機能                     |
| $01 | HOUSEKEEPING | -             | 管理・保守（HK）機能                                         |
| $11 | AVRISP       | AVRISPmkII    | SPI実装ベースの AVRISP 様式プログラミング                    |
| $12 | AVR8GENERIC  | JTAGICE3      | debugWIRE/JTAG/PDI/UPDI実装ベースの JTAG3 様式プログラミング |
| $13 | AVR32GENERIC | JTAGICE3      | AVR32実装ベースの JTAG/aWire 様式プログラミング              |
| $14 | TPI          | STK600        | TPI実装ベースの STK600-XPRG 様式プログラミング               |
| $20 | EDBG_CTRL    | -             | EDBG の制御および設定                                        |

- Seq値は要求時の値を応答時に複写して返せば良いだけなので、このヘッダの MSB／LSBは意識しなくても良い。（普通はLSB先行）

### EDBG_DISCOVERY

詳細不明。MPLAB の挙動からすると mEDBG／nEDBGボードの場合なら、制御対象装置の 型名等の様々な情報が得られるはずである。

### EDBG_CTRL - Scope $20

この形式の要求では 5バイトのヘッダがあり、2バイト目は常に 0x00（予約値：Sectionの上位バイト用？）となる。
応答は常に2バイト以上で、2バイト目にサブ値が示される。
Length==0 が自明の要求は Index項以降を省略可能なようだ。

```
| 0   | 1     | 2       | 3     | 4      | 5... |
> Req | Dummy | Section | Index | Length | Data |

| 0   | 1   | 2... |
< Res | Sub | Data |
```

| Scp | Req | Sec | Idx | Len | Dat | Name              |
| --- | --- | --- | --- | --- | --- | ----------------- |
| $20 | $01 | ↓   | ↓   | ↓   | ↓   | SET_PARAMETER     |
|     |     | $00 | ↓   | ↓   | ↓   | SET_CTXT_CONFIG   |
|     |     |     | $10 | $01 | ↓   | SET_TARGET_POWER  |
|     |     |     |     |     | $00 | POWER_OFF         |
|     |     |     |     |     | $01 | POWER_ON          |
|     | $02 | ↓   | ↓   | -   | -   | GET_PARAMETER     |
|     |     | $00 | ↓   | -   | -   | GET_CTXT_CONFIG   |
|     |     |     | $10 | -   | -   | GET_TARGET_POWER  |
|     |     | $17 | $20 | *   | *   | REG_SUFFER_OFFSET |

| Res | Sub | Name       | Data | Description     |
| --- | --- | ---------- | ---- | --------------- |
| $00 | $00 | RSP_OK     | -    | 成功            |
| $84 | Len | RSP_DATA   | *    | 取得 (Len byte) |
| $A0 | Err | RSP_FAILED | -    | 失敗            |

RSP_FAILED の場合、Sub項に以下のサブエラー値が返る場合がある。

| SubErr | Name                 |
| ------ | -------------------- |
| $10    | FAIL_DEBUGWIRE       |
| $1B    | FAIL_PDI             |
| $20    | FAIL_NO_ANSWER       |
| $22    | FAIL_NO_TARGET_POWER |
| $32    | FAIL_WRONG_MODE      |
| $34    | FAIL_UNSUPP_MEMORY   |
| $35    | FAIL_WRONG_LENGTH    |
| $43    | FAIL_CRC_FAILURE     |
| $44    | FAIL_OCD_LOCKED      |
| $91    | FAIL_NOT_UNDERSTOOD  |

> FAIL_PDI は単線通信衝突（コリジョン）の意味で、ARCH==UPDI でも同様に使われる。

#### EDBG_CTRL - TARGET_POWER

EDBGボード物理制御指定。Section でコンテキスト番号、Index で開始指標番号を指定する。
既知の用途は mEDBG／nEDBGボードでの "対象装置電源制御" だけである。

> JTAGICE／ATMELICE 等には外向きの電源供給回路がないので、対応していない。

```
  DAP__ _____ EDBG_ _____ __ CTRL__________ DATA
> 80 11 00 0B 0E 00 XX XX 20 01 00 00 10 01 01

  DAP__ _____ EDBG____ __ CTRL_
< 81 11 00 06 0E XX XX 20 00 00
```

情報取得は GET_PARAMETER で行える。

| Res | Len | Data | Description |
| --- | --- | ---- | ----------- |
| $84 | ↓   | ↓    | RSP_DATA    |
|     | $01 | $00  | POWER_OFF   |
|     |     | $01  | POWER_ON    |

```
  DAP__ _____ EDBG_ _____ __ CTRL_______
> 80 11 00 09 0E 00 XX XX 20 02 00 00 10

  DAP__ _____ EDBG____ __ CTRL_ DATA
< 81 11 00 07 0E XX XX 20 84 01 01
```

### EDBG_CTRL - REG_SUFFER

mEDBG／Xplained系実装に存在。
LOCK値や SYSCFG0値に "安全マスクビット"を適用するかどうかを指定する。
設定値は不揮発メモリに保存される。
既定では安全側に振られているため、該当フューズの書き換えが制限される。

### EDBG_HK - Scope $01

ペイロードは JTAG3 様式。

| Scope | Req | Section | Index | Length | Name              | Description         |
| ----- | --- | ------- | ----- | ------ | ----------------- | ------------------- |
| $01   | $01 | ↓       | ↓     | ↓      | SET_PARAMETER     |                     |
|       |     | $01     | ↓     | ↓      | SET_CTXT_PHYSICAL |                     |
|       |     |         | $20   | $02    | SET_VADJUST       | 装置電圧変更        |
|       | $02 | ↓       | ↓     | ↓      | GET_PARAMETER     |                     |
|       |     | $00     | ↓     | ↓      | GET_CTXT_CONFIG   |                     |
|       |     |         | $00   | $01    | HW_VER            | 物理版番号          |
|       |     |         | $01   | $01    | FW_MAJOR          | 論理主番号          |
|       |     |         | $02   | $01    | FW_MINOR          | 論理副番号          |
|       |     |         | $03   | $01    | FW_REL(L)         | 改訂番号 下位バイト |
|       |     |         | $04   | $01    | FW_REL(H)         | 改訂番号 上位バイト |
|       |     | $01     | ↓     | ↓      | GET_CTXT_PHYSICAL |                     |
|       |     |         | $00   | $02    | GET_VTARGET       | 装置電圧取得        |
|       |     |         | $20   | $02    | GET_VADJUST       | 装置電圧変更        |
|       | $10 | $00     | -     | -      | SIGN_ON           |                     |
|       | $11 | $00     | -     | -      | SIGN_OFF          |                     |

### EDBG_HK - CTXT_CONFIG

EDBG装置の FW版番号読み出し。Length:1 での個別取得と、Length>1 での一括取得ができる。取得のみ可能。

```
  DAP__ _____ EDBG_ _____ __ HK____________
> 80 11 00 0A 0E 00 XX XX 01 02 00 00 00 05

  DAP__ _____ EDBG____ __ HK___ DATA__________
< 81 11 00 0B 0E XX XX 20 84 05 01 02 03 04 05
```

> Index>=5 は装置依存。（その他の ROM情報が取れる場合がある）

### EDBG_HK - CTXT_PHYSICAL

EDBG装置の センサー値読み出し。Length==1 での個別取得と、Length>1 での一括取得ができる。

VTARGET（Index:$00）は、LSB=1mV単位 での VTG端子電圧計測値。LSB先行 short値。取得のみ可能。

VADJUST（Index:$20）は、LSB=1mV単位 での VTG端子電圧変更値。LSB先行 short値。取得／設定が可能。
当然だが 可変電圧出力装置を有する対応ボードでのみ可能。制御可能範囲外は一般に拒否。OFF操作は EDBG_CTRL で行う。

### EDBG_HK - SIGN_ON

これは他と機能が重複するためか、あまり使われていない。
要求時は Section項までが認識され、以降は無視される。
本来なら EDBG_HK に SET群を発行する前に行うことを意識しているらしい。（GETは無制限だが、SETは制約されるべきという意味で）

```
  DAP_____ __ EDBG_ _____ __ HK______
> 80 11 00 08 0E 00 XX XX 01 10 00 00

  DAP_____ __ EDBG____ __ HK___
< 81 11 00 06 0E XX XX 20 00 00
```

### EDBG_HK - SIGN_OFF

これは多くの場合、DAP_Disconnect の前に発行される。
要求時は Section項までが認識され、以降は無視される。

```
  DAP__ _____ EDBG_ _____ __ HK______
> 80 11 00 08 0E 00 XX XX 01 11 00 00

  DAP__ _____ EDBG____ __ HK___
< 81 11 00 06 0E XX XX 20 00 00
```

## EDBG_AVR8 (GENERIC) - Scope $12

AVR8X 系列用の JTAGICE3 互換制御層コンテナ。
基本のペイロード様式は EDBG_CTRL と同じ。
debugWIRE／JTAG／PDI／UPDI共通で使われ、SET_ARCH 指定で対応するブランチを切り替える。

| Scp | Req | Sec | Idx | Len | Name                |
| --- | --- | --- | --- | --- | ------------------- |
| $12 | $01 | $00 | ↓   | ↓   | SET_CTXT_CONFIG     |
|     |     |     | $00 | $01 | - SET_ARCH            |
|     |     |     | $01 | $01 | - SET_SESS_PURPOSE    |
|     |     | $01 | ↓   | ↓   | SET_CTXT_PHYSICAL   |
|     |     |     | $00 | $01 | - SET_CONNECTION      |
|     |     |     | $31 | $02 | - SET_CLK_XMEGA_PDI   |
|     |     | $02 | $00 | *   | SET_CTXT_DEVICE     |
|     |     | $03 | ↓   | ↓   | SET_CTXT_OPTIONS    |
|     |     |     | $06 | $01 | - HV_UPDI_ENABLE      |
|     |     |     | $07 | $01 | - CHIP_ERASE_TO_ENTER |
|     |     | $04 | *   | *   | SET_CTXT_SESSION    |
|     | $02 | ↓   | ↓   | ↓   | GET_PARAMETER       |
|     |     |     |     |     | (SET群と同じ)       |
|     | $10 | $00 | -   | -   | SIGN_ON             |
|     | $11 | $00 | -   | -   | SIGN_OFF            |
|     | $12 | ?   | ?   | ?   | GET_ID              |
|     | $13 | ?   | ?   | ?   | START_DW_DEBUG      |

### EDBG_AVR8_SET_ARCH

物理通信層切り替え。設定値は記憶しておき、以降他の設定に変更されるまではそのブランチハンドラを使用する。
対象ARCH により GENERIC 以外の ペイロード様式が変化するため重要。

| ARCH | Description |
| ---- | ----------- |
| $01  | debugWIRE   |
| $02  | ISP         |
| $03  | PDI (XMEGA) |
| $05  | UPDI        |

- 0値は未設定を表す。その他の未定義値は予約または廃止済。
- debugWIRE は暗黙のうちに HV制御を伴う。
- ISP は決して HV制御を伴わない。
- PDI 対象装置は VDD=3V3 専用かつ決して HV制御を伴わない。
- UPDI は HV制御の可否を別コマンドで設定する。

```
  DAP__ _____ EDBG_ _____ __ AVR8____ __ DATA
> 80 11 00 08 0E 00 XX XX 12 01 00 00 01 05

  DAP__ _____ EDBG____ __ AVR8_
< 81 11 00 06 0E XX XX 12 00 00
```

> ARCH==ISP選択は Scope=0x11:AVRISP ハンドラと同じ用途／プロトコルだが、MCUが属する系統や JTAG対応の有無によって使い分けられるようだ。

### EDBG_AVR8 - SESS_PURPOSE

セッション用途を選択する。
対応していなくても指定値は記憶しておく必要がある。
（0を返却すると、それ以外の指定値が発行される）

| SESS | Description |
| ---- | ----------- |
| $01  | PROGRAMMING |
| $02  | DEBUGGING   |

### EDBG_AVR8 - CONNECTION

対象装置接続先を選択する。
機能的には SET_ARCH 選択と重複するが、対応していなくても指定値は記憶しておく必要がある。
（0を返却すると、それ以外の指定値が発行される）

| CONN | Description |
| ---- | ----------- |
| $01  | ISP         |
| $04  | JTAG        |
| $05  | debugWIRE   |
| $06  | PDI         |
| $08  | UPDI        |

- 0値は未設定を表す。その他の未定義値は予約または廃止済。

### EDBG_AVR8 - CLK_XMEGA_PDI

ARCH==PDI／UPDI の場合、1 kHz 粒度の short値（LSB先行）で、対象装置通信速度が指定／取得される。

### EDBG_AVR8 - HV_UPDI_ENABLE

ARCH==UPDI での、対象装置接続開始時の 暗黙の HV制御方法 が指定される。
これは必然的に SET_TARGET_POWER_OFF が可能な実装でのみ意味を持つ。

> ほとんどの書込実装では対応していないので、ホストアプリケーションでも対応していないのが普通。
> また 2種類ある HV制御のどちらを使うかは、このコマンドでは指定されない。
その情報は SET_CTXT_DEVICE 構造体内にある。
（SIBを読めれば判明するが、要HV制御状態では読めない）

### EDBG_AVR8 - CHIP_ERASE_TO_ENTER

対象装置の 施錠状態を解錠するためのチップ消去指令を、対象装置接続開始時に強制するかの有無を指定する。
"UPDI SIBを読む"、"USERROWを書く"、"チップ消去をする" 操作については解錠不要なので、それ以外の読み書き操作を行う場合に意味を持つ。

> ほとんどの書込実装では対応していないので、ホストアプリケーションでも対応していないのが普通。

### EDBG_AVR8 - SET_CTXT_DEVICE

対象装置の諸元を列挙した構造体を書込装置に設定する。
ARCH値によって構造体定義と分量が異なる。
マルチバイト値は LSB先行。
制御レジスタ番地やメモリセクション情報を含むため、PDI／UPDI対象装置では重要。
なお GET_CTXT_DEVICE で設定内容を読み戻せる保証はない。（既知の実装にはない）

> 施錠されていたり HV制御が必要な状態の 対象装置では、装置自体から識標型番等が読みだせないので 構造体内容が真に適切か否かを検証できないことに注意。

## EDBG_AVR8 (PDI or UPDI) - Arch $03 or $05

ARCH==PDI／UPDI ブランチのペイロード様式は共通。
コマンドによって 2バイト目以降の有無は異なる。
ふたつある dw項はいずれも 4バイトの LSB先行 ダブルワード（long）値である。
存在する場合の Data項先頭は、ワードアライメントされている。

```
| 0   | 1     | 2     | 3..6 | 7..10 | 11    | 12.. |
> Req | Dummy | bType | dw1  | dw2   | Dummy | Data |

| 0   | 1   | 2... |
< Res | Sub | Data |
```

| Scp | Req | Name           | bType  | dw1        | dw2      | Data    |
| --- | --- | -------------- | ------ | ---------- | -------- | ------- |
| $12 | $10 | SIGN_ON        | bExtra | -          | -        | -       |
|     | $11 | SIGN_OFF       | -      | -          | -        | -       |
|     | $15 | ENTER_PROGMODE | -      | -          | -        | -       |
|     | $16 | LEAVE_PROGMODE | -      | -          | -        | -       |
|     | $20 | ERASE_MEMORY   | bEType | dwPageAddr | -        | -       |
|     | $21 | READ_MEMORY    | bMType | dwAddr     | dwLength | -       |
|     | $23 | WRITE_MEMORY   | bMType | dwAddr     | dwLength | memData |

応答は少なくとも2バイトからなり、Data項先頭は ワードアライメントされている。

| Res | Sub | Name       | Data | Description |
| --- | --- | ---------- | ---- | ----------- |
| $00 | $00 | RSP_OK     | -    | 成功        |
| $84 | Len | RSP_DATA   | *    | 取得        |
| $A0 | Err | RSP_FAILED | -    | 失敗        |

bMTypeと bEType の指定値は以下の意味を持つが、実装依存で全てが使われているわけではない。

| bMType | Arch | RWE | Name         | Description                      |
| ------ | ---- | --- | ------------ | -------------------------------- |
| $20    | P,U  | RW  | SRAM         | 下記以外の一般データメモリ空間   |
| $22    | P,U  | RWE | EEPROM       | EEPROM 一般                      |
| $A0    | P,U  | RW  | SPM          | LPM/SPM 命令直接アクセス         |
| $B0    | P,U  | RWE | FLASH_PAGE   | Flash in programming mode        |
| $B1    | P    | RWE | EEPROM_PAGE  | EEPROM in programming mode       |
| $B2    | P,U  | RW  | FUSE_BITS    | Fuse bits in programming mode    |
| $B3    | P,U  | RW  | LOCK_BITS    | Lock bits in programming mode    |
| $B4    | P,U  | R   | SIGN_JTAG    | Signature in programming mode    |
| $B5    | P,U  | R   | OSCCAL_BYTE  | Osccal cells in programming mode |
| $C0    | P,U  | RWE | FLASH        | Xmega (APPCODE) flash            |
| $C1    | P    | RWE | BOOT_FLASH   | Xmega (BOOTCODE) flash           |
| $C4    | P,U  | RWE | EEPROM_XMEGA | Xmega EEPROM in debug mode       |
| $C5    | P,U  | RWE | USERSIG      | Xmega user signature             |
| $C6    | P,U  | R   | PRODSIG      | Xmega production signature       |
| $D3    | U    | R   | SIB          | AVR8X System Information Block   |

| bEType | Arch | Name              |
| ------ | ---- | ----------------- |
| $00    | P,U  | ERASE_CHIP        |
| $01    | P    | ERASE_APP         |
| $02    | P    | ERASE_BOOT        |
| $03    | P    | ERASE_EEPROM      |
| $04    | P    | ERASE_APP_PAGE    |
| $05    | P    | ERASE_BOOT_PAGE   |
| $06    | P    | ERASE_EEPROM_PAGE |
| $07    | P    | ERASE_USERSIG     |

- UPDIでの BOOTROWは、USERSIG（USERROW）空間のアドレス違いとして扱われる。
- UPDIでは APPCODEと BOOTCODEは、同一空間内のアドレス違いとして扱われる。
- UPDIには メモリ区分毎の個別消去が面倒なためか、チップ消去以外はふつう使用されない。

```
// READ_MEMORY - SIGN_JTAG [$21:$00:$B4:$00001100:$00000003]

  DAP__ _____ EDBG_ _____ __ AVR8_ Tp dwAddr_____ dwLength___
> 80 11 00 10 0E 00 XX XX 12 21 00 B4 00 11 00 00 03 00 00 00

  DAP__ _____ EDBG____ __ AVR8_ DATA____
< 81 11 00 09 0E XX XX 12 84 01 1E YY ZZ
```

### PDI or UPDI - SIGN_ON

SIGN_ON は、設定された ARCH値に応じた対象装置接続を開始する。
成否は RSP_DATA または RSP_FAILED で返却する。
__ARCH値によって実際の処理内容は異なる。__
必要な設定が終わっていなければ自ずから失敗するだろう。

> RSP_DATA の Len項は $00 が許される。そうでなければ EDBG装置の識別文字列を Data項に返却する。

省略可能な実装依存オプションとして、失敗時の再試行に伴って増分される bExtra値が渡されるかもしれない。
（つまりこのコマンドについては、リトライがありうる）

> UPDI対象装置の場合、SIGN_ON 時点で SIB だけが取得可能になり、施錠装置への チップ消去と USERROW 書き込みも可能になるのが本来の（MPLAB的な）仕様だと思われる。
ところが AVRDUDE ではどういう理由でかそれ以前に（ENTER_PROGMODE未発行の段階で）REVID を取得しようとし、かつそれが大抵は成功してしまうため、それ以前の DAP_Connect から SET_CTXT_DEVICE までの間で SIGN_ON＋ENTER_PROGMODE 相当が実行完了済みであることが推測される。
なので EDBG_AVR8_SIGN_ON（とENTER_PROGMODE）の実態はそれまでの設定操作が正常だったか否かの確認以上の意味を持たないようだ。

### PDI or UPDI - ENTER_PROGMODE

SIGN_ON の後には ENTER_PROGMODE が発行される。
成否は RSP_OK または RSP_FAILED で返却する。
これは対象装置に メモリアクセス権限を求める 認証を要求する。

> しかし実際は前述のように、既に完了しているはずの実行結果の成否を求めているだけのようだ。

### PDI or UPDI - LEAVE_PROGMODE

LEAVE_PROGMODE は ENTER_PROGMODE の効果を取り消すために、SIGN_OFF の前に発行される。
成否は RSP_OK または RSP_FAILED で返却する。

### PDI or UPDI - SIGN_OFF

SIGN_OFF は、設定された ARCH値に応じた対象装置接続を終了する。
成否は RSP_OK または RSP_FAILED で返却する。

### PDI or UPDI - ERASE_MEMORY

bEType で指定したメモリ空間を $FF で初期化する。
成否は RSP_OK または RSP_FAILED で返却する。

bEType==$00 は チップ消去と見做し、dwPageAddr は無視される。
そうでなければ bEType と dwPageAddr で指定された 1ページを初期化するが、実装依存である。

チップ消去は、ENTER_PROGMODE が失敗していても実行可能でなければならない。
これは施錠された対象装置の解錠処置に使用される。

### PDI or UPDI - WRITE_MEMORY

bMType で指定したメモリ空間に、dwAddr から dwLength長の Data を書き込む。
成否は RSP_OK または RSP_FAILED で返却する。
ENTER_PROGMODE に成功していなければ、常に失敗する。

対象装置が PDIの場合、dwAddr は bMType で指定したメモリ空間に対するオフセット値なので
SET_CTXT_DEVICE 構造体を参照しなければ実アドレスは定まらない。

対象装置が UPDIの場合、SIBを除く 正味のメモリ空間は（ハーバードアーキテクチャとしての）プログラム用とデータ用の
2種類しか区別がないフラットメモリ設計なので、dwAddr は実アドレス指定となる。

> dwAddr を 24bit値で評価したとき、MSBが 1であればプログラムアドレスである。
これはリンカースクリプトの section アドレス定義（ELFファイルに記録されている）とは異なることに注意。
ただし SIBで確認できる NVMCTRL版番号が 0の対象装置では、プログラムアドレスも常にデータアドレス空間で指定される。

- プログラムメモリ空間は ワード粒度かつ ページサイズ単位で書かなかればならない。
- USERSIG は 1回で全領域を書かなければ、その結果は保証されない。
- BOOTROW は USERSIGと同じ bMTypeで、領域開始アドレスが異なる。
- EEPROM は バイト粒度または ページサイズ単位のいずれでも書けるが、後者のが当然高速である。前者では HID通信の制約により 500 byte/s でしか読み書きできない。
- AVRDUDE は既知の不具合によりページサイズ未定義の SRAM領域に対しバイトアクセスを強制してしまうため、非常に低速。（あまり使われないので改善保留状態）

### PDI or UPDI - READ_MEMORY

bMType で指定したメモリ空間の dwAddr から dwLength長の Data を読んで返却する。
成否は RSP_DATA または RSP_FAILED で返却する。
ENTER_PROGMODE に成功していなければ、一部の領域を除き常に失敗する。

RSP_DATA の応答は他と異なり、その Len項は常に 1（あるいは無視）で、その後に dwLength長の Data が後続する。
JTAG3ペイロード内に Data長を示すフィールドは存在しない。
（実行長は EDBGヘッダのフラグメント情報から求まる）

- UPDI装置の SIBは、UPDI管理空間にあるため ENTER_PROGMODEの成否と無関係に読めなければならない。

## EDBG_AVR8 (ISP) - Arch $02

ARCH==ISP ブランチのペイロード様式は、AVRISPmkII 互換で、そのコンテナになっている。
このためホストアプリケーションから送られてくる Data項の実態は SPI命令群であり、対象装置の型番毎に異なる。
自ずから SET_CTXT_DEVICE は使用されない。
マルチバイト値は MSB先行である。

```
| 0   | 1... |
> Req | Data |

| 0   | 1   | 2... |
< Res | $00 | Data |
```

| Scp | Req | Name           | 1st Data  | 2nd... |
| --- | --- | -------------- | --------- | ------ |
| $12 | $06 | LOAD_ADDRESS   | dwAddress | -      |
|     | $10 | ENTER_PROGMODE | SPI       | -      |
|     | $11 | LEAVE_PROGMODE | -         | -      |
|     | $12 | CHIP_ERASE     | SPI       | -      |
|     | $13 | PROGRAM_FLASH  | wLength   | SPI    |
|     | $14 | READ_FLASH     | wLength   | SPI    |
|     | $15 | PROGRAM_EEPROM | wLength   | SPI    |
|     | $16 | READ_EEPROM    | wLength   | SPI    |
|     | $17 | PROGRAM_FUSE   | SPI       | -      |
|     | $18 | READ_FUSE      | bLength   | SPI    |
|     | $19 | PROGRAM_LOCK   | SPI       | -      |
|     | $1A | READ_LOCK      | bLength   | SPI    |
|     | $1B | READ_SIGNATURE | bLength   | SPI    |
|     | $1C | READ_OSCCAL    | bLength   | SPI    |
|     | $1D | SET_SCK        | wValue    | -      |
|     | $1E | GET_SCK        | -         | -      |

応答は少なくとも 2バイトで、2バイト目には $00 が置かれる。
存在する場合の Data項先頭は、ワードアライメントされている。

| Res | Name        | Description  |
| --- | ----------- | ------------ |
| $00 | RSP_OK      | 成功         |
| $80 | RSP_TOUT    | タイムアウト |
| $C0 | RSP_FAILED  | 失敗         |
| $C9 | RSP_UNKNOWN | 非対応命令   |

> AVRISPmkII での（非公式な）TPI／UPDI対応拡張命令群は、EDBG-based の仕様には含まれておらず、使用できない。

### ISP - LOAD_ADDRESS

多くの SPI命令群は 16 bit アドレス範囲しか扱えないため、それを超えるアドレスを持つ対象装置に対しては、先頭オフセットを指定するためにこのコマンドが発行される。

> 初期の AVRISP様式コマンドにはない拡張命令。

### ISP - SET_SCK / GET_SCK

これらのコマンドは、対象装置との SPI通信速度を指定／取得する。
指定値は 1000 bps 単位の逆数を wValue（short）化し、かつ他と異なり LSB先行で表現する。

GET_SCK の応答フォーマットも他と異なり、通常の Response を伴わず、LSB先行の wValue値 を直接返却する。

> 原典の AVRISP様式コマンドにはない拡張命令。この部分は STK500 由来の様式と思われる。

### ISP - ENTER_PROGMODE

このコマンドに失敗（RSP_FAILED）を返すと、ホストアプリケーションはフォールバックとして START_DW_DEBUG（つまり HV制御開始）を発行するだろう。

- debugWIRE コマンドは SPIコマンド群と似ているが互換性がなく、別物。物理的にも配線数が（CPU_CLK供給用で）1本多い。
- debugWIRE ではなく ATmega328 のような HVPP を実装した対象装置に対するフォールバックはない。これは物理配線が異なり互換性もないため。
- EDBG対応装置での HVPP 対応（Scope）は未定義で、公的にはサポートされていない。論理的には TPI同様 STK500/600 コマンド群をコンテナ化すれば可能なので、実装依存拡張の余地はある。

## EDBG_AVRTPI - Scope $14

この Scope の実態は STK600-XPRG プロトコルコンテナ。
コマンド内容は PDI／UPDI 同様のメモリアドレス指定方式だが、マルチバイト値が MSB先行なので、JTAG3様式の AVR8GENERIC とは 異なる。
SET_CTXT_DEVICE 構造体は与えられない。

応答は他と異なり、1バイト目が（Reqを複写した？）予約値、2バイト目が応答値となる。

```
| 0   | 1... |
> Req | Data |

| 0     | 1   | 2... |
< Dummy | Res | Data |
```

| Scp | Req | Name           | bType  | dwValue     | wValue  | Data    |
| --- | --- | -------------- | ------ | ----------- | ------- | ------- |
| $14 | $01 | ENTER_PROGMODE | bExtra | -           | -       | -       |
|     | $02 | LEAVE_PROGMODE | -      | -           | -       | -       |
|     | $03 | CMD_ERASE      | bEType | dwAddr      | -       | -       |
|     | $04 | WRITE_MEM      | bMType | dwAddr      | wLength | memData |
|     | $05 | READ_MEM       | bMType | dwAddr      | wLength | -       |
|     | $06 | CMD_CRC        | bMType | dwAddr      | -       | -       |
|     | $07 | SET_PARAM      | bType  | bValue      | -       | -       |
|     |     |                | $03    | NVMCMD_ADDR | -       | -       |
|     |     |                | $04    | NVMCSR_ADDR | -       | -       |

> dwAddr は 32 bit幅が用意されているが、実際は下位 16 bitしか利用されない。

| bMType | Name                         |
| ------ | ---------------------------- |
| $01    | MEM_TYPE_APP                 |
| $02    | MEM_TYPE_BOOT                |
| $03    | MEM_TYPE_EEPROM              |
| $04    | MEM_TYPE_FUSE                |
| $05    | MEM_TYPE_LOCKBITS            |
| $06    | MEM_TYPE_USERSIG             |
| $07    | MEM_TYPE_FACTORY_CALIBRATION |

> 定義だけはあるが 既発売の対象装置（全8種）に EEPROM や USERSIG が実装された品種は存在しない。

| bEType | Name              |
| ------ | ----------------- |
| $01    | ERASE_CHIP        |
| $02    | ERASE_APP         |
| $03    | ERASE_BOOT        |
| $04    | ERASE_EEPROM      |
| $05    | ERASE_APP_PAGE    |
| $06    | ERASE_BOOT_PAGE   |
| $07    | ERASE_EEPROM_PAGE |
| $08    | ERASE_USERSIG     |
| $09    | ERASE_CONFIG      |

> 定義だけはあるが $01 以外は実質機能せず、利用されていない。

| Res | Name            | Description    |
| --- | --------------- | -------------- |
| $00 | RSP_OK          | 成功           |
| $01 | RSP_FAILED      | 失敗           |
| $02 | COLLISION       | 単線通信衝突   |
| $03 | TIMEOUT         | タイムアウト   |
| $04 | ILLEGAL_PARAM   | 引数不正       |
| $10 | UNKNOWN_COMMAND | 未知のコマンド |

### AVRTPI - ENTER_PROGMODE

他の Scope と異なり GENERIC_SIGN_ON 発行がなく、これが単体で発行されることがほとんど。
その一方で GENERIC_SIGN_OFF は LEAVE_PROGMODE の後に発行されるので対称性がない。

### AVRTPI - CMD_CRC

詳細不明。現在は廃止されているらしい。

### AVRTPI - SET_PARAM

少なくとも 2種類の制御レジスタ設定が確認されている。いずれも 1バイト長。

> TPI制御仕様で文書化されているのは EDBG-based が唯一で、それは STK600由来のサブセットであるが、肝心の STK600仕様書は TPI対応以前に更新停止している。
このため該当期間内に NRNDとなった ATtiny20/40 固有の制御情報についてはまったく言及された文書がない。
この 2品種は Flash書換が 2または 4ワード粒度で行う特殊仕様であるため、結果として不足する情報を書込器 FW自身で判断／対応しなければならない。

## EDBG_AVRISP - Scope $11

EDBG_AVR8(ISP) とは Scopeが異なり、SET_ARCH、SET_SESS_PURPOSE、SET_CONNECTION 不要である以外は完全に互換性がある。
どちらを使うべきかは EDBG装置の実装に依存する。
おそらく debugWIRE 非対応の対象品種は、こちらが本式とみられる。

## EDBG_AVR32 (GENERIC) - Scope $13

詳細不明。ほぼ（ARMとは非互換の）JTAG ラッパーであると思われる。

## 関連リンク

- [CMSIS-DAP Protocol / EDBG-based Protocol](CMSIS-DAP)
- [EDBG-based Tools Protocols](https://ww1.microchip.com/downloads/en/DeviceDoc/50002630A.pdf) (Microchip DS50002630A) / PDF
