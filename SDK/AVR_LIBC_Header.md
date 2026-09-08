# AVR-LIBC ヘッダーファイル要約

## <avr/io.h>

- 依存性：`<avr/sfr_defs.h>` `<avr/portpins.h>` `<avr/common.h>` `<avr/version.h>` `<avr/fuse.h>` `<avr/lock.h>` （必要なら）`<avr/xmega.h>`

デバイスセットアップヘッダーファイル。`-mcpu=XXX` から導かれる `_AVR_IOXXX_H_` の示す真のデバイス初期化ヘッダーファイルを読み込む。`アセンブリ.S`からでも導入できる。

以下のヘッダファイルも自動で読み込まれる。

- `<avr/sfr_defs.h>` `<avr/portpins.h>` `<avr/common.h>` `<avr/version.h>` `<avr/fuse.h>` `<avr/lock.h>`
- （必要なら）`<avr/xmega.h>`

classicAVR 以前と、modernAVR 以降では、内部構造が全く異なる。

modernAVR 以降では、以下の宣言も含まれる。（`<avr/common.h>` より先に）

- スタックポインタ： `SP` `SPL` `SPH`
- ステータスレジスタ： `SREG`
- 特殊レジスタ：`CCP` (存在するなら) `RAMPZ`
- マクロ関数：（必要なら）`_WORDREGISTER(regname)` `_DWORDREGISTER(regname)`

## <avr/boot.h>

- 依存性：`<avr/io.h>` `<inttypes.h>` `<limits.h>` `<avr/eeprom.h>`

classicAVR 用のブートローダー作成ユーティリティー。modernAVR では使用できない。

## <avr/builtins.h>

- 依存性：なし

以下の extern 関数が宣言されている。
GCCビルトイン関数の同名機能を、他のビルド環境でも使えるようにする。

- void `__builtin_avr_sei(void)`
- void `__builtin_avr_cli(void)`
- void `__builtin_avr_sleep(void)`
- void `__builtin_avr_wdr(void)`
- unsigned char `__builtin_avr_swap(unsigned char)`
- unsigned int `__builtin_avr_fmul(unsigned char, unsigned char)`
- int `__builtin_avr_fmuls(char, char)`
- int `__builtin_avr_fmulsu(char, unsigned char)`
- void `__builtin_avr_delay_cycles(unsigned long)`

> ここには `__builtin_avr_nop()`、`__builtin_avr_nops(n)` は含まれない。

## <avr/common.h>

- `<avr/io.h>` で読み込まれる。`アセンブラ.S`でも使用可能。

多用する IOレジスタの番地や、ビットフラグに名前をつける。

- スタックポインタ： `SP` `SPL` `SPH`
- ステータスレジスタ： `SREG`
- ステータスフラグ：`SREG_C` `SREG_Z` `SREG_N` `SREG_V` `SREG_S` `SREG_H` `SREG_T` `SREG_I`
  - ビット番号で宣言されているので、適宜`_BV()`で括って使用する。
- 特殊レジスタ：（存在するなら）`EIND` `RAMPD` `RAMPX` `RAMPY` `RAMPZ`
- アセンブリレジスタ：`XH` `XL` `YH` `YL` `ZH` `ZL`

## <avr/cpufunc.h>

- 依存性：`<stdint.h>`

CPU 関係マクロ関数。

- `_NOP()` - `__asm__ __volatile__("nop")` や `__builtin_avr_nop()` に等価。
- `_MemoryBarrier()` - `__asm__ __volatile__("":::"memory")` に等価。コンパイラの最適化を一部制約し、命令の実行順序を守らせる働きを持つ。
IOレジスタ操作順序や、volatile 変数の更新順序を変えさせないために使用する。

```c
#include <avr/io.h>
#include <avr/cpufunc.h> /* _MemoryBarrier() に必要 */

void my_function(void) {
  // 何らかの処理
  _MemoryBarrier(); /* この前後のコンパイラの並べ替えを阻止 */
  // 以降の処理
}
```

## <avr/crc16.h> -> <util/crc16.h>

（移動）CRC計算ユーティリティ。

## <avr/delay.h> -> <util/delay.h>

（移動）割込を使わない遅延関数ユーティリティ。

## <avr/eeprom.h>

- 依存性：`<avr/io.h>` `<stddef.h>` `<stdint.h>`

EEPROM 操作関数。

- `EEMEM` - .eeprom メモリセクション属性
- `eeprom_is_ready()`
- `eeprom_busy_wait()`
- uint8_t `eeprom_read_byte (const uint8_t *)`
- uint16_t `eeprom_read_word (const uint16_t *)`
- uint32_t `eeprom_read_dword (const uint32_t *)`
- float `eeprom_read_float (const float *)`
- void `eeprom_read_block (void *, const void *, size_t)`
- void `eeprom_write_byte (uint8_t *, uint8_t)`
- void `eeprom_write_word (uint16_t *, uint16_t)`
- void `eeprom_write_dword (uint32_t *, uint32_t)`
- void `eeprom_write_float (float *, float)`
- void `eeprom_write_block (const void *, void *, size_t)`
- void `eeprom_update_byte (uint8_t *, uint8_t)`
- void `eeprom_update_word (uint16_t *, uint16_t)`
- void `eeprom_update_dword (uint32_t *, uint32_t)`
- void `eeprom_update_float (float *, float)`
- void `eeprom_update_block (const void *, void *, size_t)`
- `_EEPUT(addr, val)` -> `eeprom_write_byte(addr, val)`
- `_EEGET(var, addr)` -> `(var) = eeprom_read_byte(addr)`

## <avr/fuse.h>

- `<avr/io.h>` で読み込まれる。
- 依存性：なし

`FUSE` 関係のメモリセクションや初期値を定義する。

- FUSES 構造体を初期化し、`.fuse`メモリセクションを書き出して FUSE 初期化ファイルを作成するために必要。
- しかし reduceAVR 系では機能しない。[MZP-SDK [reduceAVR]](https://github.com/askn37/multix-zinnia-sdk-reduceAVR) で補完される。

## <avr/interrupt.h>

- 依存性：`<avr/io.h>`

割込ベクタと割込制御関係。

- `sei()`
  - `__asm__ __volatile__ ("sei" ::: "memory")` に等価。
  - `SREG` に `SREG_I` をセットし、一般割込を許可。
- `cli()`
  - `__asm__ __volatile__ ("cli" ::: "memory")` に等価。
  - `SREG` から `SREG_I` をクリアし、一般割込を禁止。
  - NMI 強制割込は禁止できない。
  - modernAVRの場合、不可視のグローバル割込フラグは`reti()`（ISRエピローグで暗黙のうちに実行される）でのみクリアできる。故にそのままでは ISR 割込ベクタ内で `cli()` を実行しても効果を発揮しない。-> `ISR_NOBLOCK`

- `reti()`
  - `__asm__ __volatile__ ("reti" ::)` に等価。
  - ISR 割込ベクタ を途中で抜ける時に、`return` に代えて使用する。

### 割込関数関係

- `ISR(vector, ...)` - 割込ベクタ関数宣言。`vector`は`_AVR_IOXXX_H_`に記載の割込ベクタ名。`...` は追加の任意個の属性フラグ。
  - `ISR_BLOCK` - 省略時の既定の属性。
  - `ISR_NOBLOCK` - ISRプロローグでグローバル割込フラグをクリアする。つまり多重割込を許しうる。通常は使用しない。
  - `ISR_NAKED` - プロローグとエピローグを挿入しない。汎用レジスタは退避されず、`reti()`も書かれない。通常は使用しない。
  - `ISR_ALIASOF(target_vector)` - ベクタを target_vector に別名置換する。 
- `EMPTY_INTERRUPT(vector)` - 単に `reti()` を実行するだけの空ベクタを宣言する。
- `ISR_ALIAS(vector, target_vector)` - `ISR(vector, ISR_ALIASOF(target_vector))` と等価。

## <avr/lock.h>

- `<avr/io.h>` 読み込まれる。
- 依存性：なし

`LOCK` 関係のメモリセクションや初期値を定義する。modernAVR では使用しない。

## <avr/parity.h> -> <util/parity.h>

（移動）パリティ関係ユーティリティ。

## <avr/pgmspace.h>

- 依存性：`<avr/io.h>` `<stddef.h>` `<inttypes.h>`

プログラムスペースユーティリティ。標準Cライブラリ関数に`_P`または`_PF`を付けた関数が多数ある。

- `PROGMEM` メモリ属性
  - `__attribute__((__progmem__))` に等価
- 型宣言：`prog_void` `prog_char` `prog_uchar` `prog_int8_t` `prog_uint8_t` `prog_int16_t` `prog_uint16_t` `prog_int32_t` `prog_uint32_t` `prog_int64_t` `prog_uint64_t`
- `PGM_P` - `const char *` ショートカット
- `PGM_VOID_P` - `const void *` ショートカット
- `PSTR(s)` - `static const char [] PROGMEM` ポインタ関数
- `pgm_read_byte_near(address_short)`
- `pgm_read_word_near(address_short)`
- `pgm_read_dword_near(address_short)`
- `pgm_read_float_near(address_short)`
- `pgm_read_ptr_near(address_short)`
- `pgm_read_byte_far(address_long)`
- `pgm_read_word_far(address_long)`
- `pgm_read_dword_far(address_long)`
- `pgm_read_float_far(address_long)`
- `pgm_read_ptr_far(address_short)`
- `pgm_read_byte(address_short)` -> `pgm_read_byte_near`
- `pgm_read_word(address_short)` -> `pgm_read_word_near`
- `pgm_read_dword(address_short)` -> `pgm_read_dword_near`
- `pgm_read_float(address_short)` -> `pgm_read_float_near`
- `pgm_read_ptr(address_short)` -> `pgm_read_ptr`
- `pgm_get_far_address(var)`
- const void * `memchr_P(const void *, int, size_t)`
- int `memcmp_P(const void *, const void *, size_t)`
- void * `memccpy_P(void *, const void *, int, size_t)`
- void * `memcpy_P(void *, const void *, size_t)`
- void * `memmem_P(const void *, size_t, const void *, size_t)`
- void * `memrchr_P(const void *, int, size_t)` 
- char * `strcat_P(char *, const char *)`
- const char * `strchr_P(const char *, int)`
- const char * `strchrnul_P(const char *, int)`
- int `strcmp_P(const char *, const char *)`
- char * `strcpy_P(char *, const char *)`
- int `strcasecmp_P(const char *, const char *)`
- char * `strcasestr_P(const char *, const char *)`
- size_t `strcspn_P(const char *, const char *)`
- size_t `strlcat_P(char *, const char *, size_t)`
- size_t `strlcpy_P(char *, const char *, size_t)`
- size_t `strnlen_P(const char *, size_t)`
- int `strncmp_P(const char *, const char *, size_t)`
- int `strncasecmp_P(const char *, const char *, size_t)`
- char * `strncat_P(char *, const char *, size_t)`
- char * `strncpy_P(char *, const char *, size_t)`
- char * `strpbrk_P(const char *, const char *)`
- const char * `strrchr_P(const char *, int)`
- char * `strsep_P(char **, const char *)`
- size_t `strspn_P(const char *, const char *)`
- char * `strstr_P(const char *, const char *)`
- char * `strtok_P(char *, const char *)`
- char * `strtok_rP(char *, const char *, char **)`
- size_t `strlen_PF(uint_farptr_t)`
- size_t `strnlen_PF(uint_farptr_t, size_t)`
- void * `memcpy_PF(void *, uint_farptr_t, size_t)`
- char * `strcpy_PF(char *, uint_farptr_t)`
- char * `strncpy_PF(char *, uint_farptr_t, size_t)`
- char * `strcat_PF(char *, uint_farptr_t)`
- size_t `strlcat_PF(char *, uint_farptr_t, size_t)`
- char * `strncat_PF(char *, uint_farptr_t, size_t)`
- int `strcmp_PF(const char *, uint_farptr_t)`
- int `strncmp_PF(const char *, uint_farptr_t, size_t)`
- int `strcasecmp_PF(const char *, uint_farptr_t)`
- int `strncasecmp_PF(const char *, uint_farptr_t, size_t)` 
- char * `strstr_PF(const char *, uint_farptr_t)`
- size_t `strlcpy_PF(char *, uint_farptr_t, size_t)`
- int `memcmp_PF(const void *, uint_farptr_t, size_t)`
- static inline size_t `strlen_P(const char *)`

## <avr/portpins.h>

- `<avr/io.h>` で読み込まれる。
- 依存性：なし

主に classicAVR 系 Xmega 属用の、`Pxn`<->`PORTxn`（例：`PA0`<->`PORTA0`）を生成するマクロファイル。
modernAVR では使用しない。

> 対象 AVR 群以外に対しても強制的に実行されうるため、ある意味余計な事をされてしまう。このマクロファイルの存在により `PORTn` `DDn` `PINn` `PORTxn` といった一般名称の使用には制約が課される。

## <avr/power.h>

- 依存性：`<avr/io.h>` `<stdint.h>`

classicAVR、regendAVR 用の 電力制御関連ユーティリティ。
modernAVR では使用しない。

## <avr/str_defs.h>

- `<avr/io.h>` で読み込まれる。
- 依存性：なし

AVR-LIBC で多用するマクロユーティリティ。

- `_BV(bit)`
  - `(1 << (bit))` に同じ。例：`0x80 == _BV(7)`
- `bit_is_set(sfr, bit)`
  - `(str | _BV(bit))` に同じ。
  - `bit_set(sfr, bit)`はない。-> Macro_API で拡張
- `bit_is_clear(sfr, bit)`
  - `(str & _BV(bit))` に同じ。
  - `bit_clear(sfr, bit)`はない。-> Macro_API で拡張
- `loop_until_bit_is_set(sfr, bit)`
  - `while (str & _BV(bit))` に同じ。
  - str に bit がセットされるまでループする。従って str は一般に、IOレジスタである。
- `loop_until_bit_is_clear(sfr, bit)`
  - `while (str | _BV(bit))` に同じ。
  - str から bit がクリアされるまでループする。従って str は一般に、IOレジスタである。

## <avr/signal.h> -> <avr/interrupt.h>

（廃止）`<avr/interrupt.h>`で代替された。

## <avr/signature.h>

- 依存性：`<avr/io.h>`

シグネチャーユーティリティ。インクルードすると `const unsigned char __signature[3]` が .signature メモリセクションに初期化済で宣言され、シグネチャー情報が ファイル書き出しが可能になる。

## <avr/sleep.h>

- 依存性：`<avr/io.h>` `<stdint.h>`

休止制御ユーティリティ。`-mcpu=XXX` に適した以下のマクロ関数がセットアップされる。

- `set_sleep_mode(mode)` - 指定可能な 休止 mode は `<avr/io.h>` で宣言される
  - `SLEEP_MODE_ADC` - classicAVR、reduceAVR で、可能な品種のみ
  - `SLEEP_MODE_IDLE` - CPUのみを休止する（modernAVR では、ほぼこれで十分）
  - `SLEEP_MODE_PWR_DOWN` - MPU 全機能休止
  - `SLEEP_MODE_STANDBY` - 個別に除外された機能を除いて全休止（既定状態の modernAVR では、`PWR_DOWN`と等価）
- `sleep_enable()` - 休止制御器を有効化
- `sleep_cpu()` - 休止状態へ移行（既定は普通`IDLE`）
- `sleep_disable()` - 休止制御器を無効化
- `sleep_mode()` - 上記の3関数を順に実行する
- `sleep_bod_disable()` - （classicAVR で可能なら）休止時の BOD を無効化

## <avr/version.h>

- `<avr/io.h>` で読み込まれる。
- 依存性：なし

AVR-LIBC の版番号を示すマクロ定数を宣言する。以下は一例。

- `__AVR_LIBC_VERSION_STRING__` "2.0.0"
- `__AVR_LIBC_VERSION__` 20000UL
- `__AVR_LIBC_DATE_STRING__` "20150208"
- `__AVR_LIBC_DATE_` 20150208UL
- `__AVR_LIBC_MAJOR__` 2
- `__AVR_LIBC_MINOR__` 0
- `__AVR_LIBC_REVISION__` 0

## <avr/wdt.h>

- 依存性：`<avr/io.h>` `<stdint.h>`

WDT機能ユーティリティ。`-mcpu=XXX` に応じて実装内容は異なる。

- `wdt_enable(timeout)`
  - (classicAVR)
    - `WDTO_[15|30|60|120|250|500]MS`
    - `WDTO_[1|2]S`
  - (modernAVR)
    - `WDT_PERIOD_[8|16|32|64|128|256|512]CLK_gc`
    - `WDT_PERIOD_[1|2|4|8]KCLK_gc`
- `wdt_disable()`
- `wdt_reset()` - `__asm__ __volatile__ ("wdr")` に等価

> modernAVR は、WDT=1024 Hz（なので 8K=8.192s）<br/>
> ただし AVR-SD は、WDT=32768 Hz（なので 8K=250ms）

## <avr/xmega.h>

- 依存性：なし

- `<avr/io.h>` で読み込まれる。（modernAVR も）

Xmega 属用の 構成設定保護（CCP）された IOレジスタ更新ユーティリティ

- `_PROTECTED_WRITE(reg, value)` - CCP保護された IOレジスタに value を書く
- `_PROTECTED_WRITE_SPM(reg, value)` - SPM保護された IOレジスタに value を書く（NVMCTRL 自己プログラミング許可）

> 前者は特別に有用なので、[MZP-SDK [reduceAVR]](https://github.com/askn37/multix-zinnia-sdk-reduceAVR) にも移植されている。<br/>
> 後者は主にブートローダーで使われる。

## <util/atomic.h>

- 依存性：`<avr/io.h>` `<avr/interrupt.h>`

アトミックバリアーユーティリティ。ブロックの先頭に指定の命令を挿入し、ブロック終了時に以前の状態へ復元する。

```c
/* 割込許可不明 */
ATOMIC_BLOCK(ATOMIC_RESTORESTATE) {
  /* 割込禁止処理 */
  NONATOMIC_BLOCK(NONATOMIC_RESTORESTATE) {
    /* 一時的に割込許可 */
  }
  /* 割込禁止処理 */
}
/* 割込許可不明 */
```

- `ATOMIC_BLOCK(type)` - アトミック性ブロック
  - `ATOMIC_RESTORESTATE` - `cli()` を挿入（割込禁止）
  - `ATOMIC_FORCEON` - 以前の状態は復元せず割込禁止のままにする
- `NONATOMIC_BLOCK(type)` - 非アトミック性ブロック
  - `NONATOMIC_RESTORESTATE` - `sei()` を挿入（割込許可）
  - `NONATOMIC_FORCEOFF` - 以前の状態は復元せず割込許可のままにする

## <util/crc16.h>

- 依存性：`<stdint.h>`

CRC計算ユーティリティ。Micro_API で機能拡張。

- uint16_t `_crc16_update(uint16_t, uint8_t)`
- uint16_t `_crc_xmodem_update(uint16_t, uint8_t)`
- uint16_t `_crc_ccitt_update(uint16_t, uint8_t)`
- uint16_t `_crc_ibutton_update(uint16_t, uint8_t)`
- uint16_t `_crc8_ccitt_update(uint16_t, uint8_t)`

## <util/delay_basic.h>

- 依存性：`<inttypes.h>`

単純遅延関数。

- void `_delay_loop_1(uint8_t)` - 3 CPUクロック毎ループ（0指定は 256ループ）
- void `_delay_loop_2(uint16_t)` - 4 CPUサイクル毎ループ（0指定は 65536ループ）

## <util/delay.h>

- 依存性：`<inttypes.h>` `<util/delay_basic.h>` `<math.h>`

遅延関数。事前に`F_CPU`の定義が必要。引数は `float/double` 型で与える。

- void `_delay_ms(double)`
- void `_delay_us(double)`

> 通常の AVR-GCC は、`doble == float` 精度。
> 整数指定型は Micro_API で拡張実装している。

## <util/eu_dst.h>

- 依存性：`<time.h>` `<inttypes.h>`

欧州連合（EU）向けサマータイム補正関数。試験的。

- int `eu_dst(const time_t *, int32_t *)`

## <util/parity.h>

- 依存性：なし

パリティ計算（アセンブラ）マクロ関数。

- `parity_even_bit(val)` - val に含まれる 1ビット数が奇数なら 真

## <util/setbaud.h>

- 依存性：事前に`F_CPU`と`BAUD`の定義が必要。

classicAVR 用のボーレート（12-bit 精度）演算マクロ。
modernAVR では使用できない。

```c
#include <avr/io.h>
#define F_CPU 4000000
static void
uart_9600(void) {
  #define BAUD 9600
  #include <util/setbaud.h>
  UBRRH = UBRRH_VALUE;
  UBRRL = UBRRL_VALUE;
#if USE_2X
  UCSRA |= (1 << U2X);
#else
  UCSRA &= ~(1 << U2X);
#endif
}
```

## <util/twi.h>

- 依存性：`<avr/io.h>`

classicAVR 用の I2C 関係ユーティリティ。
modernAVR では使用できない。

## <util/usa_dst.h>
- 依存性：`<time.h>` `<inttypes.h>`

米国（USA）向けサマータイム補正関数。試験的。

- int `usa_dst(const time_t *, int32_t *)`

## <alloca.h>

- 依存性：`<stddef.h>`

C標準 alloca 関数インポート。

- void * `alloca(size_t)`
  - `__builtin_alloca(size)` に等価。

## <assert.h>

- 依存性：`<stdlib.h>`（void `abort(void)`）

C標準 assert マクロ関数インポート。

- `assert(e)`
  - （通常）`e`式が偽なら`abort()`を実行。
  - （``NDEBUG``定義済）なにもしない。
  - （`__ASSERT_USE_STDERR`定義済）`e`式が偽なら void `__assert(__func__, __FILE__, __LINE__, #e)`を実行。

> AVR-GCC では実装先がないので、実行時には単に停止する。

## <ctype.h>

- 依存性：なし

C標準キャラクタ文字判定／変換関数。引数はいずれも`int`型だが、`char`文字を格納して渡す。（つまり int `read()`と対応している）

- int `isalnum(int)`
- int `isalpha(int)`
- int `isascii(int)`
- int `isblank(int)`
- int `iscntrl(int)`
- int `isdigit(int)`
- int `isgraph(int)`
- int `islower(int)`
- int `isprint(int)`
- int `ispunct(int)`
- int `isspace(int)`
- int `isupper(int)`
- int `isxdigit(int)`
- int `toascii(int)`
- int `tolower(int)`
- int `toupper(int)`

## <errno.h>

- 依存性：なし

C標準エラー番号ユーティリティ。
AVR-GCC ではなにも機能しない。

## <fcntl.h> -> <sys/types.h>

C標準ファイル制御関数。
AVR-GCC ではなにも機能しない。

## <inttypes.h>

- 依存性：`<stdint.h>`

C標準整数マクロ定義。`printf`引数型等が定義されている。

## <local.h>

C標準ロケール定義ファイル。
AVR-GCC では実質、機能しない。

## <math.h>

- 依存性：なし

C標準数学関数およびマクロ定数宣言。
ポインタ参照を含まない関数のほとんどは、いずれもコンパイル時点で静的に結果が定まるなら、単純定数に置換される。プリプロセッサ時点でも最適化除去されうる。

- double `cos(double)`
- double `sin(double)`
- double `tan(double)`
- double `fabs(double)`
- double `fmod(double, double)`
- double `modf(double, double *)`
- float `modff(float, float *)`
- double `sqrt(double)`
- float `sqrtf(float)`
- double `cbrt(double)`
- double `hypot(double, double)`
- double `square(double)`
- double `floor(double)`
- double `ceil(double)`
- double `frexp(double, int *)`
- double `ldexp(double, int)`
- double `exp(double)`
- double `cosh(double)`
- double `sinh(double)`
- double `tanh(double)`
- double `acos(double)`
- double `asin(double)`
- double `atan(double)`
- double `atan2(double, double)`
- double `log(double)`
- double `log10(double)`
- double `pow(double, double)`
- int `isnan(double)`
- int `isinf(double)`
- int `isfinite(double)`
- double `copysign(double, double)`
- int `signbit(double)`
- int `signbitf(double)`
- double `fdim(double, double)`
- float `fdimf(float, float)`
- double `fma(double, double, double)`
- float `fmaf(float, float, float)`
- double `fmax(double, double)`
- float `fmaxf(float, float)`
- double `fmin(double, double)`
- float `fminf(float, float)`
- double `trunc(double)`
- float `truncf(float)`
- double `round(double)`
- float `roundf(float)`
- long `lround(double)`
- long `lroundf(float)`
- long `lrint(double)`
- long `lrintf(float)`

> AVR-GCC では、`float`型関数は`double`型からの単なるマクロ別名になっている。

## <setjmp.h>

- 依存性：なし

広域跳躍関数。

- int `setjmp(jmp_buf)`
- void `longjmp(jmp_buf, int)`

## <signal.h>

- 依存性：なし

C標準シグナル関数の偽装実装。
libstdc++ v3 のプリコンパイル済ヘッダファイルのビルドを通すためにある。

## <stdfix-avrlibc.h>

- 依存性：なし

組み込みC言語における固定小数点数サポートのための avr-libc 補足ファイル。
単に`<stdfix.h>`を使用するよう促される。（代替しない）

## <stdint.h>

- 依存性：なし

C標準変数型宣言ヘッダファイル。
それぞれの型の上限／下限を示すマクロ定数も宣言される。
`char`から`long long int`までが対応範囲である。
表現としての`integer`は使用されておらず、コンパイラ依存である。

> AVR-LIBC で特徴的なことは、`bool` `true` `false` `null` は コンパイラ依存の基本組込型（`unsigned char`等と同じ）であり、対応する定義ヘッダが存在しないことである。
つまり `<stdbool.h>` が用意されていない。同様に `_Bool` 等も コンパイラ依存組込型である。この点で C99 規格には準拠しておらず、厳密には C23 規格相当である。

## <stdio.h>

- 依存性：`<inttypes.h>` `<stdarg.h>` `<stddef.h>`

C標準IOユーティリティ。
IOストリーム関数等を定義している。
しかし通常は STDIN/OUT/ERR 実体がないため機能しない。
拡張された `_P`付き関数はプログラムメモリー型（.text.rodataセクション）に対応している。

ファイルハンドル関連関数は、`printf`の再実装等で次のように使用する。

```c++
/* Print クラスでの実装例 */
#include <stdio.h>
#include <stdlib.h>

static int _printf_putchar (char _c, FILE *_fp) {
  return ((class Print *)(fdev_get_udata(_fp)))->write((uint8_t) _c);
}

Print& Print::printf (const char *_format, ...) {
  FILE _fp;
  va_list _ap;
  fdev_setup_stream(&_fp, _printf_putchar, NULL, _FDEV_SETUP_WRITE);
  fdev_set_udata(&_fp, this);
  va_start(_ap, _format);
  vfprintf(&_fp, _format, _ap);
  return *this;
}

// class PGM_t; /* typedef がわりの識別用空クラス */
// #define F(pmem_str) (reinterpret_cast<const PGM_t *>(PSTR(pmem_str)))
Print& Print::printf (const PGM_t *_format, ...) {
  FILE _fp;
  va_list _ap;
  fdev_setup_stream(&_fp, printf_putchar, NULL, _FDEV_SETUP_WRITE);
  fdev_set_udata(&_fp, this);
  va_start(_ap, _format);
  vfprintf_P(&_fp, (const char *) _format, _ap);
  return *this;
}
```

## <stdlib.h>

- 依存性：`<stddef.h>`

C標準ライブラリ関数ヘッダファイル。

## <string.h>

- 依存性：`<stddef.h>`

C標準文字列操作関数ヘッダファイル。

## <time.h>

- 依存性：`<inttypes.h>` `<stdlib.h>`

C標準時間型関数ヘッダファイル。

## <sys/types.h>

- 依存性：なし

次の1行だけがある、スタブヘッダ。

```c
typedef long off_t;
```

> 他の実装では`ssize_t`に相当。

## <unistd.h>

- 依存性：`<stddef.h>` `<sys/types.h>`

スタブ関数ヘッダ。以下の3種類が宣言されている。
これらは個々に実装されなければならないことを示しているに過ぎない。
第一引数の`int
`は`FILE`ハンドルを指す。

- int `write(int, const void *, size_t)`
- int `read(int, void *, size_t)`
- off_t `lseek(int, off_t, int)`
