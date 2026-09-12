# USART 分数ボーレート発生器

USART を 非同期（`USART_CMODE_ASYNCHRONOUS`）に設定した場合、EVSYS の `USARTn_XCK` チャネルを通じて、`USARTn_BAUD` に指定した 分数ボーレート発生器（*USART Fractional Baud Rate Generator*）の発生周波数を、直接観測することができる。

```c
EVSYS_CHANNEL0 = EVSYS_CHANNEL0_USART0_XCK_gc;
EVSYS_USEREVSYSEVOUTF = EVSYS_USER_CHANNEL0_gc; /* Opt: PIN_PF2 */

PORTMUX_USARTROUTEA |= PORTMUX_USART0_NONE_gc;  /* Opt: Not connected to any pins */
USART0_BAUD = 64;
USART0_CTRLC = USART_CMODE_ASYNCHRONOUS_gc; /* default */
USART0_CTRLB = USART_TXEN_bm | USART_ODME_bm;
```

USARTn_BAUD の設定値は、`F_CPU`（*CLK_PER*）に対する 分周比として機能する。

$$ Period = \frac{BAUD}{32} $$

$$ Freq = \frac{CLK_{PER} \times 32 }{BAUD} $$

|  BAUD | Period |
| ----: | -----: |
|    64 |    1/2 |
|    96 |    1/3 |
|   128 |    1/4 |
|   256 |    1/8 |
|     : |      : |
| 16384 |  1/512 |
| 32768 | 1/1024 |
|     0 | 1/2048 |

- `RXMODE_NORMAL`、`RXMODE_CLK2X` の別に関わらず、生成される周波数は同一。これは USART 目標ボーレートに対して、標準速（`RXMODE_NORMAL`）の 8倍、倍速（`RXMODE_CLK2X`）の 4倍に等しい。
- 有効な最小値は`64`だが、`0`については`65536`として扱われる。
- 割り切れずに残った剰余は、次以降の発生パルスに対して、*CLK_PER* の粒度で均等に分散され、平均化される。
- `RXMODE_GENAUTO`および`RXMODE_LINAUTO`の場合は、自動採取により決定された周波数となる。

希少な USART 周辺機能ではあるが、この Hack は以下の用途を満たすことができる。

- 設定中の USART ボーレートを、外部から観測／測定することで正確に知ることができる。通電現示 LED の駆動（Duty比1:1）を兼ねても良い。
- TCA や TCB に代えて、CLK_PER/2 から CLK_PER/2048 範囲の、任意精度の周波数発生器／事象イベント発生器として利用できる。