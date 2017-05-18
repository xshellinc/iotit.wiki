# IoTitの使い方

Iotitが現在対応しているデバイスはNanoPi NEO, Raspberry Pi, Intel Edison, BeagleBoneの４種です。本ドキュメントはRaspberry Piを使用した場合について書いてありますが、NanoPi NEO、BeagleBoneでも手順は変わりませんので、このドキュメントを参考にして頂ければご利用できます。

### Raspberry Piの場合

このドキュメントはiotit_0.1.1_darwin_amd64を使った場合を想定しています。またIoTitは現在のところ、MacとLinuxをサポートしており、Windows環境での導入は極めて実験的で、不具合を引き起こす可能性があります。予めご了承下さい。


---

### 1. 準備

##### 1. VirtualBoxのインストール

[VM VirtualBox](http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html)をダウンロードし、解凍、展開、インストールをします。

##### 2. VirtualBox Extension Packのインストール
[Extension Pack](http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html#extpack)を上記と同様にダウンロード、解凍、展開、インストールします。

この際、必ずVirtualBoxと同じバージョンのものを使用してください。バージョンが異なるとエラーの原因になるおそれがあります。

それぞれのインストールが終われば準備は終了です。

---

### 2. SDカードの挿入

現在iotitが対応しているデバイスはNanoPi NEO, Raspberry Pi, Intel Edison, BeagleBoneの４種です。


iotitはSDカードを初期化するため、事前にSDカード内のデータをバックアップする、もしくは削除しても構わないデータかどうかを確認して下さい。



---

### 2. ダウンロード
下記アドレスからiotitをダウンロードします。
https://isaax.io/downloads/

使用するPCにあわせてバージョンを選んで下さい。

ダウンロードが終わったら、ダウンロードされたフォルダを開きzipファイルを解凍します。

---

### 3.実行

解凍後、新しいフォルダが展開されるので**ターミナルから**該当するフォルダに移動し、以下のコマンドを実行します。

```
./iotit
```


次にボードの種類を選択します。今回は[1]のraspberry-piを選択します。


```
   [1] raspberry-pi
   [2] edison
   [3] nano-pi
   [4] beaglebone
   [5] Custom
[?] Select device type:
```

Rasbperry Piを選択した場合、2や3といったモデルを決めます。

```
[+] Flashing raspberry-pi
   [1] Raspberry Pi Model A, A+, B, B+, Zero, Zero W
   [2] Raspberry Pi 2 (based on Model B+)
   [3] Raspberry Pi 3
[?] Please select a device type:
```

次にインストールするOSとしてデスクトップタイプ(Raspbian jessie with Pixel)か、軽量版のRaspbian(Raspbian jessie light)のどちらかを選択します。

```
   [1] Raspbian jessie light
   [2] Raspbian jessie w Pixel
[?] Please select an image:
```

次にVirtualBoxで使うイメージの選択を行います。基本的には[1]を選択して下さい。[2]を選択し、新規作成することでより最適化されたサイズのVMを立ち上げることも可能です。

```
[+] Checking running virtual machine
   [1] Use default vbox preset
   [2] Create a new vbox preset
[?] Please select an option: 1
```

次にボードの初期設定を変更するかどうかを尋ねられるので、デフォルトでかまわない場合はnoを、言語の変更や固定IPを割り当てたい場合はyesを選択して下さい。
今回はyesを選択します。

```
[?] Would you like to config your board? (y/yes OR n/no):y
```

言語環境の設定では、それぞれの国ごとに異なる書式や通貨といった規則を表現することが可能です。

使用できる設定の例と詳しい説明はリンクを参照してください。  
[https://docs.oracle.com/cd/E26924_01/html/E27144/glmbx.html](https://docs.oracle.com/cd/E26924_01/html/E27144/glmbx.html)

またキーボードのレイアウト設定で、使用できるキーマップの表示は`localectl list-keymaps`ですが、今回使っているOSでは表示に必要なファイルが存在しないため別途ダウンロードが必要となるため、noを選択して下さい。

```
[+] Default language:  en_US.UTF-8
[?] Change default language? (y/yes OR n/no):n
```

次にWifi情報の設定をします。Wifiをあらかじめ設定することができます。

```
[?] Would you like to configure your WI-Fi? (y/yes OR n/no):
```
yesを選択した場合、以下のような画面が表示されるので必要項目にしたがって入力をしてください。

```
[?] Would you like to configure your WI-Fi? (y/yes, n/no): y
[?] WIFI SSID name: somessid
[?] WIFI password: ********
```

次に固定IPを割り振るかどうかの設定画面が表示されます。今回は`no`を選択します。

```
[?] Would you like to assign static IP address for your device? (y/yes OR n/no):
```

次にGoogleが提供するパブリックDNSを参照する設定を追加するかどうかを尋ねられます。設定することにより、デフォルトで設定されるDNSサーバへの問い合わせが失敗した際に、代わりGoogle Public DNSを使い名前解決を行います。

Google Public DNSについての詳細は、こちらをご覧ください。
[https://developers.google.com/speed/public-dns/?hl=ja](https://developers.google.com/speed/public-dns/?hl=ja)

```
[?] Add Google DNS as a secondary NameServer (y/yes OR n/no):
```

最新のRaspbianではSSHがデフォルトでオフになっているので、SSH接続でシェルにログインして作業したい場合は下記の質問でyesを選択します。

```
[?] Would you like to enable SSH server? (y/yes, n/no): y
```

次に書き込み先のディスクを選択します。他の外部ディスク(例えばOSバックアップ用のHDD)などがある場合にそれを選択してしまうと、初期化されるので注意してください。

```
[?] Proceed to image burning? (y/yes, n/no): y
[+] Copying files: -
[+] Listing available disks...
[+] Available mounts:
   [1] SDDR-389 - /dev/disk2
[?] Select mount to format:
```

イメージの書き込みが始まるのでしばらくお待ち下さい。イメージの書き込みが終わると、VMを停止するか尋ねられます。いくつかデバイスを初期化する場合は立ち上げたままにすると次回以降にVMを立ち上げる必要がなくなるので適宜、選択して下さい。

```
[?] Would you like to stop the virtual machine? (y/yes OR n/no):
```

最後にRaspberry PiにログインするためのUnixユーザとパスワードが表示されます。OSイメージの書き込みが終了しましたので、SDカードをPCからRaspberry Piに差し替え、起動してください。

以上で設定は完了しました。次はぜひ弊社製品isaaxを利用してみて下さい。