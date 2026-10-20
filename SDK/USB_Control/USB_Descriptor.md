# USB 記述子

- [AVR DU 系列の USB 周辺機能実装](USB_Peripheral)
- [USB 2.0 制御エニュメレーション](USB_Enumeration)
- [USB 記述子](USB_Descriptor) *本記事*

## GET_DESCRIPTOR

この 装置要求は、さまざまな構成記述子（ディスクリプタ）の返答を要求する。USB エニュメレーションの根幹。EP0_SETUP の `wValue` に記述子種別と指示指標番号、`wIndex` に 0または言語ID、`wLength` に返却すべき `DATA`長が格納されている。

`wLength` は、実際の 装置構成記述子 の大きさも少ないことがありうる。その際は 装置構成記述子 の先頭から、指定された長さだけを返答しなければならない。

```cpp
if (bRequest == USB_REQ_GetDescriptor) {  /* 0x06 */
  size_t _length = (size_t)memcpy_descriptor(&EP0_IN_BUFF, EP0_SETUP.wValue);
  EP0_IN.CNT = EP0_SETUP.wLength < _length ? EP0_SETUP.wLength : _length;
  EP0_IN_flush();
}
```

`wValue` は、上位バイトに 記述子種別、下位バイトに その記述子に対する 指標番号 が格納されている。

| Bit  | Selector   | Description                                       |
| ---- | ---------- | ------------------------------------------------- |
| 15-8 | 記述子種別 | [bDescriptorType](USB_Descriptor#bdescriptortype) |
| 7-0  | 指標番号   | [iConfiguration](#iconfiguration) etc.            |

すべての記述子（ディスクリプタ構造体）の先頭 2バイトは、常に以下の情報を持つ。故に `bLength` の最小値は 2である。ホストはこの `bLength` を読み取って、2回目の [GET_DESCRIPTOR](USB_Descriptor#get_descriptor) 要求で 記述子全体を求める。

| Ofs | Size | Field                               | Type | Description            |
| --- | ---- | ----------------------------------- | ---- | ---------------------- |
| 0   | 1    | bLength                             | 数値 | 記述子全体長 0x02-0xFF |
| 1   | 1    | [bDescriptorType](#bdescriptortype) | 定数 | 記述子種別値           |

- `bLength` が固定長の列挙子であるなら [GET_DESCRIPTOR](USB_Descriptor#get_descriptor) 要求は 1回で求まる。そうでなければ長さ不定なので、2回の [GET_DESCRIPTOR](USB_Descriptor#get_descriptor) 要求で求められる。

## bDescriptorType

記述子種別値 には以下の種類がある。一般に 0x01,0x02,0x04,0x05 の対応は必須。

| bDescriptorType | Type                                                                                  | bLength | Description             |
| --------------- | ------------------------------------------------------------------------------------- | ------- | ----------------------- |
| 0x01            | [DEVICE](#装置記述子-device-descriptor)                                               | 18      | 必須                    |
| 0x02            | [CONFIGURATION](#構成記述子-configuration-descriptor)                                 | 9       | ひとつ以上必須          |
| 0x03            | [STRING](#文字列記述子-string-descriptor)                                             |         | 任意                    |
| 0x04            | [INTERFACE](#インターフェース記述子-interface-descriptor)                             | 9       | ひとつ以上必須          |
| 0x05            | [ENDPOINT](#エンドポイント記述子-endpoint-descriptor)                                 | 7       | エンドポイント0以外必須 |
| 0x06            | [DEVICE_QUALIFIER](#構成修飾記述子-device-qualifier-descriptor)                       |         | Hi-Speed (USB 2.0 のみ) |
| 0x07            | OTHER_SPEED_CONFIGURATION                                                             |         | Hi-Speed (USB 2.0 のみ) |
| 0x08            | INTERFACE_POWER                                                                       |         | (Deprecated)            |
| 0x09            | OTG                                                                                   |         | OTG サポート            |
| 0x0B            | [INTERFACE_ASSOCIATION](#インターフェース関連記述子-interface-association-descriptor) |         | IAD サポート            |
| 0x0F            | BOS                                                                                   |         | USB 2.1 以降            |
| 0x10            | DEVICE_CAPABILITY                                                                     |         | USB 2.1 BOS             |
| 0x30            | SUPERSPEED_USB_ENDPOINT_COMPANION                                                     |         | USB 3.0 Super-Speed     |

- 例えば DFU（*Device Firmware Update*）プロトコルは エンドポイント0 だけで実装されるため、エンドポイント記述子を実装していない。
- USB 2.0 の場合、Low/Full-Speed 装置であっても DEVICE_QUALIFIER 記述子は呼ばれるため、応答を返す必要がある。

0x20 以降は クラス固有定義（Class-Specific）で、[bDeviceClass](#bdeviceclass) と組み合わせることで同じ種別値が使い回される。

| Class | bDescriptorType | Type                                                |
| ----- | --------------- | --------------------------------------------------- |
| HID   | 0x21            | [HID](#HID記述子-human-interface-device-descriptor) |
|       | 0x22            | [HID_REPORT](#HID報告記述子-hid-report-descriptor)  |
|       | 0x23            | HID_PHYSICAL                                        |
| CS    | 0x21            | CS_DEVICE                                           |
|       | 0x22            | CS_CONFIGURATION                                    |
|       | 0x23            | CS_STRING                                           |
|       | 0x24            | CS_INTERFACE                                        |
|       | 0x25            | CS_ENDPOINT                                         |
| HUB   | 0x29            | HUB                                                 |

- BOS - *Binary Device Object Store*
- CDC - *Communication Device Class*
- ECN - *Engineering Change Notice*
- HID - *Human Interface Device*
- IAD - *Interface Association Descriptor*
- OTG - *USB On-The-Go*
- UAC - *USB Audio Class*
- UVC - *USB Video Class*

## 装置記述子 Device Descriptor

この記述子は USB装置全体の基本情報を表明し、列挙子木の根として ただひとつが定義される。`bDescriptorType`は 0x01。`bLength`は 18バイト（0x12）固定。

| Ofs | Size | Field                                                  | Type           | Description                        |
| --- | ---- | ------------------------------------------------------ | -------------- | ---------------------------------- |
| 0   | 1    | bLength                                                | 数値           | 記述子全体長（0x12）               |
| 1   | 1    | [bDescriptorType](#bdescriptortype)                    | 定数           | 記述子種別値（0x01）DEVICE         |
| 2   | 2    | [bcdUSB](#bcdusb)                                      | BCD            | 装置が適合する USB版番号           |
| 4   | 1    | [bDeviceClass](#bdeviceclass)                          | クラス符号     | USB協会で規約された基本クラス符号  |
| 5   | 1    | [bDeviceSubClass](#bdevicesubclass)                    | 補助クラス符号 | USB協会で規約された補助クラス符号  |
| 6   | 1    | [bDeviceProtocol](#bdeviceprotocol)                    | 規約符号       | USB協会で規約された規約符号        |
| 7   | 1    | [bMaxPacketSize](#bmaxpacketsize)                      | 数値           | エンドポイント0のデータ長          |
| 8   | 2    | [idVendor](#idvendor_idproduct)                        | 識別符号       | USB協会定義の供給者識別符号（VID） |
| 10  | 2    | [idProduct](#idvendor_idproduct)                       | 識別符号       | 供給者定義の製品識別符号（PID）    |
| 12  | 2    | [bcdDevice](#bcddevice)                                | BCD            | 装置版番号                         |
| 14  | 1    | [iManufacturer](#imanufacturer-iproduct-iserialnumber) | 指標番号       | 製造者識別記述を指す指標番号       |
| 15  | 1    | [iProduct](#imanufacturer-iproduct-iserialnumber)      | 指標番号       | 製品識別記述を指す指標番号         |
| 16  | 1    | [iSerialNumber](#imanufacturer-iproduct-iserialnumber) | 指標番号       | 製品通版記述を指す指標番号         |
| 17  | 1    | [bNumConfigurations](#bnumconfigurations)              | 数値           | 使用可能な構成記述数               |

### bcdUSB

4桁の BCD 値。リトルエンディアン。

| Version | Value  | Description   |
| ------- | ------ | ------------- |
| USB 1.0 | 0x0100 | （非推奨）    |
| USB 1.1 | 0x0101 | 1.0 Minor Fix |
| USB 2.0 | 0x0200 |               |
| USB 3.0 | 0x0300 |               |

- USB 1.1 は、従前の曖昧な仕様の厳格化を図っただけなので、実質 1.0 と変わりがない。
- USB 2.1 は、UVC 仕様の改善や Microsoft 独自拡張の公知を含んだりするが、版番号は 0x200 で変わらない。
- AVR DU系統では USB 2.0 を名乗れば問題ない。ソフトウェア的に USB 1.1 を名乗っても構わないが、エンドポイントペイロード長 [wMaxPacketSize](#wmaxpacketsize) が制限される。

### bDeviceClass

予約値の 0x00 と 0xFF 以外は、USB協会によって予約されている。ベンダー固有符号 は OS標準ドライバ以外を必要とすることを示す。

基本クラス符号／補助クラス符号／規約符号の組み合わせは [USB-IF Defined Class Codes](https://www.usb.org/defined-class-codes) を参照。

| bDeviceClass | Descriptor | Description                                                       |
| ------------ | ---------- | ----------------------------------------------------------------- |
| 0x00         | Device     | インタフェース記述子の [bInterfaceClass](#binterfaceclass) に依存 |
| 0x01         | Interface  | USB Audio Class (UAC)                                             |
| 0x02         | Both       | Communication Device Class (CDC)                                  |
| 0x03         | Interface  | Human Interface Device Class (HID)                                |
| 0x05         | Interface  | Physical                                                          |
| 0x06         | Interface  | Still Imaging                                                     |
| 0x07         | Interface  | Printer                                                           |
| 0x08         | Interface  | Mass Storage/SCSI Class (MDC)                                     |
| 0x09         | Device     | HUB Class (HUB)                                                   |
| 0x0A         | Interface  | Communications-Data (CDC)                                         |
| 0x0B         | Interface  | Smart Card                                                        |
| 0x0D         | Interface  | Content Security                                                  |
| 0x0E         | Interface  | USB Video Class (UVC)                                             |
| 0x0F         | Interface  | Personal Healthcare                                               |
| 0x10         | Intreface  | Audio/Video Devices                                               |
| 0x11         | Device     | Billboard Device Class (BDC)                                      |
| 0x12         | Intreface  | USB Type-C Bridge Class                                           |
| 0x13         | Intreface  | USB Bulk Display Protocol Device Class                            |
| 0x14         | Intreface  | MCTP over USB Protocol Endpoint Device Class                      |
| 0x3C         | Intreface  | I3C Device Class                                                  |
| 0xDC         | Both       | Diagnostic Device                                                 |
| 0xE0         | Intreface  | Wireless Controller                                               |
| 0xEF         | Both       | Miscellaneous                                                     |
| 0xFE         | Intreface  | Application Specific (DFU etc)                                    |
| 0xFF         | Both       | ベンダー固有クラス符号                                            |

- クラス符号 0x00 は、インタフェース記述子の [bInterfaceClass](#binterfaceclass) を参照することを指定する。
- クラス符号 0xFF は、ベンダー固有クラス符号であって、専用のドライバによって制御されることを示す。

### bDeviceSubClass

予約値の 0x00 と 0xFF 以外は、USB協会によって予約されている。ベンダー固有符号 は OS標準ドライバ以外を必要とすることを示す。

| bDeviceClass | Name      | Description                                                           |
| ------------ | --------- | --------------------------------------------------------------------- |
| 0x00         | undefined | インタフェース記述子 [bInterfaceSubClass](#binterfacesubclass) に依存 |
| 0xFF         | VENDOR    | ベンダー固有補助クラス符号                                            |

- 補助クラス符号 0x00 は、インタフェース記述子の [bInterfaceSubClass](#binterfacesubclass) を参照することを指定する。
- 補助クラス符号 0xFF は、ベンダー固有補助クラス符号であって、専用のドライバによって制御されることを示す。

### bDeviceProtocol

予約値の 0x00 と 0xFF 以外は、USB協会によって予約されている。ベンダー固有符号 は OS標準ドライバ以外を必要とすることを示す。

| bDeviceClass | Name      | Description                                                           |
| ------------ | --------- | --------------------------------------------------------------------- |
| 0x00         | undefined | インタフェース記述子 [bInterfaceProtocol](#binterfaceprotocol) に依存 |
| 0xFF         | VENDOR    | ベンダー固有プロトコル符号                                            |

- 補助クラス符号 0x00 は、インタフェース記述子の [bInterfaceProtocol](#binterfaceprotocol) を参照することを指定する。
- 補助クラス符号 0xFF は、ベンダー固有規約符号であって、専用のドライバによって制御されることを示す。

### bMaxPacketSize

エンドポイント0 のデータ長を指定する。[bcdUSB](#bcdusb) の記述によって許される最大値が異なる。

| bcdUSB      | Value      |
| ----------- | ---------- |
| 0x01xx      | 8          |
| 0x0200 以上 | 8,16,32,64 |

- エンドポイント0 については、実装されることが絶対条件なのでこれ以外の設定は必要とされず、対応するエンドポイント記述子も存在しない。

### idVendor / idProduct

いずれも 16ビット無符号整数。一般にこの組は、ベンダー固有ドライバの読み込み識別符号と認識される。

### bcdDevice

任意の 2桁の BCD値。OS標準ドライバからは、OSの装置プロパティに表示する以上の役割はない。

### iManufacturer / iProduct / iSerialNumber

いずれも特定の [文字列記述子](#文字列記述子-string-descriptor) を示す指標番号（Index）で、未使用なら 0x00 とする。採番は 0x00 以外は実装都合で良く、必ずしも連番である必要はない。

### bNumConfigurations

0x01 以上の、装置で支援される 構成記述子の数。普通は 0x00 ではありえない。

## 構成記述子 Configuration Descriptor

この記述子は 装置記述子の下位に連なる列挙子木の枝葉として ひとつ以上が定義される。`bDescriptorType` は 0x02。`bLength`は 9バイト（0x09）固定。

装置記述子は全体でひとつしか存在できないが、構成記述子は複数持つことができる。それぞれが異なるインタフェース記述子（とエンドポイント記述子）をまとめることができ、異なる電力形態を定義することができる。

- しかしながら現実的には複数の構成記述子を持つ実装需要はそう多くなく、単一の構成記述子と複数のインタフェース記述子の組を持つことがほとんどだろう。数少ない需要には、複数のアップストリームポートを持つ KVM や OTG 機器がありうる。

| Ofs | Size | Field                                       | Type       | Description                              |
| --- | ---- | ------------------------------------------- | ---------- | ---------------------------------------- |
| 0   | 1    | bLength                                     | 数値       | 記述子全体長（0x09）                     |
| 1   | 1    | [bDescriptorType](#bdescriptortype)         | 定数       | 記述子種別値（0x02）CONFIGURATION        |
| 2   | 2    | [wTotalLength](#wtotallength)               | 数値       | この構成に含まれる全記述子の総バイト数   |
| 4   | 1    | [bNumInterfaces](#bnuminterfaces)           | 数値       | この構成に含まれるインターフェース数     |
| 5   | 1    | [bConfigurationValue](#bconfigurationvalue) | 数値       | この構成を特定する指標番号               |
| 6   | 1    | [iConfiguration](#iconfiguration)           | 指標番号   | この記述子を説明する文字列記述子指標番号 |
| 7   | 1    | [bmAttributes](#bmattributes)               | ビット定義 | （後述）                                 |
| 8   | 1    | [bMaxPower](#bmaxpower)                     | 数値       | 2mA単位の最大要求電流（0x01-0xFA）       |

### wTotalLength

この構成に含まれる全記述子の総バイト数。つまり *General Configuration Descriptor* 全体構成要求（GCD）で必要になるバイト長。これには 装置記述子 は含まれない。分からなければ 0を書く。

この値が設定されている場合、*General Configuration Descriptor* 全体構成要求（GCD）が生じる場合がありうる。この場合この構成に含まれる（つまり装置記述子を除く）全ての インタフェース記述子、エンドポイント記述子を、構成記述子 の後方にまとめて連結して一回で転送することができ、エニュメレーションが効率化される。これに含まれない（文字列等の）記述子、あるいは GCD に含めても認識されなかった記述子は、あとから個別に要求されることになる。逆にこの要求でないとホストに通知できない種別の記述子もありうる。この GCD 要求は `bLength` に代えて `wTotalLength` が `EP0_SETUP.wLength` に示されていることで区別できる。（`bLength < wLength`）

- つまり最大効率のエニュメレーションは、*Set Address* 指令、*Device Descriptor* 装置要求、*Configuration Descriptor* 構成の先頭 4バイト要求、*General Configuration Descriptor* 全体構成要求で完了する。

### bNumInterfaces

この構成に含まれるインターフェース記述子の数。普通は 0x00 ではありえない。

### bConfigurationValue

この構成を特定する指標番号。採番は 0x00 以外は実装都合で良い。

指標番号は必ずしも連番である必要はない。例えば [bDescriptorType](#bdescriptortype) や [bString](#bstring) で使用されない空番に指標番号を割り当てると、すべての記述子を単一のアドレス参照テーブルで列挙して管理（memcpyで複写等）することが容易になる。

### iConfiguration

この構成を説明する識別記述を指す指標番号（Index）で、未使用なら 0x00 とする。実体は [文字列記述子](#文字列記述子-string-descriptor) で取得される。

### bmAttributes

この属性は、この構成の電力形態を表明する。対応する電力形態切替は 装置要求 [SET_FEATURE](USB_Enumeration#set_feature) で指定される。

| Bit | Selector      | Value | Description  |
| --- | ------------- | ----- | ------------ |
| 7   | BUS_POWERED   | 0/1   | バス給電対応 |
| 6   | SELF_POWERED  | 0/1   | 自己給電対応 |
| 5   | REMOTE_WAKEUP | 0/1   | 遠隔起動許可 |

### bMaxPower

USB 2.0 までは、装置の バス給電での最大要求電流を 2mA 単位で表明する。最小値は 0x01、最大値は（500mA 迄なので）0xFA である。

- あくまでも要求値であって、ホストから確実にそこまで供給される保証はない。途中に USBハブが介在していればなおさらである。
- USB 3.0 以降は 8mA 単位で指定するよう変更され、バス給電機器は 最大 900mA（0x70）まで要求可能。

## 文字列記述子 String Descriptor

この記述子は [iManufacturer,iProduct,iSerialNumber,](#imanufacturer-iproduct-iserialnumber)[iConfiguration,](#iconfiguration)[iInterface](#iinterface) 等から間接的に参照される。参照される指標番号は、0x00 については装置が 支援可能な 言語識別ID のカタログ要求となり、そうでなければ UTF-16 符号化文字列実体の要求となる。

### wLANGID

言語識別ID カタログ（文字列記述子指標番号0）は、ひとつ以上の [wLANGID](#wlangid) を格納する。

| Ofs  | Size | Field                               | Type       | Description                |
| ---- | ---- | ----------------------------------- | ---------- | -------------------------- |
| 0    | 1    | bLength                             | 数値       | 記述子全体長（2n+2）       |
| 1    | 1    | [bDescriptorType](#bdescriptortype) | 定数       | 記述子種別値（0x03）STRING |
| 2    | 2    | [wLANGID[0]](#wlangid)              | 言語識別ID | 支援する言語番号0の識別ID  |
| ...  | ..   | ...                                 | ...        | ...                        |
| 2n+2 | 2    | [wLANGID[n]](#wlangid)              | 言語識別ID | 支援する言語番号nの識別ID  |

| wLANGID | Description       |
| ------- | ----------------- |
| 0x0409  | 英語（米国）      |
| 0x0411  | 日本語            |
| 0x04FF  | HIDデータ記述子用 |
| 0xF0FF  | HID供給者定義1    |
| 0xF4FF  | HID供給者定義2    |
| 0xF8FF  | HID供給者定義3    |
| 0xFEFF  | HID供給者定義4    |

### bString

符号化文字列（文字列記述子指標番号0以外）には、UTF-16 で符号化された文字列を格納する。符号化された 1文字は常に 2バイトなので、必ず 2の倍数長となる。

| Ofs | Size | Field                               | Type   | Description                |
| --- | ---- | ----------------------------------- | ------ | -------------------------- |
| 0   | 1    | bLength                             | 数値   | 記述子全体長（2n+2）       |
| 1   | 1    | [bDescriptorType](#bdescriptortype) | 定数   | 記述子種別値（0x03）STRING |
| 2   | 2n   | [bString](#bstring)                 | UTF-16 | 符号化された文字列         |

選択されるべき言語識別ID は、`EP0_SETUP.wIndex` で指定される。言語識別ID カタログ で ただ一種の [wLANGID](#wlangid)（普遍的には 0x0409）を支援するのなら無視して良い。

指標番号は 常に 0x00 以外となるが、必ずしも連番である必要はない。例えば [bDescriptorType](#bdescriptortype) や [bConfigurationValue](#bconfigurationvalue) で使用されない空番に指標番号を割り当てると、すべての記述子を単一のアドレス参照テーブルで列挙して管理することが容易になる。

## インターフェース記述子 Interface Descriptor

この記述子は 構成記述子の下位に連なる列挙子木の枝葉として ひとつ以上が定義される。`bDescriptorType` は 0x04。`bLength`は 9バイト（0x09）固定。

| Ofs | Size | Field                                     | Type           | Description                                    |
| --- | ---- | ----------------------------------------- | -------------- | ---------------------------------------------- |
| 0   | 1    | bLength                                   | 数値           | 記述子全体長（0x09）                           |
| 1   | 1    | [bDescriptorType](#bdescriptortype)       | 定数           | 記述子種別値（0x04）INTERFACE                  |
| 2   | 1    | [bInterfaceNumber](#binterfacenumber)     | 数値           | インターフェース番号                           |
| 3   | 1    | [bAlternateSetting](#balternatesetting)   | 数値           | 代替インタフェース番号                         |
| 4   | 1    | [bNumEndpoints](#bnumendpoints)           | 数値           | このインタフェースで使用されるエンドポイント数 |
| 5   | 1    | [bInterfaceClass](#binterfaceclass)       | クラス符号     | USB協会で規約されたクラス符号                  |
| 6   | 1    | [bInterfaceSubClass](#binterfacesubclass) | 補助クラス符号 | USB協会で規約された補助クラス符号              |
| 7   | 1    | [bInterfaceProtocol](#binterfaceprotocol) | 規約符号       | USB協会で規約された規約符号                    |
| 8   | 1    | [iInterface](#iinterface)                 | 指標番号       | この記述子を説明する文字列記述子指標番号       |

### bInterfaceNumber

このインターフェース記述子の指標番号を表す。0x00 ではありえない。採番は必ずしも連番である必要はない。

### bAlternateSetting

このインターフェース記述子に代えて、代替可能な記述子を示す指標番号。0x00 とすると代替選択不可となる。

### bNumEndpoints

このインタフェースで使用されるエンドポイントの数。普通は 0x00 ではありえないが、例外もある。

### bInterfaceClass

[bDeviceClass](#bdeviceclass) を参照。

### bInterfaceSubClass

[bDeviceSubClass](#bdevicesubclass) を参照。

### bInterfaceProtocol

[bDeviceProtocol](#bdeviceprotocol) を参照。

### iInterface

このインタフェース記述子を説明する識別記述を指す指標番号（Index）で、未使用なら 0x00 とする。実体は [文字列記述子](#文字列記述子-string-descriptor) で取得される。

## エンドポイント記述子 Endpoint Descriptor

この記述子は 構成記述子の下位に連なる列挙子木の枝葉として ひとつ以上が定義される。`bDescriptorType` は 0x05。`bLength`は 7バイト（0x07）固定。

| Ofs | Size | Field                                 | Type       | Description                      |
| --- | ---- | ------------------------------------- | ---------- | -------------------------------- |
| 0   | 1    | bLength                               | 数値       | 記述子全体長（0x07）             |
| 1   | 1    | [bDescriptorType](#bdescriptortype)   | 定数       | 記述子種別値（0x05）ENDPOINT     |
| 2   | 1    | [bEndpointAddress](#bendpointaddress) | ビット定義 | （後述）                         |
| 3   | 1    | [bmAttributes](#bmattributes)         | ビット定義 | （後述）                         |
| 4   | 2    | [wMaxPacketSize](#wmaxpacketsize)     | 数値       | このエンドポイントのペイロード長 |
| 6   | 1    | [bInterval](#binterval)               | 数値       | エンドポイント調査間隔           |

### bEndpointAddress

このエンドポイントの番号と方向を指示する。[標準エンドポイント要求](USB_Enumeration#標準エンドポイント要求-standard-endpoint-request) の `wIndex` 下位バイトに反映される。

| Bit | Selector | Value | Description        |
| --- | -------- | ----- | ------------------ |
| 7   | 転送方向 | 0     | ホスト⇨装置（OUT） |
|     |          | 1     | 装置⇨ホスト（IN）  |
| 6-4 | 予約     | 0     |                    |
| 3-0 | EP番号   | 0-15  |                    |

- EP0 用の エンドポイント記述子 は不要。
- AVR DU系統のエンドポイント仮想レジスタ群アドレスとは、上下ニブルを入れ換えることで一致する。

### bmAttributes

このエンドポイントの性質を通知する。等時（Isochronous）転送用のみ、Bit[5-2] を使用する。

| Bit | Selector | Value | Description         |
| --- | -------- | ----- | ------------------- |
| 7,6 | 予約     | 0     |                     |
| 5,4 | 使用種別 | 11    | 予約                |
|     |          | 10    | 明示的逆走EP        |
|     |          | 01    | 暗黙的逆走EP        |
|     |          | 00    | 通常EP              |
| 3,2 | 同期種別 | 11    | 同期                |
|     |          | 10    | 適応                |
|     |          | 01    | 非同期              |
|     |          | 00    | 同期なし            |
| 1,0 | 転送種別 | 01    | 等時（Isochronous） |

| Bit | Selector | Value | Description       |
| --- | -------- | ----- | ----------------- |
| 7-2 | 予約     | 0     |                   |
| 1,0 | 転送種別 | 11    | 割込（Interrupt） |
|     |          | 10    | 大量（Bulk）      |
|     |          | 00    | 制御（Control）   |

### wMaxPacketSize

当該エンドポイントの ペイロード長をバイト単位で指定する。Bit[10-0] が有効。エンドポイントの性質によって許される値が異なる。

| Type        | USB 3.0 SS | USB 2.0 HS | USB 1.1 FS | USB 1.1 LS |
| ----------- | ---------- | ---------- | ---------- | ---------- |
| Control     | 512        | 64         | 8,16,32,64 | 8          |
| Bulk        | 1023       | 512        | 8,16,32,64 | -          |
| Interrupt   | 0-1024     | 0-1024     | 0-64       | 8          |
| Isochronous | 0-1024     | 0-1024     | 0-1023     | -          |

- Bit[15-11] は予約されており、0とすべき。広帯域エンドポイント拡張仕様（USB 2.0 High-Speed, High Bandwidth Endpoint）で使用される。

### bInterval

当該エンドポイントが 割込 または 等時転送 である場合の、ホスト側からのポーリング間隔。速度によって粒度と計算方法が異なる。制御 または 大量転送では 使われないので常に 0を書く。

| Type        | Low-Speed   | Full-Speed           | High-Speed             |
| ----------- | ----------- | -------------------- | ---------------------- |
| Interrupt   | 10-255[1ms] | 1-255[1ms]           | 1-16 ⇨ 2のn-1乗[125us] |
| Isochronous | -           | 1-16 ⇨ 2のn-1乗[1ms] | 1-16 ⇨ 2のn-1乗[125us] |

| Isochronous | 1   | 2   | 3   | ... | 16      |
| ----------- | --- | --- | --- | --- | ------- |
| x 1ms (FS)  | 1   | 2   | 4   | ... | 32768   |
| x 1us (HS)  | 125 | 250 | 500 | ... | 4096000 |

さらにホストOS（特に Windows）のドライバによって、実際に適用されるポーリング間隔が丸め込まれる。

| Low-Speed | 0-15 | 16-35 | 36-255 |
| --------- | ---- | ----- | ------ |
| x 1ms     | 8    | 16    | 32 |

| Full-Speed | 1   | 2-3 | 4-7 | 8-15 | 16-31 | 32-255 |
| ---------- | --- | --- | --- | ---- | ----- | ------ |
| x 1ms      | 1   | 2   | 4   | 8    | 16    | 32     |

- https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/usbspec/ns-usbspec-_usb_endpoint_descriptor

## 構成修飾記述子 Device Qualifier Descriptor

この記述子は、装置の通信速度を変更できるときに要求される。`bDescriptorType` は 0x06。`bLength`は 10バイト（0x0A）固定。

現在選択されている速度そのままで通信を継続する（あるいは速度変更に対応しない）装置ではこれを無視して `ZLP`を返せば良い。記述子の内容は [装置記述子](#装置記述子-device-descriptor)に似ており、オフセット 8から 16の 9バイトが抜かれ、最後に予約バイトを付加している。

| Ofs | Size | Field                                     | Type           | Description                          |
| --- | ---- | ----------------------------------------- | -------------- | ------------------------------------ |
| 0   | 1    | bLength                                   | 数値           | 記述子全体長（0x0A）                 |
| 1   | 1    | [bDescriptorType](#bdescriptortype)       | 定数           | 記述子種別値（0x06）DEVICE_QUALIFIER |
| 2   | 2    | [bcdUSB](#bcdusb)                         | BCD            | 装置が適合する USB版番号             |
| 4   | 1    | [bDeviceClass](#bdeviceclass)             | クラス符号     | USB協会で規約された基本クラス符号    |
| 5   | 1    | [bDeviceSubClass](#bdevicesubclass)       | 補助クラス符号 | USB協会で規約された補助クラス符号    |
| 6   | 1    | [bDeviceProtocol](#bdeviceprotocol)       | 規約符号       | USB協会で規約された規約符号          |
| 7   | 1    | [bMaxPacketSize](#bmaxpacketsize)         | 数値           | エンドポイント0のデータ長            |
| 8   | 1    | [bNumConfigurations](#bnumconfigurations) | 数値           | 使用可能な構成記述数                 |
| 9   | 1    | Reserved                                  |                |                                      |

- この記述子は、*General Configuration Descriptor* 全体構成要求 に含めても認識されない。
- 装置の [bcdUSB](#bcdusb) とホストの既定バージョンと合わないときは、1回は要求されるとみなして良い。
- 実際の対応速度や実装は、[bNumConfigurations](#bnumconfigurations) で示される [構成記述子](#構成記述子-configuration-descriptor) 麾下の内容で決まる。

## インターフェース関連記述子 Interface Association Descriptor

この記述子（IAD）は、複数のインターフェース記述を束ね、ひと組の機能（Function）としてグループ化するために定義される。`bDescriptorType` は 0x0B。`bLength`は 8バイト（0x08）固定。

| Ofs | Size | Field                                   | Type           | Description                                         |
| --- | ---- | --------------------------------------- | -------------- | --------------------------------------------------- |
| 0   | 1    | bLength                                 | 数値           | 記述子全体長（0x08）                                |
| 1   | 1    | [bDescriptorType](#bdescriptortype)     | 定数           | 記述子種別値（0x0B）INTERFACE_ASSOCIATION           |
| 2   | 1    | [bFirstInterface](#bfirstinterface)     | 指標番号       | このIAD配下の 最初の インターフェース記述子指標番号 |
| 3   | 1    | [bInterfaceCount](#binterfacecount)     | 数値           | このIAD配下の インターフェース記述子 の個数         |
| 4   | 1    | [bFunctionClass](#bfunctionclass)       | 基本クラス符号 | この記述子の基本クラス符号                          |
| 5   | 1    | [bFunctionSubClass](#bfunctionsubclass) | 補助クラス符号 | この記述子の補助クラス符号                          |
| 6   | 1    | [bFunctionProtocol](#bfunctionprptpcol) | 規約符号       | この記述子の規約符号                                |
| 7   | 1    | [iFunction](#iFunction)                 | 指標番号       | この記述子を説明する文字列記述子指標番号            |

- この記述子は、CDC や Video+Audio といった複合装置を実装するのに必須。
- この記述子が ホストから認識されるには、[装置記述子](#装置記述子-device-descriptor) で、以下が指定されていなければならない。

| Device Descriptor Field             | Value                |
| ----------------------------------- | -------------------- |
| [bDeviceClass](#bdeviceclass)       | 0xEF (Miscellaneous) |
| [bDeviceSubClass](#bdevicesubclass) | 0x02 (Common Class)  |
| [bDeviceProtocol](#bdeviceprotocol) | 0x01 (IAD)           |

- *General Configuration Descriptor* 全体構成要求 では、[構成記述子](#構成記述子-configuration-descriptor) の次、かつ内包する [インターフェース記述子](#インターフェース記述子-interface-descriptor) より前に配置されなければならない。

### bFirstInterface

このIAD配下の 最初の インターフェース記述子指標番号。[bInterfaceNumber](#binterfacenumber) を参照。

### bInterfaceCount

このIAD配下の インターフェース記述子 の個数。[インターフェース記述子](#インターフェース記述子-interface-descriptor) を参照。

### bFunctionClass

この記述子の基本クラス符号。[bDeviceClass](#bdeviceclass) を参照。

### bFunctionSubClass

この記述子の補助クラス符号。[bDeviceSubClass](#bdevicesubclass) を参照。

### bFunctionProtocol

この記述子の規約符号。[bDeviceProtocol](#bdeviceprotocol) を参照。

### iFunction

このインタフェース記述子を説明する識別記述を指す指標番号（Index）で、未使用なら 0x00 とする。実体は [文字列記述子](#文字列記述子-string-descriptor) で取得される。

## HID記述子 Human Interface Device Descriptor

この記述子は、HID 装置で必要な 複数の従属クラス記述子 をグループ化するために定義される。`bDescriptorType` は 0x21。`bLength`は 少なくとも 9バイト。

| Ofs | Size | Field                                      | Type           | Description                           |
| --- | ---- | ------------------------------------------ | -------------- | ------------------------------------- |
| 0   | 1    | bLength                                    | 数値           | 記述子全体長（最短 0x09）        |
| 1   | 1    | [bDescriptorType](#bdescriptortype)        | 定数           | 記述子種別値（0x21）HID               |
| 2   | 2    | [bcdHID](#bcdhid)                          | BCD            | BCD表現の HID版番号                   |
| 4   | 1    | [bCountryCode](#bcountrycode)              | 数値           | 地域固有デバイスのための国識別番号    |
| 5   | 1    | [bNumDescriptors](#bnumdescriptors)        | 数値           | 従属クラス記述子 の個数 (n)           |
|     |      |                                            |                |                                       |
| 6   | 1    | [bDescriptorType[0]](#bdescriptortype)     | 従属クラス符号 | 従属クラス記述子[0]の種別             |
| 7   | 2    | [wDescriptorLength[0]](#wdescriptorlength) | 数値           | 従属クラス記述子[0]の長さ（バイト数） |
|     |      |                                            |                | （n回の繰り返し）                     |

### bcdHID

この項は BCD表現の HID版番号 を表す。規約では 1.11 しか知られていないので、慣習的に `0x0110` と書く。

### bCountryCode

この項は 地域固有デバイスのための国識別番号 を表す。[wLANGID](#wlangid) とは別物。国際電話局番号とも一致しない。通常は `0x00`（Not Supported）を書けば良い。

- [HID 仕様書 (Device Class Definition for HID)](https://www.usb.org/sites/default/files/documents/hid1_11.pdf) / PDF
- この項は現在では一般には使われておらず、OS側のキーマッピングが自動的に同調したりすることもない。せいぜい装置外装に何語が印字されているかをデバイスプロパティに示す程度である。

| bCountryCode | Description                         |
| ------------ | ----------------------------------- |
| 0x00         | Not Supported（特定国向けではない） |
| 0x0D         | 国際標準 (International - ISO)      |
| 0x0F         | 日本 / カタカナ (Japan - Katakana)  |
| 0x21         | 米国 (US)                           |
| 0x24-0xFF    | （予約）                            |

### bNumDescriptors

この記述子に連なる従属クラス記述子の個数を示す。少なくとも `0x01`。それ以上なら `bLength` は `bNumDescriptors x 3 + 6` バイトとする。

- とはいえ従属クラス記述子は 報告記述子（HID_REPORT）と 物理記述子（HID_PHYSICAL）の 2種類しかないので、普通 `bLength` は `0x09` か `0x0C` のどちらかになるだろう。
- しかし HID_PHYSICAL は現在では滅多に使われておらず、定義する理由もない。

### bDescriptorType

この項は従属クラス記述子の種別を表す。報告記述子（HID_REPORT）なら `0x22`、物理記述子（HID_PHYSICAL）なら `0x23` と書く。`wDescriptorLength` とペアで `bNumDescriptors` 回数ぶん繰り返すことができる。

### wDescriptorLength

この項は従属クラス記述子の長さをバイト数で表す。`bDescriptorType` とペアで `bNumDescriptors` 回数ぶん繰り返すことができる。

## HID報告記述子 HID Report Descriptor

この記述子（HID_REPORT）は、[HID記述子](#HID記述子-human-interface-device-descriptor) の従属クラス記述子で、通常の記述子（Descriptor）とは全く様式が異なる。

- ヘッダが存在しない。全長と従属クラス符号（`0x22`）は [HID記述子](#HID記述子-human-interface-device-descriptor) で指定される。
- この記述子内容は、まるごと HIDドライバで実装している "HIDレポートパーサー"に渡される。つまりスクリプト言語の一種。
- 複数の "アイテム" を列挙しただけの平坦な構造。最初はかならず "Usage Page" アイテムから始める。
- "アイテム" は 1,2,3,5バイト長で、1バイト目（Prefix Byte）には `bTag`、`bType`、`bSize`（後続バイト数）を含んでいる。これを "Short Item" と言う。後続バイト数は char、int、long 型変数に対応する。リトルエンディアン。符号の有無はアイテムに依存する。
- "Short Item" の `bType` は、0=Main、1=Global、2=Local 3=Reserved の区別。"Global Item" の効果は、それが打ち消されるまで有効。
- "Long Item" は 255バイトまでの ペイロードを持つことができる。

### Prefix Byte

"アイテム"の先頭バイトは、以下の みっつのビットフィールドを持つ。

| Bit[7-4] | [3,2] | [1,0] |
| -------- | ----- | ----- |
| bTag     | bType | bSize |

- `bTag` は "アイテム" の種類を示す。以下で説明されない設定値は予約値（未定義）である。
- `bType` は "アイテム" の種別を示す。"Main"、"Global"、"Local"、"Reserved" の 4種類がある。
- `bSize` は "Prefix Byte" に続く後続データバイト長を表す。後続バイト長 "0,1,2,4" を、"0,1,2,3" で表す。

| bSize | Description         |
| ----- | ------------------- |
| 00    | 後続データなし      |
| 01    | 1バイト後続（char） |
| 10    | 2バイト後続（int）  |
| 11    | 4バイト後続（long） |

### Main Items

"Main Item"には「データ型」と「非データ型」がある。

| bTag | bType | Item           | Type     | Description     |
| ---- | ----- | -------------- | -------- | --------------- |
| 1000 | 00    | Input          | Data     | 装置⇨ホスト入力 |
| 1001 | 00    | Output         | Data     | ホスト⇨装置出力 |
| 1010 | 00    | Collection     | Non-Data | グループ化開始  |
| 1011 | 00    | Feature        | Data     | 機能            |
| 1100 | 00    | End Collection | Non-Data | グループ化終了  |

- "Input"アイテムは、キー入力や タッチパネル座標等を ホストに通知するデータ形式を定義する。
- "Output"アイテムは、キーボードLED の点灯状態などを 装置に通知するデータ形式を定義する。
- "Feature"アイテムは、装置に送信可能な装置設定に関するデータ形式を定義する。

#### Data Type Bit Fields

データ型アイテムは、後続バイトの各ビットに以下の意味を持つ。

| Bit  | Value | Part             | Value | Part           | Description                         |
| ---- | ----- | ---------------- | ----- | -------------- | ----------------------------------- |
| 0    | 0     | Data             | 1     | Constant       | データ／定数値                      |
| 1    | 0     | Array            | 1     | Variable       | 配列／変数                          |
| 2    | 0     | Absolute         | 1     | Relative       | 絶対値／相対値                      |
| 3    | 0     | No Wrap          | 1     | Wrap           | ラップアラウンドしない／する        |
| 4    | 0     | Linear           | 1     | No Linear      | 線形性／非線形性                    |
| 5    | 0     | Preferred State  | 1     | No Preferred   | 非操作時に規定値へ戻る／戻らない    |
| 6    | 0     | No Null position | 1     | Null state     | 無意味な値を返さない／返す          |
| 7    | 0     | Non Volatile     | 1     | Volatile       | 不揮発性／揮発性（Inputでは未定義） |
| 8    | 0     | Bit Field        | 1     | Buffered Bytes | データはビット列／バイト列          |
| 31-9 |       | Reserved         |       | Reserved       |                                     |

- "Input"アイテムは後続データなしもありえる。
- 省略されたデータの既定値は `0` と見做される。従って `80` と `83 00 00 00 00` はいずれも "Input : 0" であると解釈される。

#### Usage Collection Type

"Collection" アイテムの後続 1バイトは、以下の意味を持つ。

| Value     | Collection Type               | Description            |
| --------- | ----------------------------- | ---------------------- |
| 0x00      | Physical (group of axes)      | 物理データ集合         |
| 0x01      | Application (mouse, keyboard) | アプリケーション解釈   |
| 0x02      | Logical (interrelated data)   | 相互関連データ集合     |
| 0x03      | Report                        | ReportID付きデータ集合 |
| 0x04      | Named Array                   | 名前付き配列           |
| 0x05      | Usage Switch                  | 用途変更               |
| 0x06      | Usage Modifier                | 用途修飾子             |
| 0x07-0x7F | Reserved                      |                        |
| 0x80-0xFF | Vendor-defined                |                        |

- "Collection"アイテムは "End Collection"アイテムが出現するまでのアイテムを グループ化する。これは入れ子にすることができる。これは記述子内に少なくとも ひとつ以上定義される。
- "End Collection" は後続バイトを持たない。

### Global Items

| bTag | bType | Item             | Description                                                  |
| ---- | ----- | ---------------- | ------------------------------------------------------------ |
| 0000 | 01    | Usage Page       | Usage ID の上位16ビット（符号なし整数）                      |
| 0001 | 01    | Logical Minimum  | 論理単位の最小値                                             |
| 0010 | 01    | Logical Maximum  | 論理単位の最大値                                             |
| 0011 | 01    | Physical Minimum | 物理範囲の最小値                                             |
| 0100 | 01    | Physical Maximum | 物理範囲の最大値                                             |
| 0101 | 01    | Unit Exponent    | 10を底とする単位指数                                         |
| 0110 | 01    | Unit             | 単位定義                                                     |
| 0111 | 01    | Report Size      | Report のビット粒度での大きさ（符号なし整数）                |
| 1000 | 01    | Report ID        | Report ID（符号なし整数）                                    |
| 1001 | 01    | Report Count     | データフィールド長を表す符号なし整数                         |
| 1010 | 01    | Push             | グローバルアイテム状態テーブルのコピーをスタックに積む       |
| 1011 | 01    | Pop              | アイテム状態テーブルをスタックの最上位にある構造で置き換える |

- "Usage Page"アイテム は、"Usage"アイテム で指定する "Usage ID"の、省略時の上位 16ビットを補完（連結）する。つまり `00 FF == 0xFF00:nnnn` はベンダー定義の "Usage ID" となる。ただし "Usage"アイテムで 32ビットの完全な "Usage ID"を指定した場合はそちらを優先。
- "Minimum / Maximum"アイテムの指定値は（以下の例外を除き）符号付き整数と見做される。なので `FF` は符号拡張されて -1、`FF 00` は符号拡張されずに +255 と解釈される。
- "Minimum / Maximum"アイテムがいずれも 0以上の正数であるなら、符号なし整数と見做される。この場合 `FF` は符号拡張されずに +255 と解釈される。
- "Report ID"アイテムは、レポートデータのその位置に 指定した値をプレフィクスとして挿入する。ビットフィールド途中であればバイト境界へ ゼロパディングされる。
- "Report ID"は ゼロであってはならない。

#### 分解能換算

"Logical / Physical"アイテムは、分解能を定義する。例えば温度装置から 0〜999 が送られ、これを応用記述が 32〜212華氏度として受け取るなら "Logical Min,Max = 0,999"、"Physical Min,Max = 32,212" と表現する。

別の例：400dpi のマウスは、このように設定する。

| Item             | Value  |
| ---------------- | ------ |
| Logical Minimum  | -127   |
| Logical Maximum  | +127   |
| Physical Minimum | -3175  |
| Physical Maximum | +3175  |
| Unit Exponent    | -4     |
| Unit             | Inches |

```
Resolution = (127-(-127)) / ((3175-(-3175)) * 10e-4) = 400 counts per inch
```

### Unit Item

| Nibble | System             | 0x0_ | 0x1_       | 0x2_        | 0x3_           | 0x4_             |
| ------ | ------------------ | ---- | ---------- | ----------- | -------------- | ---------------- |
|        | Exponent           | 0    | 1          | 2           | 3              | 4                |
| 0      | System             | None | SI Linear  | SI Rotation | English Linear | English Rotation |
| 1      | Length             | None | Centimeter | Radians     | Inch           | Degrees          |
| 2      | Mass               | None | Gram       | Gram        | Slug           | Slug             |
| 3      | Time               | None | Seconds    | Seconds     | Seconds        | Seconds          |
| 4      | Temperature        | None | Kelvin     | Kelvin      | Fahrenheit     | Fahrenheit       |
| 5      | Current            | None | Ampere     | Ampere      | Ampere         | Ampere           |
| 6      | Luminous intensity | None | Candela    | Candela     | Candela        | Candela          |
| 7      | Reserved           | None | None       | None        | None           | None             |

- 上位ニブル `0x5_`から`0xE_` は予約。`0xF_` はベンダー用。

### Unit Exponent Item

"Unit Item"テーブルの続き。

| Nibble   | 0x5_ | 0x6_ | 0x7_ | 0x8_ | 0x9_ | 0xA_ | 0xB_ | 0xC_ | 0xD_ | 0xE_ | 0xF_ |
| -------- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| Exponent | 5    | 6    | 7    | -8   | -7   | -6   | -5   | -4   | -3   | -2   | -1   |

### Report Count

配列の場合、"Report Count" はレポートに含まれるコントロールの最大数を決定する。

```c
/* 例えば「同時に 3つのキーが押せる」「各フィールドが 1バイト」の場合 */
Report Size  : 8
Report Count : 3
```

可変ビットマップの場合、"Report Count" はレポートに含まれるコントロールの絶対数を決定する。

```c
/* 例えば「8つのボタン」「各フィールドが 1ビット」の場合 */
Report Size  : 1
Report Count : 8
```

### Local Items

| bTag | bType | Item               | Description                                      |
| ---- | ----- | ------------------ | ------------------------------------------------ |
| 0000 | 10    | Usage              | Usage ID（符号なし整数）                         |
| 0001 | 10    | Usage Minimum      | 配列／ビットマップの初期使用法                   |
| 0010 | 10    | Usage Maximum      | 配列／ビットマップに関連付けられた終了時の使用法 |
| 0011 | 10    | Designator Index   | 指定子指標番号                                   |
| 0100 | 10    | Designator Minimum | 開始指定子指標                                   |
| 0101 | 10    | Designator Maximum | 終了指定子指標                                   |
| 0110 | 10    | String Index       | 文字列記述指標番号                               |
| 1000 | 10    | String Minimum     | 文字列記述開始指標番号                           |
| 1001 | 10    | String Maximum     | 文字列記述終了指標番号                           |
| 1010 | 10    | Delimiter          | ローカル項目の開始(0)または終了(1) |

### Long Item

"Prefix Byte" は必ず `0xFE`。

| bTag | bType | bSize | Item Description |
| ---- | ----- | ----- | ---------------- |
| 1111 | 11    | 10    | Long Item        |   

そのあとに `bDataSize`、`bLongitemTag`、任意長（`bDataSize`）のデータバイトが続く。

| 0           | 1         | 2            | 3-258           |
| ----------- | --------- | ------------ | --------------- |
| Prefix Byte | bDataSize | bLongitemTag | data[bDataSize] |

- `bLongitemTag`は定義されていないが、`0xF0-0xFF` はベンダーが定義できる。

### HID_REPORT Sample - 3-button Mouse

```
05 01  G Usage Page (Generic Desktop), ;Use the Generic Desktop Usage Page
09 02  L Usage (Mouse),  
A1 01  M Collection (Application), ;Start Mouse collection
09 01  L  Usage (Pointer),  
A1 00  M  Collection (Physical), ;Start Pointer collection
05 09  G   Usage Page (Buttons), 
19 01  L   Usage Minimum (01), 
29 03  L   Usage Maximum (03), ;3 Button
15 00  G   Logical Minimum (0),  
25 01  G   Logical Maximum (1), ;Fields return values from 0 to 1
95 03  G   Report Count (3),  ;Create three 1 bit fields (button 1, 2, & 3)
75 01  G   Report Size (1), 
81 02  M   Input (Data, Variable, Absolute), ;3 button bits 
95 01  G   Report Count (1), 
75 05  G   Report Size (5), ;Create 5 bit constant field
81 01  M   Input (Constant),   ;5 bit padding 
05 01  G   Usage Page (Generic Desktop), 
09 30  L   Usage (X),  
09 31  L   Usage (Y), 
15 81  G   Logical Minimum (-127),  
25 7F  G   Logical Maximum (127),  ;Fields return values from -127 to 127
75 08  G   Report Size (8),  
95 02  G   Report Count (2),   ;Create two 8 bit fields (X & Y position)
81 06  M   Input (Data, Variable, Relative), ;2 position bytes (X & Y) 
C0     M  End Collection,  ;Close Pointer collection
C0     M End Collection ;Close Mouse collection
```

### HID_REPORT Sample - EDBG (Full-Speed)

```
06 00 FF  G Usage Page : 0xFF00 (Vender-Specific)
09 01     L Usage : 1
A1 01     M Collection : 1 (Application)
15 00     G   Logical Minimum : 0
26 FF 00  G   Logical Maximum : 255
75 08     G   Report Size : 8
96 40 00  G   Report Count : 64
09 01     L   Usage : 1
81 02     M   Input : 2 (Variable)
96 40 00  G   Report Count : 64
09 01     L   Usage : 1
91 02     M   Output : 2 (Variable)
95 04     G   Report Count : 4
09 01     L   Usage : 1
B1 02     M   Feature : 2 (Variable)
C0        M End Collection
```

## 関連リンク

- [USB-IF Defined Class Codes](https://www.usb.org/defined-class-codes)
- [AVR329:USBファームウェア基本設計](https://avr.jp/user/AN/PDF/AVR329.pdf) / PDF
- [Microchip PIC & AVR Solutions](https://github.com/microchip-pic-avr-solutions) / Github
- [HID 仕様書 (Device Class Definition for HID)](https://www.usb.org/sites/default/files/documents/hid1_11.pdf) / PDF
