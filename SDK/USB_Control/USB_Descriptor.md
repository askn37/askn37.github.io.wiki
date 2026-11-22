# USB 記述子

- [AVR DU 系列の USB 周辺機能実装](USB_Peripheral)
- [USB 2.0 制御エニュメレーション](USB_Enumeration)
- [USB 記述子](USB_Descriptor) *本記事*
- USBクラス別詳細
  - [USB HIDクラス記述子](USB_HID_Class)
  - [USB CDC-ACMクラス記述子](USB_CDC_ACM)

## GET_DESCRIPTOR

この 装置要求は、さまざまな構成記述子（ディスクリプタ）の返答を要求する。USB エニュメレーションの根幹。EP0_SETUP の `wValue` に記述子種別と指示指標番号、`wIndex` に 0または言語ID、`wLength` に返却すべき `DATA`長が格納されている。

| Device Request                    | bmRequestType | bRequest | wValue              | wIndex        | wLength | Data     |
| --------------------------------- | ------------- | -------- | ------------------- | ------------- | ------- | -------- |
| [GET_DESCRIPTOR](#get_descriptor) | 1 00 00000    | 0x06     | 記述子種別/指標番号 | 0または言語ID | *       | 記述内容 |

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
| 15-8 | 記述子種別 | [bDescriptorType](#bdescriptortype) |
| 7-0  | 指標番号   | [iConfiguration](#iconfiguration) etc.            |

すべての記述子（ディスクリプタ構造体）の先頭 2バイトは、常に以下の情報を持つ。故に `bLength` の最小値は 2である。ホストはこの `bLength` を読み取って、2回目の [GET_DESCRIPTOR](USB_Descriptor#get_descriptor) 要求で 記述子全体を求める。

| Ofs | Size | Field                               | Type | Description            |
| --- | ---- | ----------------------------------- | ---- | ---------------------- |
| 0   | 1    | bLength                             | 数値 | 記述子全体長 0x02-0xFF |
| 1   | 1    | [bDescriptorType](#bdescriptortype) | 定数 | 記述子種別値           |

- `bLength` が固定長の列挙子であるなら [GET_DESCRIPTOR](USB_Descriptor#get_descriptor) 要求は 1回で求まる。そうでなければ長さ不定なので、2回の [GET_DESCRIPTOR](USB_Descriptor#get_descriptor) 要求で求められる。

### bDescriptorType

記述子種別値 には以下の種類がある。一般に 0x01,0x02,0x04,0x05 の対応は必須。

| bDescriptorType | Descriptor                                                                            | bLength | Description               |
| --------------- | ------------------------------------------------------------------------------------- | ------- | ------------------------- |
| 0x01            | [DEVICE](#装置記述子-device-descriptor)                                               | 18      | 必須                      |
| 0x02            | [CONFIGURATION](#構成記述子-configuration-descriptor)                                 | 9       | ひとつ以上必須            |
| 0x03            | [STRING](#文字列記述子-string-descriptor)                                             |         | 任意                      |
| 0x04            | [INTERFACE](#インターフェース記述子-interface-descriptor)                             | 9       | ひとつ以上必須            |
| 0x05            | [ENDPOINT](#エンドポイント記述子-endpoint-descriptor)                                 | 7       | エンドポイント0以外必須   |
| 0x06            | [DEVICE_QUALIFIER](#構成修飾記述子-device-qualifier-descriptor)                       |         | High-Speed (USB 2.0 のみ) |
| 0x07            | [OTHER_SPEED_CONFIGURATION](#別速度設定記述子-other-speed-configuration-descriptor)   |         | High-Speed (USB 2.0 のみ) |
| 0x08            | INTERFACE_POWER                                                                       |         | (Deprecated)              |
| 0x09            | OTG                                                                                   |         | OTG サポート              |
| 0x0B            | [INTERFACE_ASSOCIATION](#インターフェース関連記述子-interface-association-descriptor) |         | IAD サポート              |
| 0x0F            | BOS                                                                                   |         | USB 2.1 以降              |
| 0x10            | DEVICE_CAPABILITY                                                                     |         | USB 2.1 BOS               |
| 0x30            | SUPERSPEED_USB_ENDPOINT_COMPANION                                                     |         | USB 3.0 Super-Speed       |

- 例えば DFU（*Device Firmware Upgrade*）プロトコルは エンドポイント0 だけで実装されるため、エンドポイント記述子を実装していない。
- USB 2.0 の場合、Low/Full-Speed 装置であっても DEVICE_QUALIFIER 記述子は呼ばれるため、応答を返す必要がある。

0x20 以降は クラス固有要求（Class-Specific Request）で、[bDeviceClass](#bdeviceclass) と組み合わせることで同じ種別値が使い回される。

| Class | bDescriptorType | Class-Specific Request                                           |
| ----- | --------------- | ---------------------------------------------------------------- |
| HID   | 0x21            | [HID](USB_HID_Class#HID記述子-human-interface-device-descriptor) |
|       | 0x22            | [HID_REPORT](USB_HID_Class#HID報告記述子-hid-report-descriptor)  |
|       | 0x23            | HID_PHYSICAL                                                     |
| CS    | 0x21            | CS_DEVICE                                                        |
|       | 0x22            | CS_CONFIGURATION                                                 |
|       | 0x23            | CS_STRING                                                        |
|       | 0x24            | CS_INTERFACE                                                     |
|       | 0x25            | CS_ENDPOINT                                                      |
| HUB   | 0x29            | HUB                                                              |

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
|     |      |                                                        |                |                                    |
| 8   | 2    | [idVendor](#idvendor_idproduct)                        | 識別符号       | USB協会定義の供給者識別符号（VID） |
| 10  | 2    | [idProduct](#idvendor_idproduct)                       | 識別符号       | 供給者定義の製品識別符号（PID）    |
| 12  | 2    | [bcdDevice](#bcddevice)                                | BCD            | 装置版番号                         |
| 14  | 1    | [iManufacturer](#imanufacturer-iproduct-iserialnumber) | 指標番号       | 製造者識別記述を指す指標番号       |
| 15  | 1    | [iProduct](#imanufacturer-iproduct-iserialnumber)      | 指標番号       | 製品識別記述を指す指標番号         |
| 16  | 1    | [iSerialNumber](#imanufacturer-iproduct-iserialnumber) | 指標番号       | 製品通版記述を指す指標番号         |
| 17  | 1    | [bNumConfigurations](#bnumconfigurations)              | 数値           | 使用可能な構成記述数               |

- 初回は装置の正体が不明なので、まず Low-Speed 互換で 先頭 8バイトを要求し、[bcdUSB](#bcdusb) と [bMaxPacketSize](#bmaxpacketsize) を確認して再度先頭から 18バイト全体を要求しなおす ホスト実装が一般的と見られる。

### bcdUSB

4桁の BCD 値。リトルエンディアン。

| Version  | Value  | Description      |
| -------- | ------ | ---------------- |
| USB 1.0  | 0x0100 | （新規非推奨）   |
| USB 1.1  | 0x0101 | 1.0 Minor Fix    |
| USB 2.0  | 0x0200 |                  |
| USB 2.1  | 0x0201 | （BOS対応）      |
| USB 2.10 | 0x0210 | （3.0 backport） |
| USB 3.0  | 0x0300 |                  |

- USB 1.1 は、従前の曖昧な仕様の厳格化を図っただけなので、実質 1.0 と変わりがない。
- USB 2.1 と 2.10 は、公式規約としては実在しない。しかし USB 3.0 と互換性のある装置要求が可能な場合に表明するケースがある。実際に USB協会公式の [Mass Storage Bulk Only 1.0](https://usb.org/document-library/mass-storage-bulk-only-10) で用例が見られる。いわば隠しバージョン。
- AVR DU系統では USB 2.0 を名乗れば問題ない。ソフトウェア的に USB 1.1 を名乗っても構わないが、エンドポイントペイロード長 [wMaxPacketSize](#wmaxpacketsize) が制限される。

### bDeviceClass

予約値の 0x00 と 0xFF 以外は、USB協会によって予約されている。ベンダー固有符号 は OS標準ドライバ以外を必要とすることを示す。

基本クラス符号／補助クラス符号／規約符号の組み合わせは [USB-IF Defined Class Codes](https://www.usb.org/defined-class-codes) を参照。

| bDeviceClass | Target    | Description                                                       |
| ------------ | --------- | ----------------------------------------------------------------- |
| 0x00         | Device    | インタフェース記述子の [bInterfaceClass](#binterfaceclass) に依存 |
| 0x01         | Interface | USB Audio Class (UAC)                                             |
| 0x02         | Both      | Communication Device Class (CDC)                                  |
| 0x03         | Interface | Human Interface Device Class (HID)                                |
| 0x05         | Interface | Physical                                                          |
| 0x06         | Interface | Still Imaging (camera, scanner)                                   |
| 0x07         | Interface | Printer                                                           |
| 0x08         | Interface | Mass Storage/SCSI Class (MSD)                                     |
| 0x09         | Device    | HUB Class (HUB)                                                   |
| 0x0A         | Interface | Communications-Data (CDC)                                         |
| 0x0B         | Interface | Smart Card                                                        |
| 0x0D         | Interface | Content Security                                                  |
| 0x0E         | Interface | USB Video Class (UVC)                                             |
| 0x0F         | Interface | Personal Healthcare                                               |
| 0x10         | Intreface | Audio/Video Devices                                               |
| 0x11         | Device    | Billboard Device Class (BDC)                                      |
| 0x12         | Intreface | USB Type-C Bridge Class                                           |
| 0x13         | Intreface | USB Bulk Display Protocol Device Class                            |
| 0x14         | Intreface | MCTP over USB Protocol Endpoint Device Class                      |
| 0x3C         | Intreface | I3C Device Class                                                  |
| 0xDC         | Both      | Diagnostic Device                                                 |
| 0xE0         | Intreface | Wireless Controller                                               |
| 0xEF         | Both      | Miscellaneous                                                     |
| 0xFE         | Intreface | Application Specific (DFU etc)                                    |
| 0xFF         | Both      | ベンダー固有クラス符号                                            |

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

- Full-Speed 以上は必ず 64 とする。
- エンドポイント0 については、実装されることが絶対条件なのでこれ以外の設定は必要とされず、対応するエンドポイント記述子も存在しない。

### idVendor / idProduct

いずれも 16ビット無符号整数。一般にこの組は、ベンダー固有ドライバの読み込み識別符号と認識される。

- *Example のための 仮 Vender ID は定義されていない*。
- おそらく `0x0000` は USB協会 が予約している。公式リストでは空欄。
- `0xFFFF` はいちど発行されたが、後に OBSOLETE（廃止）を宣言された可能性がある。

- [USB ID Database](https://the-sz.com/products/usbid/)

### bcdDevice

任意の 2桁の BCD値。OS標準ドライバからは、OSの装置プロパティに表示する以上の役割はない。

### iManufacturer / iProduct / iSerialNumber

いずれも特定の [文字列記述子](#文字列記述子-string-descriptor) を示す指標番号（Index）で、未使用なら 0x00 とする。採番は 0x00 以外は実装都合で良く、必ずしも連番である必要はない。

- `iManufacturer` 文字列はたいてい `®️` の意味を含む。
- `iProduct` 文字列はたいてい `™️` の意味を含む。
- `iSerialNumber` 文字列は Mass Storage 装置は省略禁止かつ少なくとも 16進数（大文字）表記で 12桁以上を返さなければならない。

### bNumConfigurations

0x01 以上の、装置で支援される 構成記述子の数。普通 0x00 ではありえない。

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

この構成で定義されるすべての関連記述子の総バイト数。つまり [全般構成記述子](#全般構成記述子-general-configuration-descriptor)要求 で必要になるバイト長。これには（根となる）装置記述子 は含まれない。ゼロであるなら、全体構成要求 は発生しない。

### bNumInterfaces

この構成に含まれるインターフェース記述子の数。普通 0x00 ではありえない。

### bConfigurationValue

この構成を特定する指標番号。実装上は `0x00` 以上の連番が好んで使われるが、採番は `0x00` を含めて実装都合で良く、必ずしも連番である必要はない。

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

USB 2.0 までは、装置の バス給電での最大要求電流を 2mA 単位で表明する。最小値は `0x01`、最大値は（500mA 迄なので）`0xFA` である。

- あくまでも要求値であって、ホストから確実にそこまで供給される保証はない。途中に USBハブが介在していればなおさらである。
- 盲目的に最大値を書くべきではない。例えばバス給電 4ポート USBハブ経由で確実に動作が期待されるのは 100mA（`0x32`）以下だろう。
- USB 3.0 以降は 8mA 単位で指定するよう変更され、バス給電機器は 最大 900mA（0x70）まで要求可能。

## 全般構成記述子 General Configuration Descriptor

この特別な構成記述子要求は、[CONFIGURATION](#構成記述子-configuration-descriptor) の [wTotalLength](#wtotallength) がゼロでない場合、そのバイト長で 構成記述子を "呼び直す" 動作である。基本となる 構成記述子 の後には [INTERFACE_ASSOCIATION](#インターフェース関連記述子-interface-association-descriptor)（IAD）構成等がまとめて列挙できる。

以下の例は CDCクラス装置 列挙の様子である。

```
RQ=00:05:0009:0000:0000           SET_ADDRESS (#9)        ;Start Enumeration

RQ=80:06:0100:0000:0008           GET_DESCRIPTOR DEVICE
 D=12:01:0200:02:00:00:40          DEVICE (2.0)           ;Device Descriptor (Head)

RQ=80:06:0100:0000:0012           GET_DESCRIPTOR DEVICE
 D=12:01:0200:02:00:00:40          DEVICE (2.0)           ;Device Descriptor (Full)
   04D8:0B15:0010:01:02:03:01      USBID=04D8:0B15 (0.10)

RQ=80:06:0200:0000:0009           GET_DESCRIPTOR CONFIGURATION (#current)
 D=09:02:0046:02:01:00:00:32        CONFIGURATION (#1)    ;Configuration Descriptor
         ^^^^      ____                                   ;wTotalLength (70)
RQ=80:06:0200:0000:0046           GET_DESCRIPTOR CONFIGURATION (#current)
 D=09:02:0046:02:01:00:00:32        CONFIGURATION (#1)    ;Configuration Descriptor General
   08:0B:01:02:02:02:01:00          INTERFACE_ASSOCIATION (CDC) ;in 2 Interface, First 1
   09:04:01:00:01:02:02:01:00       INTERFACE (#1)        ;CIC Interface Set
     05:24:00:10:00                   CS_INTERFACE (0)    ;Header Functional Descriptor (CDC 0.10)
     04:24:02:06                      CS_INTERFACE (2)    ;ACM Functional Descriptor
     05:24:06:01:02                   CS_INTERFACE (6)    ;Union Functional Descriptor (#1,#2)
     07:05:81:03:10:00:05             ENDPOINT (#81) Intr ;Notification Endpoint
   09:04:02:00:02:0A:00:00:00       INTERFACE (#2)        ;DIC Interface Set
     07:05:02:02:40:00:00             ENDPOINT (#02) Bulk ;DataOut Endpoint
     07:05:82:02:40:00:00             ENDPOINT (#82) Bulk ;DataIn Endpoint

RQ=00:09:0001:0000:0000           SET_CONFIGURATION (#1)  ;End Enumeration
```

- CDC - *Communication Device Class*
- ACM - *Abstract Control Model*
- CCI - *Communications Class Interface*
- DCI - *Data Class Interface*

INTERFACE_ASSOCIATION や CS_INTERFACE といった クラス固有定義に関わる従属記述子は、標準要求で個別に取得されることはない。全般構成記述子要求でのみ、一括して取得される。

## 文字列記述子 String Descriptor

この記述子は [iManufacturer,iProduct,iSerialNumber,](#imanufacturer-iproduct-iserialnumber)[iConfiguration,](#iconfiguration)[iInterface](#iinterface) 等から間接的に参照される。参照される指標番号は、0x00 については装置が 支援可能な 言語識別ID のカタログ要求となり、そうでなければ UTF-16 符号化文字列実体の要求となる。

### wLANGID

言語識別ID カタログ（文字列記述子指標番号0）は、ひとつ以上の [wLANGID](#wlangid) を格納する。

| Ofs | Size | Field                               | Type       | Description                |
| --- | ---- | ----------------------------------- | ---------- | -------------------------- |
| 0   | 1    | bLength                             | 数値       | 記述子全体長（2n+2）       |
| 1   | 1    | [bDescriptorType](#bdescriptortype) | 定数       | 記述子種別値（0x03）STRING |
|     |      |                                     |            |                            |
| 2   | 2    | [wLANGID[0]](#wlangid)              | 言語識別ID | 支援する言語番号[0]の識別ID  |
|     |      |                                     |            | （n回の繰り返し） |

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

このインターフェース記述子の指標番号を表す。規約では、採番は必ずしも連番である必要も `0x00` から始める必要もない。しかし実装では `0x00`（もっぱら唯一の既定インターフェスの意）から [`bNumInterfaces`](#bnuminterfaces)-1 の範囲が好んで使われる。

### bAlternateSetting

このインターフェース記述子に代えて、代替可能な記述子を示す指標番号。自分自身の `bInterfaceNumber` 番号を示すと代替選択不可となる。

### bNumEndpoints

このインタフェースで使用されるエンドポイントの数。普通 `0x00` ではありえないが、例外もある。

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
- libusb や libhid 実装にありがちだが、インターフェース／エンドポイント記述子を厳密にパースしない簡易的実装では、実機能とエンドポイント番号の関係を固定的に決め打ちしていることがよくある。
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

| Type        | Super-Speed | High-Speed | Full-Speed | Low-Speed |
| ----------- | ----------- | ---------- | ---------- | --------- |
| Control     | 512         | 64         | 8,16,32,64 | 8         |
| Bulk        | 1024        | 512        | 8,16,32,64 | -         |
| Interrupt   | 0-1024      | 0-1024     | 0-64       | 8         |
| Isochronous | 0-1024      | 0-1024     | 0-1023     | -         |

- Bit[15-11] は予約されており、0とすべき。広帯域エンドポイント拡張仕様（USB 2.0 High-Speed, High Bandwidth Endpoint）で使用される。
- Full-Speed 等時転送は、最大値が 1023 であることに注意。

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

現在選択されている速度そのままで通信を継続する（あるいは速度変更に対応しない）装置ではこれを無視して `STALL`を返さなくてはならない。記述子の内容は [装置記述子](#装置記述子-device-descriptor)に似ており、オフセット 8から 16の 9バイトが抜かれ、最後に予約バイトを付加している。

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

- これを無視する場合、Windowsと macos（おそらく*BSDも）では`ZLP`を返しても良いが、Linuxは`STALL`を返さないとならない。
- 装置の [bcdUSB](#bcdusb) とホストの既定バージョンと合わないときは、1回は要求されるとみなして良い。[装置記述子](#装置記述子-device-descriptor) の `bMaxPacketSize` が 64 の場合、"High-Speed" 対応可能かを確認すべく要求される。
- 実際の対応速度や実装は、[bNumConfigurations](#bnumconfigurations) で示される [構成記述子](#構成記述子-configuration-descriptor) 麾下の内容で決まる。

## 別速度設定記述子 Other Speed Configuration Descriptor

この記述子は、装置の通信速度を変更できるときに要求される。`bDescriptorType` は 0x07。`bLength`は 9バイト（0x09）固定。有効な [構成修飾記述子](#構成修飾記述子-device-qualifier-descriptor) が認識されたのちに要求される。なお USB 3.x では使用されない。

| Ofs | Size | Field                                       | Type       | Description                                   |
| --- | ---- | ------------------------------------------- | ---------- | --------------------------------------------- |
| 0   | 1    | bLength                                     | 数値       | 記述子全体長（0x09）                          |
| 1   | 1    | [bDescriptorType](#bdescriptortype)         | 定数       | 記述子種別値（0x07）OTHER_SPEED_CONFIGURATION |
| 2   | 2    | [wTotalLength](#wtotallength)               | 数値       | この構成に含まれる全記述子の総バイト数        |
| 4   | 1    | [bNumInterfaces](#bnuminterfaces)           | 数値       | この構成に含まれるインターフェース数          |
| 5   | 1    | [bConfigurationValue](#bconfigurationvalue) | 数値       | この構成を特定する指標番号                    |
| 6   | 1    | [iConfiguration](#iconfiguration)           | 指標番号   | この記述子を説明する文字列記述子指標番号      |
| 7   | 1    | [bmAttributes](#bmattributes)               | ビット定義 | （後述）                                      |
| 8   | 1    | [bMaxPower](#bmaxpower)                     | 数値       | 2mA単位の最大要求電流（0x01-0xFA）            |

- `bDescriptorType` が異なる以外は [構成記述子](#構成記述子-configuration-descriptor)と全く同じ構造で、その機能も同じである。つまりこれが読まれると [全般構成記述子](#全般構成記述子-general-configuration-descriptor)も続いて要求されるので、直後に必要な [インターフェース記述子](#インターフェース記述子-interface-descriptor)と [エンドポイント記述子](#エンドポイント記述子-endpoint-descriptor)を列挙する必要がある。
- "High-Speed" を有効化するには、[構成記述子](#構成記述子-configuration-descriptor)または[構成修飾記述子](#構成修飾記述子-device-qualifier-descriptor)の [bcdUSB](#bcdusb)を `0x2**`、`bMaxPacketSize` を必ず 64、バルク[エンドポイント記述子](#エンドポイント記述子-endpoint-descriptor)の `wMaxPacketSize` を必ず 512 に指定する。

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

- [全般構成記述子](#全般構成記述子-general-configuration-descriptor)要求 では、[構成記述子](#構成記述子-configuration-descriptor) の次、かつ内包する [インターフェース記述子](#インターフェース記述子-interface-descriptor) より前に配置する。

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

## 関連リンク

- [USB ID Database](https://the-sz.com/products/usbid/)
- [Microchip PIC & AVR Solutions](https://github.com/microchip-pic-avr-solutions) / Github

- [USB協会](https://usb.org/)
  - [Defined Class Codes](https://www.usb.org/defined-class-codes)
  - [Vendor ID一覧](https://usb.org/sites/default/files/vendor_ids051920_0.pdf) / PDF
  - [Class definitions for Communication Devices 1.2](https://www.usb.org/document-library/class-definitions-communication-devices-12)
  - [Device Class Definition for HID 1.11](https://usb.org/document-library/device-class-definition-hid-111)
  - [HID Descriptor Tool](https://usb.org/document-library/hid-descriptor-tool)
  - [Printer Device Class Document 1.1](https://usb.org/document-library/printer-device-class-document-11)
  - [Mass Storage Bulk Only 1.0](https://usb.org/document-library/mass-storage-bulk-only-10)
  - [Class definitions for Communication Devices 1.2](https://usb.org/document-library/class-definitions-communication-devices-12)
