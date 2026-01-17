User: simアプレとは、インターネットと通信できると思いますが、その仕組みを教えてください。スマホやPCの機能を利用して通信しているのだと想像しています。
また、通信手段と簡単なサンプルを列挙してください。

GitHub Copilot: SIMアプレット(SIM Applet)がインターネットと通信する仕組みについて説明します。

## 基本的な仕組み

SIMアプレットは単独ではインターネットに接続できません。ご推測の通り、**スマートフォンの通信機能を経由**して通信します。

### 通信の流れ

1. **SIMカード** ⇔ APDUコマンド ⇔ **スマートフォン** ⇔ モバイルネットワーク ⇔ **インターネット**

SIMカードとスマートフォンの間は、APDU（Application Protocol Data Unit）という通信プロトコルでやり取りし、実際のネットワーク通信はスマートフォンのモデムが担当します。

## SIMアプレットからの主な通信手段

### 1. **BIP（Bearer Independent Protocol）**

SIM ToolkitのBIPコマンドを使用して、SIMアプレットからTCP/IP通信を行う方法です。

```java
// SIMアプレット側（Java Card）
byte[] openChannel = {
    (byte)0x00, (byte)0x42, // OPEN CHANNEL
    (byte)0x00, (byte)0x00, 
    // IP address, port等のパラメータ
};

// HTTPリクエスト送信
byte[] sendData = {
    (byte)0x00, (byte)0xC2, // SEND DATA
    (byte)0x00, (byte)0x00,
    // HTTPリクエストデータ
};
```

### 2. **STK SMS（SIM Toolkit SMS）**

SMSを使ってデータを送受信する方法です。

```java
// SMSでデータ送信
proactiveHandler.init(
    PRO_CMD_SEND_SHORT_MESSAGE,
    (byte)0x00,
    DEV_ID_NETWORK
);
proactiveHandler.appendTLV(
    TAG_SMS_TPDU,
    smsData, // 送信するデータ
    (short)0,
    (short)smsData.length
);
proactiveHandler.send();
```

### 3. **STK HTTP/HTTPS**

HTTP/HTTPSリクエストをスマートフォン経由で送信する方法です。

```java
// HTTP GETリクエスト
byte[] url = "http://example.com/api".getBytes();
proactiveHandler.init(
    PRO_CMD_OPEN_CHANNEL,
    (byte)0x00,
    DEV_ID_NETWORK
);
proactiveHandler.appendTLV(
    TAG_URL,
    url,
    (short)0,
    (short)url.length
);
```

### 4. **USSD（Unstructured Supplementary Service Data）**

USSDコードを使った通信方法です。

```java
// USSDリクエスト送信
byte[] ussdString = "*100#".getBytes();
proactiveHandler.init(
    PRO_CMD_SEND_USSD,
    (byte)0x00,
    DEV_ID_NETWORK
);
proactiveHandler.appendTLV(
    TAG_USSD_STRING,
    ussdString,
    (short)0,
    (short)ussdString.length
);
```

### 5. **CAT_TP（Card Application Toolkit - Transport Protocol）**

より高度な通信を行うためのプロトコルです。

```java
// CAT_TPを使用したデータ送信
byte[] envelope = new byte[256];
short len = 0;
envelope[len++] = (byte)0xD4; // SMS-PP Download
envelope[len++] = (byte)0x00; // Length（後で設定）
// データをエンコード
```

## 実際の使用例

### 残高照会アプレット

```java
// 簡単な残高照会の例
public void process(APDU apdu) {
    if (selectingApplet()) return;
  
    byte[] buffer = apdu.getBuffer();
  
    // サーバーに残高照会リクエスト送信
    sendHttpRequest("https://bank.example.com/balance");
  
    // レスポンスを受信して表示
    displayBalance(response);
}

private void sendHttpRequest(String url) {
    proactiveHandler.init(PRO_CMD_OPEN_CHANNEL, ...);
    // BIPを使ってHTTPリクエスト送信
}
```

### 認証用OTPアプレット

```java
// ワンタイムパスワード生成＆送信
public void generateOTP() {
    byte[] otp = calculateOTP(); // TOTP/HOTP計算
  
    // SMSでOTPを送信
    sendSMS("+1234567890", otp);
}
```

## まとめ

SIMアプレットは、スマートフォンの通信機能を「借りて」インターネットと通信します。直接的なネットワーク接続機能は持たず、STK（SIM Toolkit）コマンドを使ってスマートフォンに通信を依頼する形になります。

User: STK HTTP/HTTPS で POSTはできますか？

GitHub Copilot: はい、**STK BIPを使ってPOSTリクエストは可能**です。

## POSTリクエストの実装方法

STKでは、OPEN CHANNELでTCP接続を確立し、SEND DATAコマンドで生のHTTPリクエストを送信します。POSTの場合は、HTTPヘッダーとボディを自分で構築する必要があります。

### 基本的なPOSTリクエストの例

```java
// Java Card SIMアプレット側
public void sendHttpPost(byte[] url, byte[] postData) {
    // 1. チャネルを開く（TCP接続）
    proactiveHandler.init(
        PRO_CMD_OPEN_CHANNEL,
        (byte)0x00,
        DEV_ID_NETWORK
    );
  
    // Bearer description (GPRS/3G/4G)
    byte[] bearer = {
        (byte)0x03, // GPRS
        (byte)0x00, (byte)0x00
    };
    proactiveHandler.appendTLV(
        TAG_BEARER_DESCRIPTION,
        bearer, (short)0, (short)bearer.length
    );
  
    // Buffer size
    byte[] bufferSize = {(byte)0x05, (byte)0x00}; // 1280 bytes
    proactiveHandler.appendTLV(
        TAG_BUFFER_SIZE,
        bufferSize, (short)0, (short)bufferSize.length
    );
  
    // URL or IP:Port
    proactiveHandler.appendTLV(
        TAG_OTHER_ADDRESS,
        url, (short)0, (short)url.length
    );
  
    proactiveHandler.send();
  
    // 2. HTTP POSTリクエストを構築
    byte[] httpRequest = buildHttpPost(postData);
  
    // 3. データ送信
    proactiveHandler.init(
        PRO_CMD_SEND_DATA,
        (byte)0x00,
        DEV_ID_NETWORK
    );
  
    proactiveHandler.appendTLV(
        TAG_CHANNEL_DATA,
        httpRequest, (short)0, (short)httpRequest.length
    );
  
    proactiveHandler.send();
  
    // 4. レスポンス受信
    proactiveHandler.init(
        PRO_CMD_RECEIVE_DATA,
        (byte)0x00,
        DEV_ID_NETWORK
    );
  
    proactiveHandler.send();
}

// HTTPリクエストを手動で構築
private byte[] buildHttpPost(byte[] postData) {
    byte[] request = new byte[512];
    short offset = 0;
  
    // リクエストライン
    byte[] method = "POST /api/data HTTP/1.1\r\n".getBytes();
    Util.arrayCopy(method, (short)0, request, offset, (short)method.length);
    offset += method.length;
  
    // Hostヘッダー
    byte[] host = "Host: example.com\r\n".getBytes();
    Util.arrayCopy(host, (short)0, request, offset, (short)host.length);
    offset += host.length;
  
    // Content-Typeヘッダー
    byte[] contentType = "Content-Type: application/json\r\n".getBytes();
    Util.arrayCopy(contentType, (short)0, request, offset, (short)contentType.length);
    offset += contentType.length;
  
    // Content-Lengthヘッダー
    byte[] contentLength = "Content-Length: ".getBytes();
    Util.arrayCopy(contentLength, (short)0, request, offset, (short)contentLength.length);
    offset += contentLength.length;
  
    // データ長を文字列に変換して追加
    offset = appendNumber(request, offset, (short)postData.length);
    request[offset++] = (byte)'\r';
    request[offset++] = (byte)'\n';
  
    // ヘッダー終了
    request[offset++] = (byte)'\r';
    request[offset++] = (byte)'\n';
  
    // POSTボディ
    Util.arrayCopy(postData, (short)0, request, offset, (short)postData.length);
    offset += postData.length;
  
    return request;
}
```

### JSON POSTの例

```java
// JSONデータをPOSTする例
public void postJsonData() {
    // JSONペイロード
    byte[] jsonData = "{\"userId\":\"12345\",\"action\":\"verify\"}".getBytes();
  
    // POSTリクエスト構築
    byte[] request = new byte[512];
    short len = 0;
  
    // HTTPリクエスト
    byte[] line1 = "POST /api/auth HTTP/1.1\r\n".getBytes();
    Util.arrayCopy(line1, (short)0, request, len, (short)line1.length);
    len += line1.length;
  
    byte[] line2 = "Host: api.example.com\r\n".getBytes();
    Util.arrayCopy(line2, (short)0, request, len, (short)line2.length);
    len += line2.length;
  
    byte[] line3 = "Content-Type: application/json\r\n".getBytes();
    Util.arrayCopy(line3, (short)0, request, len, (short)line3.length);
    len += line3.length;
  
    byte[] line4 = "Content-Length: 41\r\n\r\n".getBytes();
    Util.arrayCopy(line4, (short)0, request, len, (short)line4.length);
    len += line4.length;
  
    // JSON body
    Util.arrayCopy(jsonData, (short)0, request, len, (short)jsonData.length);
    len += jsonData.length;
  
    sendData(request, len);
}
```

### フォームデータPOSTの例

```java
// application/x-www-form-urlencoded形式
public void postFormData() {
    byte[] formData = "username=user123&password=pass456".getBytes();
  
    byte[] request = new byte[512];
    short len = 0;
  
    byte[] line1 = "POST /login HTTP/1.1\r\n".getBytes();
    Util.arrayCopy(line1, (short)0, request, len, (short)line1.length);
    len += line1.length;
  
    byte[] line2 = "Host: auth.example.com\r\n".getBytes();
    Util.arrayCopy(line2, (short)0, request, len, (short)line2.length);
    len += line2.length;
  
    byte[] line3 = "Content-Type: application/x-www-form-urlencoded\r\n".getBytes();
    Util.arrayCopy(line3, (short)0, request, len, (short)line3.length);
    len += line3.length;
  
    byte[] line4 = "Content-Length: 35\r\n\r\n".getBytes();
    Util.arrayCopy(line4, (short)0, request, len, (short)line4.length);
    len += line4.length;
  
    Util.arrayCopy(formData, (short)0, request, len, (short)formData.length);
    len += formData.length;
  
    sendData(request, len);
}
```

### HTTPSの場合

HTTPSの場合は、TLS/SSLのネゴシエーションが必要になりますが、BIPの仕様（ETSI TS 102 223）では、**Transport Layer Security**のパラメータを指定できます。

```java
// HTTPS POST
public void sendHttpsPost() {
    proactiveHandler.init(
        PRO_CMD_OPEN_CHANNEL,
        (byte)0x00,
        DEV_ID_NETWORK
    );
  
    // Transport protocol type (TCP with TLS)
    byte[] transport = {
        (byte)0x04  // TCP with remote connection, TLS security
    };
    proactiveHandler.appendTLV(
        TAG_TRANSPORT_PROTOCOL_TYPE,
        transport, (short)0, (short)transport.length
    );
  
    // 宛先アドレス（IP:Port 443）
    byte[] destAddr = {
        (byte)0x21,  // IPv4
        (byte)192, (byte)168, (byte)1, (byte)100,  // IP
        (byte)0x01, (byte)0xBB  // Port 443
    };
    proactiveHandler.appendTLV(
        TAG_OTHER_ADDRESS,
        destAddr, (short)0, (short)destAddr.length
    );
  
    proactiveHandler.send();
  
    // この後、通常のHTTPリクエスト（TLSは端末側で処理）
}
```

## 制約事項

1. **HTTPライブラリがない** - HTTPリクエストを手動で構築する必要がある
2. **メモリ制限** - SIMカードのRAMは数KB程度と非常に少ない
3. **処理速度** - SIMカードのCPUは低速
4. **端末依存** - BIPの実装は端末メーカーにより異なる
5. **キャリア制限** - 一部のキャリアはBIP機能を制限している場合がある

POSTリクエストは可能ですが、実装は複雑で、GETよりも多くのコードとメモリが必要です。

User: スマホ側からSIMアプレットにアクセスするにはどのようなインターフェースがありますか？

GitHub Copilot: スマートフォン側からSIMアプレットにアクセスする主なインターフェースを説明します。

## アプリからSIMアプレットへの主なアクセス方法

### 1. **APDU（Application Protocol Data Unit）コマンド**

最も直接的な方法。APDUコマンドを使ってSIMアプレットと直接通信します。

#### Androidの例

```java
// Android - TelephonyManagerを使用
import android.telephony.TelephonyManager;

TelephonyManager tm = (TelephonyManager) getSystemService(Context.TELEPHONY_SERVICE);

// SIMアプレットにAPDUコマンド送信
String apduCommand = "80CA9F7F2D"; // 例：GET DATA
String response = tm.iccTransmitApduLogicalChannel(
    channelId,
    0x80,  // CLA
    0xCA,  // INS (GET DATA)
    0x9F,  // P1
    0x7F,  // P2
    0x2D,  // Le
    ""     // Data
);
```

#### より詳細なAndroid実装

```java
// Android - OMAPI (Open Mobile API) を使用
import android.se.omapi.SEService;
import android.se.omapi.Reader;
import android.se.omapi.Session;
import android.se.omapi.Channel;

// SEServiceに接続
SEService seService = new SEService(context, executor, new SEService.OnConnectedListener() {
    @Override
    public void onConnected() {
        // SIMリーダーを取得
        Reader[] readers = seService.getReaders();
        for (Reader reader : readers) {
            if (reader.getName().startsWith("SIM")) {
                // セッション開始
                Session session = reader.openSession();
              
                // アプレット選択（AID指定）
                byte[] aid = {
                    (byte)0xA0, 0x00, 0x00, 0x00, 0x62, 
                    0x03, 0x01, 0x0C, 0x06, 0x01
                };
                Channel channel = session.openLogicalChannel(aid);
              
                // APDUコマンド送信
                byte[] selectCmd = {
                    (byte)0x00, (byte)0xA4, 0x04, 0x00, 0x00
                };
                byte[] response = channel.transmit(selectCmd);
              
                // データ取得
                byte[] getDataCmd = {
                    (byte)0x80, (byte)0xCA, 0x00, 0x00, 0x00
                };
                byte[] data = channel.transmit(getDataCmd);
              
                channel.close();
                session.close();
            }
        }
    }
});
```

#### iOSの例

```swift
// iOS - CoreTelephony フレームワーク
import CoreTelephony

// iOS 16+ で SIM Toolkit APIが利用可能
// ただし、直接APDUアクセスは制限されている

// Wallet経由でSecure Elementにアクセス
import PassKit

// セキュアエレメントにアクセス（限定的）
// 注: SIMカードへの直接アクセスはiOSでは非常に制限されています
```

### 2. **STK (SIM Toolkit) メニュー**

ユーザーインターフェースを通じたアクセス。

#### Androidでの実装

```java
// SIMアプレットがProactive Commandで表示したメニューに応答
Intent intent = new Intent("android.intent.action.stk.command");
intent.putExtra("STK_CMD_TYPE", "SET_UP_MENU");

// ユーザーの選択を送信
Intent response = new Intent("android.intent.action.stk.session_end");
response.putExtra("ITEM_ID", selectedItemId);
sendBroadcast(response);
```

#### STKメニュー受信

```java
// BroadcastReceiverでSTKイベントを受信
public class StkEventReceiver extends BroadcastReceiver {
    @Override
    public void onReceive(Context context, Intent intent) {
        String action = intent.getAction();
      
        if ("android.intent.action.stk.command".equals(action)) {
            int cmdType = intent.getIntExtra("STK_CMD_TYPE", -1);
            String menuTitle = intent.getStringExtra("STK_MENU_TITLE");
            ArrayList<String> items = intent.getStringArrayListExtra("STK_MENU_ITEMS");
          
            // メニューを表示してユーザー入力を処理
            displayStkMenu(menuTitle, items);
        }
    }
}
```

### 3. **OTA (Over-The-Air) SMS**

SMSでSIMアプレットにコマンドを送信。

```java
// Android - SMS経由でSIMアプレットに命令送信
import android.telephony.SmsManager;

SmsManager smsManager = SmsManager.getDefault();

// Binary SMS (Port addressing)
byte[] otaCommand = {
    // SMS Header
    (byte)0x02, (byte)0x70, (byte)0x00,  // Port 0x7000 (SIM OTA)
  
    // APDU commands in SMS
    (byte)0xA0, (byte)0xC2, 0x00, 0x00,  // ENVELOPE command
    // ... command data
};

// ポート0x7000に送信（SIM OTA専用ポート）
smsManager.sendDataMessage(
    "destinationAddress",
    null,
    (short)0x7000,  // destination port (SIM)
    otaCommand,
    null,
    null
);
```

### 4. **NFC/Contactless Interface**

NFCを通じたアクセス（NFC SIM対応の場合）。

```java
// Android - NFC経由でSIMアプレットにアクセス
import android.nfc.NfcAdapter;
import android.nfc.tech.IsoDep;

IsoDep isoDep = IsoDep.get(tag);
isoDep.connect();

// SELECT APPLETコマンド
byte[] selectAid = {
    (byte)0x00, (byte)0xA4, 0x04, 0x00, 0x0A,
    (byte)0xA0, 0x00, 0x00, 0x00, 0x62,
    0x03, 0x01, 0x0C, 0x06, 0x01
};
byte[] response = isoDep.transceive(selectAid);

// カスタムコマンド送信
byte[] customCmd = {(byte)0x80, 0x10, 0x00, 0x00, 0x05};
byte[] result = isoDep.transceive(customCmd);

isoDep.close();
```

### 5. **CAT (Card Application Toolkit) Service**

Androidの低レベルCAT Serviceを使用。

```java
// システムアプリのみ利用可能（要system権限）
import com.android.internal.telephony.cat.CatService;

// CAT Serviceからのイベント処理
private void handleCatEvent(CatResponseMessage response) {
    switch (response.getCmdDet().typeOfCommand) {
        case DISPLAY_TEXT:
            String text = response.getTextString();
            displayText(text);
            break;
          
        case GET_INPUT:
            String userInput = getUserInput();
            sendTerminalResponse(userInput);
            break;
          
        case SET_UP_CALL:
            String phoneNumber = response.getCallNumber();
            initiateCall(phoneNumber);
            break;
    }
}
```

### 6. **専用アプリ（Carrier App）からのアクセス**

```java
// キャリアアプリから特権的にアクセス
import android.telephony.TelephonyManager;
import android.telephony.IccOpenLogicalChannelResponse;

TelephonyManager tm = (TelephonyManager) getSystemService(Context.TELEPHONY_SERVICE);

// Logical Channelを開く
IccOpenLogicalChannelResponse channelResp = 
    tm.iccOpenLogicalChannel("A00000006203010C0601");

if (channelResp.getChannel() > 0) {
    int channel = channelResp.getChannel();
  
    // APDUコマンド送信
    String response = tm.iccTransmitApduLogicalChannel(
        channel,
        0x00,  // CLA
        0xB0,  // INS (READ BINARY)
        0x00,  // P1
        0x00,  // P2
        0x10,  // Le (16 bytes)
        ""     // Data
    );
  
    // チャネルを閉じる
    tm.iccCloseLogicalChannel(channel);
}
```

### 7. **React Native / Flutter での実装例**

#### React Native

```javascript
// React Native - ネイティブモジュール経由
import { NativeModules } from 'react-native';

const { SimCardModule } = NativeModules;

// SIMアプレットにAPDUコマンド送信
async function sendApduCommand() {
  try {
    const aid = 'A00000006203010C0601';
    const apdu = '80CA9F7F00';
  
    const response = await SimCardModule.sendApdu(aid, apdu);
    console.log('Response:', response);
  } catch (error) {
    console.error('Error:', error);
  }
}
```

#### Flutter

```dart
// Flutter - Method Channel使用
import 'package:flutter/services.dart';

class SimCardService {
  static const platform = MethodChannel('com.example.app/sim');
  
  Future<String> sendApduToSim(String aid, String apdu) async {
    try {
      final String result = await platform.invokeMethod('sendApdu', {
        'aid': aid,
        'apdu': apdu,
      });
      return result;
    } on PlatformException catch (e) {
      print("Failed to send APDU: ${e.message}");
      return null;
    }
  }
}
```

## 必要な権限

### Android (AndroidManifest.xml)

```xml
<!-- SIMカードアクセスに必要な権限 -->
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<uses-permission android:name="android.permission.MODIFY_PHONE_STATE" />

<!-- OMAAPIを使用する場合 -->
<uses-permission android:name="android.permission.SECURE_ELEMENT_PRIVILEGED_OPERATION" />

<!-- SMS OTAを使用する場合 -->
<uses-permission android:name="android.permission.SEND_SMS" />
<uses-permission android:name="android.permission.RECEIVE_SMS" />
```

## まとめ

| 方法                  | 難易度 | 権限要件             | 用途                     |
| --------------------- | ------ | -------------------- | ------------------------ |
| **OMAPI/APDU**  | 中     | READ_PHONE_STATE     | 直接通信、データ読み書き |
| **STK Menu**    | 低     | 不要（ユーザー操作） | ユーザーインタラクション |
| **OTA SMS**     | 高     | SEND/RECEIVE_SMS     | リモート管理             |
| **NFC**         | 中     | NFC権限              | 非接触決済、認証         |
| **CAT Service** | 高     | System権限           | システムレベル統合       |

最も一般的な方法は**OMAPI経由のAPDUコマンド**で、Androidでは標準的にサポートされています。iOSではSIMへの直接アクセスが大幅に制限されているため、STK経由のみとなる場合が多いです。

User: APDUコマンドを受け取った時の、SIMアプレット側の処理例を示してください。

GitHub Copilot: SIMアプレット側（Java Card）でAPDUコマンドを受け取った際の処理例を示します。

## 基本的なアプレット構造

```java
package com.example.simapplet;

import javacard.framework.*;

public class MySimApplet extends Applet {
    // アプレットのAID
    private static final byte[] AID = {
        (byte)0xA0, 0x00, 0x00, 0x00, 0x62,
        0x03, 0x01, 0x0C, 0x06, 0x01
    };
  
    // 定数定義
    private static final byte INS_GET_DATA = (byte)0xCA;
    private static final byte INS_PUT_DATA = (byte)0xDA;
    private static final byte INS_VERIFY_PIN = (byte)0x20;
    private static final byte INS_CUSTOM_CMD = (byte)0x10;
  
    // データ保存用
    private byte[] userData;
    private short userDataLength;
    private OwnerPIN pin;
  
    // コンストラクタ
    private MySimApplet() {
        // データバッファ初期化
        userData = new byte[256];
        userDataLength = 0;
      
        // PIN初期化（4桁、最大3回試行）
        pin = new OwnerPIN((byte)3, (byte)4);
        byte[] defaultPin = {0x01, 0x02, 0x03, 0x04};
        pin.update(defaultPin, (short)0, (byte)4);
      
        // アプレット登録
        register();
    }
  
    // インストールメソッド（必須）
    public static void install(byte[] bArray, short bOffset, byte bLength) {
        new MySimApplet();
    }
  
    // SELECTコマンド処理
    public boolean select() {
        // アプレットが選択された時の処理
        return true;
    }
  
    // メインのAPDU処理メソッド
    public void process(APDU apdu) {
        // SELECTコマンドは自動処理されるのでスキップ
        if (selectingApplet()) {
            return;
        }
      
        byte[] buffer = apdu.getBuffer();
      
        // APDUヘッダーを解析
        byte cla = buffer[ISO7816.OFFSET_CLA];
        byte ins = buffer[ISO7816.OFFSET_INS];
        byte p1 = buffer[ISO7816.OFFSET_P1];
        byte p2 = buffer[ISO7816.OFFSET_P2];
      
        // 命令に応じて処理を分岐
        switch (ins) {
            case INS_GET_DATA:
                processGetData(apdu, p1, p2);
                break;
              
            case INS_PUT_DATA:
                processPutData(apdu, p1, p2);
                break;
              
            case INS_VERIFY_PIN:
                processVerifyPin(apdu);
                break;
              
            case INS_CUSTOM_CMD:
                processCustomCommand(apdu, p1, p2);
                break;
              
            default:
                // 未知の命令
                ISOException.throwIt(ISO7816.SW_INS_NOT_SUPPORTED);
        }
    }
  
    // GET DATAコマンド処理
    private void processGetData(APDU apdu, byte p1, byte p2) {
        // PIN確認が必要な場合
        if (!pin.isValidated()) {
            ISOException.throwIt(ISO7816.SW_SECURITY_STATUS_NOT_SATISFIED);
        }
      
        byte[] buffer = apdu.getBuffer();
      
        // P1, P2で取得するデータを指定
        switch (p1) {
            case 0x00: // ユーザーデータ取得
                if (userDataLength == 0) {
                    ISOException.throwIt(ISO7816.SW_FILE_NOT_FOUND);
                }
              
                // データをバッファにコピー
                Util.arrayCopyNonAtomic(
                    userData, (short)0,
                    buffer, (short)0,
                    userDataLength
                );
              
                // レスポンス送信
                apdu.setOutgoingAndSend((short)0, userDataLength);
                break;
              
            case 0x01: // カウンター取得
                short counter = getCounter();
                Util.setShort(buffer, (short)0, counter);
                apdu.setOutgoingAndSend((short)0, (short)2);
                break;
              
            case 0x02: // アプレット情報取得
                byte[] info = {'V', '1', '.', '0'};
                Util.arrayCopyNonAtomic(
                    info, (short)0,
                    buffer, (short)0,
                    (short)info.length
                );
                apdu.setOutgoingAndSend((short)0, (short)info.length);
                break;
              
            default:
                ISOException.throwIt(ISO7816.SW_INCORRECT_P1P2);
        }
    }
  
    // PUT DATAコマンド処理
    private void processPutData(APDU apdu, byte p1, byte p2) {
        // PIN確認
        if (!pin.isValidated()) {
            ISOException.throwIt(ISO7816.SW_SECURITY_STATUS_NOT_SATISFIED);
        }
      
        byte[] buffer = apdu.getBuffer();
      
        // 受信データ長を取得
        short lc = (short)(buffer[ISO7816.OFFSET_LC] & 0xFF);
      
        if (lc == 0 || lc > userData.length) {
            ISOException.throwIt(ISO7816.SW_WRONG_LENGTH);
        }
      
        // データ受信
        short receivedLength = apdu.setIncomingAndReceive();
        short offset = apdu.getOffsetCdata();
      
        // データをコピー
        Util.arrayCopyNonAtomic(
            buffer, offset,
            userData, (short)0,
            lc
        );
        userDataLength = lc;
      
        // 成功レスポンス (90 00)
        // 何も送らなければ自動的に90 00が返る
    }
  
    // VERIFY PINコマンド処理
    private void processVerifyPin(APDU apdu) {
        byte[] buffer = apdu.getBuffer();
      
        // PIN長取得
        byte pinLength = buffer[ISO7816.OFFSET_LC];
      
        if (pinLength != 4) {
            ISOException.throwIt(ISO7816.SW_WRONG_LENGTH);
        }
      
        // PINデータ受信
        short receivedLength = apdu.setIncomingAndReceive();
        short offset = apdu.getOffsetCdata();
      
        // PIN検証
        if (pin.check(buffer, offset, pinLength)) {
            // 認証成功 (90 00)
            return;
        } else {
            // 認証失敗
            byte triesRemaining = pin.getTriesRemaining();
          
            if (triesRemaining == 0) {
                // PINブロック
                ISOException.throwIt(ISO7816.SW_AUTHENTICATION_METHOD_BLOCKED);
            } else {
                // 残り試行回数を返す (63 CX)
                ISOException.throwIt((short)(0x63C0 | triesRemaining));
            }
        }
    }
  
    // カスタムコマンド処理
    private void processCustomCommand(APDU apdu, byte p1, byte p2) {
        byte[] buffer = apdu.getBuffer();
      
        switch (p1) {
            case 0x01: // エコーテスト
                // 受信したデータをそのまま返す
                short lc = apdu.setIncomingAndReceive();
                short offset = apdu.getOffsetCdata();
                apdu.setOutgoingAndSend(offset, lc);
                break;
              
            case 0x02: // 乱数生成
                short length = (short)(p2 & 0xFF);
                if (length > 128) {
                    length = 128;
                }
              
                // 乱数生成
                RandomData random = RandomData.getInstance(RandomData.ALG_SECURE_RANDOM);
                random.generateData(buffer, (short)0, length);
                apdu.setOutgoingAndSend((short)0, length);
                break;
              
            case 0x03: // 暗号化
                processEncryption(apdu);
                break;
              
            case 0x04: // カウンター増加
                incrementCounter();
                break;
              
            default:
                ISOException.throwIt(ISO7816.SW_INCORRECT_P1P2);
        }
    }
  
    // 暗号化処理の例
    private void processEncryption(APDU apdu) {
        byte[] buffer = apdu.getBuffer();
      
        // AES暗号化の例
        AESKey aesKey = (AESKey)KeyBuilder.buildKey(
            KeyBuilder.TYPE_AES,
            KeyBuilder.LENGTH_AES_128,
            false
        );
      
        // 鍵設定（実際は安全に保存された鍵を使用）
        byte[] keyData = {
            0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08,
            0x09, 0x0A, 0x0B, 0x0C, 0x0D, 0x0E, 0x0F, 0x10
        };
        aesKey.setKey(keyData, (short)0);
      
        // Cipher初期化
        Cipher cipher = Cipher.getInstance(Cipher.ALG_AES_BLOCK_128_ECB_NOPAD, false);
        cipher.init(aesKey, Cipher.MODE_ENCRYPT);
      
        // データ受信
        short lc = apdu.setIncomingAndReceive();
        short offset = apdu.getOffsetCdata();
      
        // 暗号化（16バイトブロック）
        if (lc != 16) {
            ISOException.throwIt(ISO7816.SW_WRONG_LENGTH);
        }
      
        short encryptedLength = cipher.doFinal(
            buffer, offset,
            (short)16,
            buffer, (short)0
        );
      
        apdu.setOutgoingAndSend((short)0, encryptedLength);
    }
  
    // カウンター関連（永続化データの例）
    private short counter = 0;
  
    private short getCounter() {
        return counter;
    }
  
    private void incrementCounter() {
        counter++;
    }
}
```

## より高度な例：認証とセッション管理

```java
public class SecureApplet extends Applet {
    // セッション状態
    private boolean sessionActive;
    private byte[] sessionToken;
  
    // INS定義
    private static final byte INS_AUTHENTICATE = (byte)0x88;
    private static final byte INS_START_SESSION = (byte)0x50;
    private static final byte INS_END_SESSION = (byte)0x51;
    private static final byte INS_SECURE_OPERATION = (byte)0x60;
  
    private SecureApplet() {
        sessionActive = false;
        sessionToken = new byte[16];
        register();
    }
  
    public void process(APDU apdu) {
        if (selectingApplet()) {
            return;
        }
      
        byte[] buffer = apdu.getBuffer();
        byte ins = buffer[ISO7816.OFFSET_INS];
      
        switch (ins) {
            case INS_AUTHENTICATE:
                processAuthenticate(apdu);
                break;
              
            case INS_START_SESSION:
                processStartSession(apdu);
                break;
              
            case INS_END_SESSION:
                processEndSession(apdu);
                break;
              
            case INS_SECURE_OPERATION:
                processSecureOperation(apdu);
                break;
              
            default:
                ISOException.throwIt(ISO7816.SW_INS_NOT_SUPPORTED);
        }
    }
  
    private void processAuthenticate(APDU apdu) {
        byte[] buffer = apdu.getBuffer();
      
        // チャレンジ-レスポンス認証
        short lc = apdu.setIncomingAndReceive();
        short offset = apdu.getOffsetCdata();
      
        // チャレンジデータを検証（実際の実装では暗号化検証）
        if (verifyChallenge(buffer, offset, lc)) {
            sessionActive = true;
          
            // セッショントークン生成
            RandomData random = RandomData.getInstance(RandomData.ALG_SECURE_RANDOM);
            random.generateData(sessionToken, (short)0, (short)16);
          
            // トークンを返す
            Util.arrayCopyNonAtomic(
                sessionToken, (short)0,
                buffer, (short)0,
                (short)16
            );
            apdu.setOutgoingAndSend((short)0, (short)16);
        } else {
            ISOException.throwIt(ISO7816.SW_SECURITY_STATUS_NOT_SATISFIED);
        }
    }
  
    private void processSecureOperation(APDU apdu) {
        // セッション確認
        if (!sessionActive) {
            ISOException.throwIt(ISO7816.SW_CONDITIONS_NOT_SATISFIED);
        }
      
        byte[] buffer = apdu.getBuffer();
      
        // セキュアな処理を実行
        // ...
    }
  
    private boolean verifyChallenge(byte[] data, short offset, short length) {
        // 実際の認証ロジック
        return true;
    }
  
    private void processStartSession(APDU apdu) {
        // セッション開始処理
    }
  
    private void processEndSession(APDU apdu) {
        sessionActive = false;
        Util.arrayFillNonAtomic(sessionToken, (short)0, (short)16, (byte)0);
    }
}
```

## APDUコマンド/レスポンスの流れ

```java
// APDUの構造
// [CLA] [INS] [P1] [P2] [Lc] [Data...] [Le]

// 例：データ書き込みコマンド
// 送信: 80 DA 00 00 05 48656C6C6F
//       ↑  ↑  ↑  ↑  ↑  ↑
//       CLA INS P1 P2 Lc Data("Hello")

// レスポンス: 90 00
//            ↑  ↑
//            SW1 SW2 (成功)

// エラーレスポンス例:
// 6A 86 - Incorrect P1/P2
// 69 82 - Security status not satisfied
// 6D 00 - Instruction not supported
// 67 00 - Wrong length
```

## 主なステータスワード

```java
// よく使うステータスワード
public class StatusWords {
    // 成功
    public static final short SW_SUCCESS = (short)0x9000;
  
    // エラー
    public static final short SW_WRONG_LENGTH = (short)0x6700;
    public static final short SW_SECURITY_NOT_SATISFIED = (short)0x6982;
    public static final short SW_FILE_NOT_FOUND = (short)0x6A82;
    public static final short SW_INCORRECT_P1P2 = (short)0x6A86;
    public static final short SW_INS_NOT_SUPPORTED = (short)0x6D00;
    public static final short SW_CLA_NOT_SUPPORTED = (short)0x6E00;
  
    // PIN関連
    public static final short SW_PIN_VERIFICATION_REQUIRED = (short)0x6301;
    public static final short SW_PIN_BLOCKED = (short)0x6983;
    // 63 CX - X = 残り試行回数
}
```

APDUコマンドを受け取ると、`process()`メソッドが呼ばれ、INS（命令コード）に応じて適切な処理メソッドに分岐します。処理結果はAPDUバッファに書き込み、ステータスワード（90 00など）と共に返されます。
