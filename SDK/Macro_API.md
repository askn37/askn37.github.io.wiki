# Macro_API マクロリファレンス

## \<api/macro_api.h\>

- [place of folder](https://github.com/askn37/MacroMicroAPI_core/tree/main/api)

Macro/Micro API導入ヘッダ。
Arduino互換APIに準じた機能別名を提供し、
AVR-LIBCのうち多用する一部も一括して組み込む。
`ENABLE_MACRO_API`マクロが未定義なら、
あるいは`DISABLE_MACRO_API`マクロが定義済なら、
これらは有効化されない。

依存性：同時にインクルードされる

- `<avr/io.h>` `<avr/interrupt.h>` `<avr/pgmspace.h>` `<avr/sleep.h>`
`<util/atomic.h>` `<inttypes.h>` `<stdbool.h>` `<api/btools.h>`
`<api/delay_busywait.h>` `<api/macro_digital.h>` `<api/memspace.h>`
`<api/power.h>` `<variant.h>` `<variant_macro_digital.h>`

> `<avr/io.h>` `<variant.h>` はボード定義依存。\
> `<variant_macro_digital.h>` は __reduceAVR__ にてボード定義依存。

- `Macro_API`はマクロによって Arduino標準API の一部を模倣する。
これによって少なくとも`Blink.ino`はエラーなくビルドすることが出来る。
- `Macro_API`は`<Arduino.h>`によりインクルードされるため
`スケッチ.ino`では既定で（強制的に）組み込まれている。
この挙動を抑制するには事前に`ENABLE_MACRO_API`を
未定義（`#undef ENABLE_MACRO_API`）とするか、
`DISABLE_MACRO_API`を定義する。
- その他の`C言語.c` `C++言語.cpp`ファイル（場合によっては`アセンブラ.S`も）
についてはそうではない。明示的にインクルード文を書かなければ組み込まれない。

> [!TIP]
> Arduino IDE/CLI でビルドするなら`.c`や`.cpp`には`#include <api/macro_api.h>` を記述するだけで良い。\
> 素のGCCで利用する場合はコンパイルオプションに`-std=gnu11`または`-std=gnu++17`と、少なくとも追加インクルードパスに`variants/<mcu名>`が必要になる。

### 別名マクロ

以下の別名マクロは事前に`DISABLE_ALIAS_<大文字別名>`が定義されていると個別に無効化出来る。

| 別名                            | 原義                                 | DISABLE_ALIAS_*   |
| :------------------------------ | :----------------------------------- | :---------------- |
| bit_clear(str,bit)              | ((sfr) &= ~_BV(bit))                 | BIT_CLEAR         |
| bit_set(str,bit)                | ((sfr) \|= _BV(bit))                 | BIT_SET           |
| delay(_MS)                      | delay_millis(_MS)                    | DELAY             |
| delayMicroseconds(_US)          | delay_micros(_US)                    | DELAYMICROSECONDS |
| digitalRead(PIN)                | digitalReadMacro(PIN)                | DIGITALREAD       |
| digitalWrite(PIN,OUT)           | digitalWriteMacro(PIN,OUT)           | DIGITALWRITE      |
| interrupts()                    | __builtin_avr_sei()                  | INTERRUPTS        |
| map(_X,_IMIN,_IMAX,_OMIN,_OMAX) | map_long(_X,_IMIN,_IMAX,_OMIN,_OMAX) | MAP               |
| noInterrupts()                  | __builtin_avr_cli()                  | NOINTERRUPTS      |
| nop()                           | __builtin_avr_nop()                  | NOP               |
| nops(N)                         | __builtin_avr_nops()                 | NOPS              |
| openDrainWrite(PIN,OUT)         | openDrainWriteMacro(PIN,OUT)         | OPENDRAINWRITE    |
| pinMode(PIN,DIR)                | pinModeMacro(PIN,DIR)                | PINMODE           |
| swap(R)                         | __builtin_avr_swap(R)                | SWAP              |
| wdt_reset()                     | __builtin_avr_wdr()                  | WDT_RESET         |

> マクロなので他の同名関数は`namespace` `class`メンバーにも関係なく、こちらで上書きされることに注意。\
> この場合別名マクロを無効化しないと、意図しないコードが出力あるいはエラーになることだろう。

## \<api/memspace.h\>

- [place of folder](https://github.com/askn37/MacroMicroAPI_core/tree/main/api)

これはプログラムメモリ拡張属性等とそれを補うマクロ等を定義している。

### #define PACKED \_\_attribute\_\_((\_\_packed\_\_))

構造体宣言に付加してアライメントを詰める属性。

### #define USED \_\_attribute\_\_((\_\_used\_\_))

関数や `const` データに付加して、それが未使用でも（どこからも参照されていなくても）リンク時に最適化除去されるのを阻止する属性。

### #define WEAK \_\_attribute\_\_((\_\_weak\_\_))

`extern`された関数に付加して、リンク時に他での再実装（上書き）を許す属性。コールバック関数の既定エントリや、スタブ関数に利用する。

### #define NOINIT \_\_attribute\_\_((section (".noinit")))

### #define NIMEM \_\_attribute\_\_((section (".noinit")))

この属性を付加した SRAMデータ領域宣言は、スタートアップコードで初期化されないことを保証する。
暗黙のゼロ初期化もされない。
`NOINIT` と `NIMEM` は異名同義。

```c
char sram_store[128] NIMEM;
```

### #define RODATA \_\_attribute\_\_((\_\_progmem\_\_))

この属性を付加した データ領域宣言は、初期値を与えてフラッシュメモリ領域に配置される。必然的に`const`を併用する。
`<avr/pgmspace.h:>` で宣言されている同名マクロに同じ。
読込アクセス方法は`ROMEM`属性に同じ。
効能も`ROMEM`属性に同じだが、リンクプロセス時に最前方へ配置される。

```c
const char message[] RODATA = "Hello World!";
```

### #define ROMEM \_\_attribute\_\_((section (".progmem.nvm")))

この属性を付加した データ領域宣言は、初期値を与えてフラッシュメモリ領域に配置される。必然的に`const`を併用する。
読込アクセス方法は`PROGMEM`属性に同じ。
効能も`PROGMEM`属性に同じだが、リンクプロセス時に最後方へ配置される。

```c
const char message[] ROMEM = "Hello World!";
```

### #define NVMEM \_\_attribute__ ((section (".nvmem")))

この属性を付加した データ領域宣言は、__初期値を与えずに__ フラッシュメモリ領域に配置される。
最終出力HEX/binファイルには含まれない。
読込アクセス方法は`PROGMEM`属性に同じ。

```c
char storage[] NVMEM;
```

> 自己フラッシュメモリ書換領域を事前予約および型宣言するために使用する。\
> 当該機能を使用しない場合は単に無意味なスペースを費やすに過ぎない。

### #define CODEMEM \_\_attribute\_\_((section(".text")))

### #define DATAMEM \_\_attribute\_\_((section(".data")))

### #define PRODSIG \_\_attribute\_\_((section(".signature")))

### #define EEPROM  \_\_attribute\_\_((\_\_used\_\_,section(".eeprom")))

### #define USERSIG \_\_attribute\_\_((\_\_used\_\_,section(".user_signatures")))

### #define BOOTSIG \_\_attribute\_\_((\_\_used\_\_,section(".boot_signatures")))

これらの属性は、おもに構造体や `const` データが当該セクションに属することを宣言する。

### _MemoryBarrier()

`<avr/cpufunc.h>` にある同名マクロに同じ。`__asm__ __volatile__("":::"memory")` に等価。
コンパイラの最適化を一部制約し、命令の実行順序を守らせる働きをする。

```c
void my_function(void) {
  // 何らかの処理
  _MemoryBarrier(); /* この前後のコンパイラの並べ替え移動を阻止（可能なら） */
  // 以降の処理
}```

### #define PGM_ALIGN alignas(PROGMEM_PAGE_SIZE)

領域宣言に付加するとそれを（ボード選択に依存する）フラッシュメモリページ境界に合わせる。
`PROGMEM` `ROMEM` `NVMEM` と同時に使用できる。

> 当該オブジェクト先頭はページ境界となり、次のオブジェクトとの間には強制的にパディングが入る。
つまり該当フラッシュメモリページ内には、ただひとつのオブジェクトだけが配置される。

```c
char object1[33] PROGMEM PGM_ALIGN;
/* ここに隙間が空く */
char object2[33] PROGMEM PGM_ALIGN;
```

### #define PAGE_ALIGN(sect)

後続の指定セクションに属す領域宣言を（ボード選択に依存する）フラッシュメモリページ境界に合わせる。
セクション名は `".text"` `".progmem"` `".nvmem"` が有効。

> `PGM_ALIGN`との違いは直後のオブジェクトにだけ掛かるので、
領域宣言後方の境界整列に影響しない。
複数のオブジェクトを密に並べたい場合に使用する。

```c
PAGE_ALIGN(".progmem");
char object1[33] PROGMEM;
/* ここに隙間が空かない */
char object2[33] PROGMEM;
```

### #define \_\_DEPLOY(S)

多重参照されたマクロ内容を、マクロ名に変換する。変換後のマクロ名が未定義ならエラー。

```c
#define USE_NMI NMI_vector_num
ISR(_vector(__DEPLOY(USE_NMI))) {...} /* NMI_vector と解釈される */
```

### #define \_\_QUOTE(S)

引数をダブルクォート文字列に書き換える。

```c
IMPORT_BINFILE(".progmem", FooBin, __QUOTE(SKETCH_PATH) "/" "foo.bin");
```

### #define IMPORT_BINFILE(sect, sym, file)

指定のバイナリファイルを指定セクションに取り込んで、指定のシンボルを名付ける。
ファイルパスは絶対パス文字列でなければならない。
`<指定シンボル>`が先頭番地を、`<指定シンボル>_end`が終了番地を示す。
いずれも`extern`と任意の型指定を書くことで C/C++から参照可能になる。

> 動的にファイルを読み込むものではなく、リンカエディタで静的に結合されることに注意。

```c
IMPORT_BINFILE(".progmem", FooBin, __QUOTE(SKETCH_PATH) "/" "foo.bin");
extern const uint8_t FooBin[], FooBin_end[] PROGMEM;
const size_t _sizeof_FooBin = FooBin_end - FooBin; // ファイルサイズに一致
```

> [!TIP]
> Arduino IDE/CLIはビルド時にスケッチフォルダを一時作業フォルダにコピーするが、このときのファイル拡張子が限定されている。相対パスで指定できるのはそれらのファイルに限られるため、このマクロでは絶対パスを指定しなければ期待した動作を得られない。この制限を超えられるようマクロ`SKETCH_PATH`には元のスケッチフォルダの絶対パスが格納されている。

> 実際の使用例は[[Import_BinFileサンプル]](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Miscellaneous/Import_BinFile)を参照のこと。

### #define IMPORT_BINFILE_PART(sect, sym, file, ofs, siz)

指定のバイナリファイルを指定セクションに取り込んで、指定のシンボルを名付ける。
ファイルパスは絶対パス文字列でなければならない。
`ofs`でファイル先頭からの絶対位置、`siz`でそこからの取り込みバイト量を指定できる。
`<指定シンボル>`が先頭番地を、`<指定シンボル>_end`が終了番地を示す。
いずれも`extern`と任意の型指定を書くことで C/C++から参照可能になる。

> 動的にファイルを読み込むものではなく、リンカエディタで静的に結合されることに注意。

```c
IMPORT_BINFILE_PART(".data", FooBinDat, __QUOTE(SKETCH_PATH) "/" "foo.bin", 0x2c, 0x30);
extern const uint8_t FooBinDat[], FooBinDat_end[];
const size_t _sizeof_FooBinDat = (FooBinDat_end - FooBinDat); // これは'siz'指定値に同じ
```

> 実際の使用例は[[Import_BinFileサンプル]](https://github.com/askn37/MacroMicroAPI_lib/tree/main/examples/Miscellaneous/Import_BinFile)を参照のこと。

## \<api/delay_busywait.h\>

- [place of folder](https://github.com/askn37/MacroMicroAPI_core/tree/main/api)

計時器周辺機能を使わない busy-wait 遅延ループ。
故に割込禁止中でも動作するが、割込禁止でない場合は他の割込の影響を受ける。
時間精度はコンパイル時に決定される静的な F_CPU マクロ定数に依存する。

このヘッダが有効なら`ENABLE_DELAY_BUSYWAIT`マクロが1に定義される

> AVR-GCC固有ビルトイン関数`__builtin_avr_delay_cycles`で実装されている。

### void delay\_micros (uint32\_t \_us)

マイクロ秒単位指定。
引数はコンパイル時に決定される静的な定数でなければならず、変数での可変サイクル数は支援されない。
0では何もしない。

```c
delay_micros(1000);
```

- F_CPU=32MHzでの指定上限は 134217727L（134.2秒）

> `MacroAPI`有効化時は`delayMicroseconds`の別名でも使える。

### void delay\_millis (uint32\_t \_ms)

ミリ秒単位指定。
引数はコンパイル時に決定される静的な定数でなければならず、変数での可変サイクル数は支援されない。
0では何もしない。

```c
delay_millis(1000);
```

- F_CPU=32MHzでの指定上限は 134217L（134.2秒）

> `MacroAPI`有効化時は`delay`の別名でも使える。

### void _busy_loop_3_8 (uint8_t _count)

### void _busy_loop_4_8 (uint8_t _count)

### void _busy_loop_4_16 (uint16_t _count)

### void _busy_loop_5_16 (uint16_t _count)

アセンブラで書かれた特殊な busy-wait 遅延ループ。引数は指定幅の動的変数でも良い。
"CPUサイクル数×指定値＋α" の遅延を生成する。

```c
uint8_t w = 20;
_busy_loop_3_8(w);
```

> これらは特殊なタイミング調整用途で、普通には使用されない。__reduceAVR__ にも対応する。

## \<api/macro_digital.h\>

- [place of folder](https://github.com/askn37/MacroMicroAPI_core/tree/main/api)

外部ピン入出力操作のためのマクロ宣言。
`ENABLE_MACRO_API`が有効であれば別名も使用できる。

このヘッダが有効なら`ENABLE_MACRO_DIGITAL`マクロが1に定義される

依存性： `<variant.h>`

### #define pinModeMacro(PIN_NAME, STATE)

- `STATE` := `INPUT` | `OUTPUT` | `INPUT_PULLUP`

### #define digitalWriteMacro(PIN_NAME, STATE)

- `STATE` := `LOW` | `HIGH` | `TOGGLE`

### #define digitalReadMacro(PIN_NAME)

- Return: (boolean) 0 or not 0

### #define openDrainWriteMacro(PIN_NAME, STATE)

- `STATE` := `LOW` | `HIGH` | `TOGGLE`

### #define pinInverted(PIN\_NAME, STATE)

- `STATE` := `LOW` | `HIGH` | `TOGGLE`

これらはマクロであって __関数ではない。__
引数に変数は使えない。
`PIN_NAME` は `<variant.h>` で宣言された外部端子名のみが指定できる。
`STATE` も `<api/macro_digital.h>` 内で宣言された指定ラベルのみが指定できる。

```c
pinMode(LED_BUILTIN, OUT);              // これは正しい
pinMode(13, OUT);                       // 正しくない -- 思っていた結果にはならないだろう

digitalWrite(PIN_PA7, (state & 1));     // 定数ラベル以外は書けないのでエラー

if (state & 1) {                        // これはこのように書かねばならない
  digitalWrite(PIN_PA7, HIGH);
}
else {
  digitalWrite(PIN_PA7, LOW);
}
```

`openDrainWriteMacro`はオープンドレインでの外部端子操作を行う。
使用に際してはまず
`pinModeMacro`で`INPUT`または`INPUT_PULLUP`を設定する。

```c
pinModeMacro(PIN_PA2, INPUT_PULLUP);  /* Enable pullup input */

openDrainWriteMacro(PIN_PA2, LOW);    /* Direction Sink */
openDrainWriteMacro(PIN_PA2, HIGH);   /* Direction Hi-Z */

openDrainWriteMacro(PIN_PA2, TOGGLE); /* Sink or Hi-Z toggle */
```

> __reduceAVR__ では`openDrainWriteMacro`で`TOGGLE`は機能しない。

`digitalWriteMacro` は対応するすべてのAVRで、1CPUサイクルで実行を完結する。
これでは動作が早すぎるために「書いてすぐ読んだ」場合は、正しい値を得られない可能性がある。
それが必要な場合は次のように 1CPUサイクルの遅延を挿入すること。

```c
pinModeMacro(PIN_PA7, INPUT_PULLUP);    // Allow digital input
digitalWriteMacro(PIN_PA7, TOGGLE);     // Write GPIO
nop();                                  // 1 CPU cycle delay
bool state = digitalReadMacro(PIN_PA7); // Read back GPIO
```

`pinInverted` は当該 GPIO の入出力論理を、正`LOW`、負`HIGH`、現在の逆`TOGGLE` に設定する。__reduceAVR__ では使用不可。

```c
/* 負論理接続の LED_BUILTIN 初期化 */
pinModeMacro(LED_BUILTIN, OUT);
pinInverted(LED_BUILTIN, HIGH);
/* 以後常に digitalWriteMacro(LED_BUILTIN, HIGH) で点灯 */
```

> [!WARNING]
> スタートアップコードの暗黙の`initVariant`を用いて
MCU初期化した場合の GPIO 既定状態は
アナログ入力許可／デジタル入力禁止（`PORT_ISC_INPUT_DISABLE_gc`）である。
`digitalReadMacro`を使う場合、外部割込入力を使う場合、
およびデジタル周辺機能入力に使う場合は
事前に`pinModeMacro`あるいは`pinControlRegister`
でデジタル入力を許可していなければならない。

### #define pinControlRegister(PIN\_NAME)

PIN_NAME に対応する`PORTx.PINnCTRL`レジスタを指すショートカット。
右辺にも左辺にも書ける。

```c
pinControlRegister(PIN_PA7) = PORT_PULLUPEN_bm;
/* pinModeMacro(PIN_PA7, INPUT_PULLUP) あるいは */
/* PORTA_PIN7CTRL = PORT_PULLUPEN_bm に同等 */
```

> __reduceAVR__ でこれは機能しない。

### #define pinPosition(PIN\_NAME)

PIN_NAME に対応する`PINn_bp`値を返す。

```c
portRegister(PIN_PA4).OUT &= ~_BV( pinPosition(PIN_PA4) );
/* digitalWriteMacro(PIN_PA4, LOW) に同等 */
```

### #define pinBitmask(PIN\_NAME)

PIN_NAME に対応する`PINn_bm`値を返す。

```c
portRegister(PIN_PA4).OUT &= ~pinBitmask(PIN_PA4);
/* digitalWriteMacro(PIN_PA4, LOW) に同等 */
```

### #define portIntrruptVector(PIN\_NAME)

PIN_NAME に対応する`PORTx_PORT_vect`ラベルを指す別名。
外部ポート群割込を宣言する際に使う。

```c
/* #define PIN_SPI0_SS PIN_PA6 であると仮定して */

/* 外部端子割込を許可 : 対応割込ハンドラ活性化 */
pinControlRegister(PIN_SPI0_SS) = PORT_ISC_LEVEL_gc;

/* 割込ハンドラ */
ISR( portIntrruptVector(PIN_SPI0_SS) ) {

  /* 割込完了フラグをクリア */
  portRegister(PIN_SPI0_SS).INTFLAGS = _BV( pinPosition(PIN_SPI0_SS) );
}
```

> __reduceAVR__ でこれは機能しない。

> 外部ポート群割込は最大8端子がひとつのベクタ/ハンドラを共有することに注意。\
> 旧世代AVRと違って modernAVR 世代では割込完了フラグをクリアする必要があることに注意。\
> 多重マクロ参照は`__DEPLOY`の展開補助が必要な場合があるので適宜対応のこと。

### #define portRegister(PIN\_NAME)

PIN_NAME に対応する`PORTx`群レジスタを指す別名。
レジスタ名を添えることで右辺にも左辺にも書ける。

```c
portRegister(PIN_PA4).OUT &= ~pinBitmask(PIN_PA4);
/* digitalWriteMacro(PIN_PA4, LOW) に同等 */
```

> __reduceAVR__ でこれは機能しない。

### #define vportRegister(PIN\_NAME)

PIN_NAME に対応する`VPORTx`群レジスタを指す別名。
レジスタ名を添えることで右辺にも左辺にも書ける。
機能的には`portRegister`と同一。

```c
vportRegister(PIN_PA4).INTFLAGS |= pinBitmask(PIN_PA4);
/* VPORTA.INTFLAGS |= PIN4_bm に同等 */
```

> __reduceAVR__ では`IN`、`OUT`、`DIR`、`PUE`メンバーが使用できる。
