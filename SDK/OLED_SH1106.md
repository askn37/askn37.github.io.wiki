# OLED_SH1106 クラスリファレンス

`SH1106`コントローラを用いたOLEDパネル(I2C)制御用の疑似コンソールクラス。
現状は 0.96インチ 128x64ピクセル 単色OLEDパネル用を横向きで使用する機能と
初期化インスタンスのみ提供されている。

> 疑似コンソールなのでピクセル直接描画は出来ない。ASCIIキャラクタ描画専用。

> `SSH1107`コントローラ用の実装は
[[OLEDディスプレイ（U119）キャラクタコンソール実演]](https://github.com/askn37/M5_Modules_lib/tree/main/examples/M5_OLED_Console)
を参照のこと。

> `SH1106`は内部的に132x64ピクセルぶんのGDDRAMを持っているが、
ここでは128x64ピクセルパネルを使用し両端2ピクセルが存在しない品種を対象にしている。

## 用例

```c
#include <OLED_SH1106_128x64.h>
OLED_SH1106_Class OLED = {Wire, moderndos_8x16_vh};

Wire.initiate(TWI_SM, false);

OLED.clear();

OLED.println(F("Hello World!"));
```

I2C通信速度は`TWI_SM`（100kbps）が標準だが
`TWI_FM`（400kbps）も選択可能。
低速対応も可能。

## \<OLED_SH1106_128x64.h\>

- [place of folder](https://github.com/askn37/MacroMicroAPI_lib/tree/main/src)

依存性：`<api/TWIM.h>` `<FontSets.h>`

class `OLED_SH1106_Class` を定義する。

### クラスインスタンス

```c
OLED_SH1106_Class OLED = {Wire, moderndos_8x16_vh};
```

初期化子の第1引数には`<api/TWIM.h>`の`TWIM`クラスインスタンスを、
第2引数には 8x16 ピクセルかつビットマップ方向が縦向きのモノクロフォントセットを指定する。

既定フォントセットはキャラクタコード`0x20`〜`0x7F`のグリフ集合と見做され、
1キャラクタ=16Bytesで、計1536Byte長が使用される。

### スクロール表示

既定では単に`OLED`へプリントしていけば、それはスクロールコンソール表示になる。
`\r`で仮想カーソル位置が行頭に復帰、
`\n`で新規改行、
16文字毎に行頭折返しで自動的にスクロールが進む。

```c
OLED.println(F("Hello World!"));
```

### 絶対位置表示

`clear(false)`メソッドで画面消去すると、以後は絶対位置表示モードになる。
仮想カーソルが画面表示外に移動しても自動スクロールはされない。
仮想カーソル位置は左上原点として`setPosition(X,Y)`で自由に設定できる。

```c
OLED.clear(false);
OLED.setPosition(0, 0).print(F("1st line"));
OLED.setPosition(0, 1).print(F("2nd line"));
```

4行分の画面があるので、仮想カーソルの`Y`は`3`まで指定可能。
上下方向の表示開始位置は`setScroll(Z)`メソッドで変更することができる。
`Z`には`0`から`63`が指定でき、ピクセル単位で調整できる。
これを使うと1ピクセル単位のスムーズスクロールができる。（画面上下はリング状に繋がっている）

```c
OLED.setPosition(0, 0).print(F("top view"));
OLED.setPosition(0, 3).print(F("end view"));

OLED.setScroll(0);  /* "top view" is top */
OLED.setScroll(48); /* "end view" is top */
```

> 128x32ピクセルパネルの場合、2行だけが表示されるが
内部的には4行分のメモリが保持されている。

特定の行だけをクリアするには`newLine(Y)`メソッドを使用する。

```c
OLDE.newLine(1);
```

絶対位置表示を止めてスクロール表示に戻すには`clear(true)`メソッドを実行する。

## デバイス制御

### OLED_SH1106_Class& disable (void)

OLEDパネルを消灯し、スリープ状態にする。
メソッドチェーン可能。
`disable`状態から復帰するには
`clear`または
`setContrast`を使用する。
スリープ中も通電されている限り表示RAM内容は保持される。

```c
OLED.disable();
```

> 画面スリープ中でも描画命令は反映される。

### OLED_SH1106_Class& clear (bool console_mode = true)

OLEDパネルを初期化し、表示内容をクリアする。
仮想カーソル位置は左上原点`(0,0)`に置かれる。
メソッドチェーン可能。
電源断状態からOLEDパネルを使用開始するには
最初にこのメソッドが使用されなければならない。

引数に`true`（省略時既定値）が指定されるとスクロール表示モードとなる。

引数に`false`が指定されると絶対位置表示モードになる。

```c
OLED.clear();
```

### OLED_SH1106_Class& setFlip (bool flip_mode = true)

OLEDパネルの表示向きを変更する。
引数が`false`（既定値）で正位置、`true`で180度逆位置になる。
メソッドチェーン可能。
90度回転することは出来ない。
左右反転（鏡像）表示は支援されない。

```c
OLED.setFlip(true);
```

### OLED_SH1106_Class& setRevesible (bool reverse_mode = true)

OLEDパネルの表示状態を変更する。
引数が`false`（既定値）で黒地に白（点灯）、`true`で白地に黒（消灯）となる。
メソッドチェーン可能。

点灯ドットが多いほど消費電力は増加する。

```c
OLED.setRevesible(true);
```

### OLED_SH1106_Class& setContrast (uint8_t \_contrast)

OLEDパネルの輝度を変更する。
`0`〜`255`が指定可能。
メソッドチェーン可能。
初期値は`128`（50%）

輝度が高いほど消費電力は増加する可能性がある。
またこのメソッドはOLEDパネルのスリープ状態を解除する。

```c
OLED.setContrast(128);
```

### OLED_SH1106_Class& setScroll (uint8_t \_offset)

OLEDパネルの表示開始位置を変更する。
`0`〜`64`が指定可能。
メソッドチェーン可能。

```c
OLED.setScroll(32);
```

> このメソッドは絶対位置表示モードにて機能し、
スクロール表示モードでは意図した結果とならない。

### OLED_SH1106_Class& setPosition (uint8_t \_x, uint8_t \_y)

仮想カーソル位置を指定位置に変更する。
メソッドチェーン可能。

```c
OLED.setPosition(0, 0).print(F("1st line"));
```

### OLED_SH1106_Class& drawTestPattern (uint8_t \_offset = 0)

OLEDパネル全面にテストパターンを表示する。
メソッドチェーン可能。

```c
OLED.drawTestPattern();
```

## フォント制御

### OLED_SH1106_Class& setFontSet (const uint8_t* \_ptr)

使用する既定フォントセット（キャラクタコード`0x20`〜`0x7F`の範囲：1536Bytes）を変更する。
指定するポインタは`PGMEM`を指していなければならない。
メソッドチェーン可能。

```c
OLED.setFontSet(moderndos_8x16_vh);
```

### OLED_SH1106_Class& setExtTableInROM (const uint8_t* \_ptr)

上位拡張フォントセット（キャラクタコード`0x80`〜`0xFF`の範囲：2048Bytes）を変更する。
指定するポインタは`PGMEM`を指していなければならない。
メソッドチェーン可能。

```c
OLED.setExtTableInROM(moderndos_8x16_vh);
```

> キャラクタコード`0x00`〜`0x0F`のグリフはこの範囲の後方に追加できる。

### OLED_SH1106_Class& setExtTableInRAM (void* \_ptr)

外字フォントセット（キャラクタコード`0x10`〜`0x1F`の範囲：256Bytes）を変更する。
指定するポインタは`データメモリ(RAM)`を指していなければならない。
メソッドチェーン可能。

```c
/* Global value */
static uint8_t extra_table[256] = {};

OLED.setExtTableInRAM(extra_table);
```

> 日本語漢字表示を行うには、漢字ROMからグリフを読み出し、RAMに書き、外部フォントセットとして描画する。
> 横倍角描画も同様。
> 縦倍角描画は2行に分けてこれを行う。

### OLED_SH1106_Class& setExtFont (uint8_t* \_ram_table, uint8_t \_c, uint8_t \_logic = OLED_SET)

グリフ合成ユーティリティ。
主に外字フォントセット領域へのグリフ合成に使用する。
メソッドチェーン可能。

```c
for (int i = 0; i < 16; i++) {
  OLED
    .setExtFont(&extra_table[i << 4], '@' + i, OLED_SET) /* Load ROM Font */
    .setExtFont(&extra_table[i << 4], '\x0', OLED_XOR)   /* Exor Mask */
  ;
}
```

第1引数には書き出されるデータメモリ（RAM）ポインタを渡す。
第2引数には読み出されるフォントセットのキャラクタコードを指定する。
ただし`0x20`未満はキャラクタではなく`塗りつぶし`と見做される。
第3引数には RAMに対する合成論理を指定する。

|合成指定|説明|
|-|-|
|OLED_SET|RAMにグリフをコピーする（既定値）
|OLED_OR|RAMにグリフをOR合成する
|OLED_AND|RAMにグリフをAND合成する
|OLED_XOR|RAMにグリフをXOR合成する

## 描画制御

### OLED_SH1106_Class& drawChar (uint8_t \_ax, uint8_t \_ay, uint8_t \_c);

指定カーソル絶対位置に直接指定キャラクタを描画する。
メソッドチェーン可能。
制御文字は解釈されないのでキャラクタコード`0x00`〜`0x0F`範囲も描画できる。

### OLED_SH1106_Class& newLine (uint8_t \_ay, bool \_scroll = false)

第1引数に指定した行の描画を消去する。
第2引数が`true`ならそれを画面最下行になるようスクロールする。
メソッドチェーン可能。

### size_t write (const uint8_t \_c)

### size_t write (const char* \_buffer, size_t \_length)

仮想カーソル位置に指定キャラクタを描画する。
描画したキャラクタ数を返す。メソッドチェーン不可。
以下の制御文字が解釈される。

|制御文字|説明|
|-|-|
|\b|仮想カーソルを左に1文字戻す。ただし画面左端から前行には戻らない。
|\r|仮想カーソルを画面左端の行頭に戻す。表示行中の描画は消されない。
|\n|仮想カーソルを次行に（真下に）移動する。移動先の行の描画は消去される。
|\f|現在の画面を消去し、仮想カーソルを左上原点に移動する。
|\t|仮想カーソルを次の水平タブ位置（4カラム単位）まで右に進める。移動範囲の描画は消されない。

### OLED_SH1106_Class& send (const uint8_t \_c)

### OLED_SH1106_Class& send (const char* \_buffer, size_t \_length)

`write`に同じだがメソッドチェーン可能。

### Print& print (...)

print文とその派生メソッドは[`<api/Print.h>`](https://github.com/askn37/askn37.github.io/wiki/Micro_API#apiprinth)を参照のこと。
