# [reduceAVR] Macro/Micro_API 補足

この文書は以下について記述している；

[reduceAVR] における
[Macro_API](https://github.com/askn37/askn37.github.io/wiki/Macro_API)
[Micro_API](https://github.com/askn37/askn37.github.io/wiki/Micro_API)
の制約・差異・拡張

## 対象AVR

- reduceAVR
  - ATtiny4/5/9/10 - **SRAM 32byte**
  - ATtiny102/104 - **SRAM 32byte**
  - ATtiny20/40 - *NRND : 新規設計非推奨*

## Micro/Micro_API 互換性

以下は`reduceAVR/core`に標準で含まれる。

| Header                 | Function | 制約                                  |
| :--------------------- | :------- | :------------------------------------ |
| <Arduino.h>            | reboot   | ❌ 無限停止する -> `<reboot.h>`で代替 |
| <new.h>                |          | ❌                                    |
| <usrdef.h>             |          | ✅                                    |
| <api/btools.h>         |          | ✅                                    |
| <api/capsule.h>        |          | ✅                                    |
| <api/delay_busywait.h> |          | ✅                                    |
| <api/HarfUART.h>       |          | ❌ -> `<TinyUART.h>`                  |
| <api/macro_api.h>      |          | ✅                                    |
| <api/macro_digital.h>  |          | ❌ -> `<variant_macro_digital.h>`     |
| <api/memspace.h>       |          | ✅                                    |
| <api/Portmux.h>        |          | ❌                                    |
| <api/power.h>          |          | ✅                                    |
| <api/Print.h>          |          | ❌ -> `write/read/puts`のみ対応       |
| <api/String.h>         |          | ✅                                    |
| <api/TWIM.h>           |          | ❌                                    |
| <api/UsartBaseClass.h> |          | ❌                                    |

### <new.h>

Heap領域を実装する SRAM容量がないため `new/delete` メソッドは使用できない。

### <api/btools.h>

多くの関数は利用可能だが、`crc`計算関数については SRAM消費に伴う実行時制約がある。（SRAM残量に依存するので、使ってみなければわからない）

### <api/HarfUART.h>

ハードウェア設計が異なるため使用できない。ATtiny102/104 については `<TinyUART.h>` が代替先となる。

### <api/macro_digital.h>

自動的に `<variant_macro_digital.h>` で置き換えられる。

### <api/memspace.h>

多くの派生メモリセクションは存在せず、無視されて`.text`あるいは`.data`に強制配置される。
コード領域全体はメモリデータ空間内に全て見えているので`.progmem`、`.rodata`の使い分けは意識する必要がない。
（tinyAVR-0/1/2、megaAVR-0と同様）

### <api/Print.h>

SRAMが不足しているため、`write`、`read`、`puts`、`ln` および `puts` に全置換される場合の `print`、`println` だけが使用できる。

### <api/Portmux.h> <api/TWIM.h> <api/UsartBaseClass.h>

これらは ハードウェア設計が異なるため使用できない。

## reduceAVR 固有の拡張

### <reboot.h> [reduceAVR]

- [place of folder](https://github.com/askn37/multix-zinnia-sdk-reduceAVR/tree/main/libraries/reduceAVR/src)

この機能は、`<Arduino.h>` で宣言される標準の `reboot()` （WEAK付き）関数を reduceAVR 用に置換する。

#### void reboot (void) [reduceAVR]

実装内容；最短サイクルで WDTリセットを実行する。

```c
void reboot (void) {
  _PROTECTED_WRITE(WDT_CTRLA, WDT_SREN_bm | WDT_PERIOD_2CLK_gc);
  for (;;);
}
```

上記に連動して以下が自動で組み込まれる。これは MPU 起動の最も早い段階で、WDTリセットフラグを消去して、WDTを無効化する。

```c
__attribute__((used, naked, section(".init1")))
void _DISABLE_WDT_ (void) {
  bit_clear(RSTCTRL_RSTFR, RSTCTRL_WDRF_bp);
  _PROTECTED_WRITE(WDT_CTRLA, 0);
}
```

### <TinyUART.h> [reduceAVR]

- [place of folder](https://github.com/askn37/multix-zinnia-sdk-reduceAVR/tree/main/libraries/reduceAVR/src)

ATtiny102/104専用の、単純な組込ハードウェア実装UART。

詳細は -> [[reduceAVR] 単純な組込ハードウェア実装UARTの実演（ATtiny102/104専用）](https://github.com/askn37/multix-zinnia-sdk-reduceAVR/tree/main/libraries/reduceAVR/examples/UART%20and%20USART/TinyUART)

### <variant_macro_digital.h> [reduceAVR]

- [place of folder](https://github.com/askn37/multix-zinnia-sdk-reduceAVR/tree/main/variants)

標準の `<api/macro_digital.h>` を代替する（置換される）。variant別にファイル実体は異なる。

| Function            | Comment              |
| :------------------ | :------------------- |
| pinModeMacro        | ✅                   |
| digitalWriteMacro   | ✅                   |
| digitalReadMacro    | ✅                   |
| openDrainWriteMacro | ✅ `LOW` `HIGH`      |
|                     | ❌ `TOGGLE` 使用不可 |
| pinControlRegister  | ❌                   |
| pinPosition         | ✅                   |
| pinBitmask          | ✅                   |
| portIntrruptVector  | ✅                   |
| portRegister        | ✅                   |
| vportRegister       | ✅                   |

### <variant_io.h> [reduceAVR]

- [place of folder](https://github.com/askn37/multix-zinnia-sdk-reduceAVR/tree/main/variants)

`<avr/io.h>`に対して modernAVR に準じた記法の糖衣構文を提供する。

`<Arduino.h>`は`ENABLE_MACRO_API`が宣言済であれば既定でロードし、有効なら`AVR_MODERNAVR_LIKE_REDUCEAVR`が宣言される。

- 全機能が完全に機能する保証はない。随時改善されている。

#### `<avr/io.h>` 非互換性

多くは`<avr/io.h>`用の従来記述を混在できるが、以下の宣言については互換性がなく、修正されなければならない。

| Define | Rename | Device              |
| :----- | :----- | :------------------ |
| ADC0   | ADCL0  | ATtiny4/5/9/10      |

- これは元々の`iotn10.h`等の誤記に由来する。（データシートと IOヘッダファイルの記述が、一致していない）

#### modernAVR 版との相違

- `PORTx` については、`VPORTx` （等価の別名）を代わりに使用する。あるいは`PORTx_XXX`形式で記述する。

```diff:c
  /* PORTB |= _BM(PORTB0); */
- PORTB.OUT |= PIN_PB0_bm;
+ VPORTB.OUT |= PIN_PB0_bm;

  /* DDRB |= _BV(DDB0); */
- PORTB.DIR |= PIN_PB0_bm;
+ PORTB_DIR |= PIN_PB0_bm;
```

> 単独のポート初期化は`pinModeMacro`の使用を推奨。

- `portRegister`と`vportRegister`は等価の別名。

- `PULLUP`のレジスター設定方法が異なる。

```diff:c
- pinControlRegister(PIN_PB3) = PORT_PULLUPEN_bm;
+ portRegister(PIN_PB3).PUB |= pinBitmask(PIN_PB3);
```
