# インストール案内
## ファイル構造
```
車両フォルダ
      ├─BveExPlugins
      │  ├─MetroAts.dll
      |  ├─MetroAtsConfig.ini
      │  └─... (プラグイン本体と設定ファイル)
      |
      ├─(VehicleFileName).txt (車両ファイル)
      ├─(VehicleFileName).VehiclePluginUsing.xml (BveExプラグイン読み込みリスト)
      └─... (その他の車両関連ファイル)
```

## (VehicleFileName).VehiclePluginUsing.xmlの設定
以下のファイルの内容とコメントを参照してください。  
このファイルは、BveExがプラグインを正しく読み込むための**前提条件**です。  

### 複数のサブプラグインの共同読み込み
このタイプの取り付けは、**直通運転をする可能性のある**車両用である。  
```xml
<?xml version="1.0" encoding="utf-8" ?>
<BveExPluginUsing>
    <Assembly Identifier="MetroAtsCore" Path="BveExPlugins\MetroAts.dll" />
    <!--MetroAtsのコアプラグインは、「Identifier="MetroAtsCore"」というフィールドを含んでいなければなりません。-->
    <!--そうでなければ、サブプラグインは単体モードになります。-->
    <!--サブプラグインと他のプラグインのリストは以下に続き、-->
    <!--この場合、サブプラグイン「MetroSignal.dll」と「SeibuSignal.dll」がロードされます。-->
    <Assembly Path="BveExPlugins\MetroSignal.dll" />
    <Assembly Path="BveExPlugins\SeibuSignal.dll" />
    <!-- ... -->
</BveExPluginUsing>
```

### サブプラグインを個別に読み込みます
このタイプの取り付けは、**直通運転をしない**車両のためのものである。  
```xml
<?xml version="1.0" encoding="utf-8" ?>
<BveExPluginUsing>
    <!--コアプラグインのパスは書かず、サブプラグインのパスだけを書いてくださ。-->
    <!--サブプラグインは自動的に単体モードになります。-->
    <Assembly Path="BveExPlugins\MetroSignal.dll" />
    <!-- ... -->
</BveExPluginUsing>
```

## (VehicleFileName).txt (車両ファイル)の設定
BveExを使用するため、車両ファイルをBveTs5.8/6.0でサポートされている形式に変更する必要があります。  
BveTs 5.7以前で作成された車両の場合、車両ファイルを以下の形式に変更してください。
```
BveTs Vehicle 2.00
;上記のバージョン番号の変更にご注意ください
PerformanceCurve = Notch\Notch.txt
Parameters = Parameters.txt
Panel = Panel.txt
Sound = Sound.txt
Ats32 = Files\ats.dll   ;32ビットNativeプラグインを読み込むパス
Ats64 = Files\ats.dll   ;64ビットNativeプラグインを読み込むパス
MotorNoise = MotorNoise\MotorNoise.txt
```

## 各プラグイン設定ファイルの説明
### コアプラグイン(MetroAts.dll)
プラグインの設定ファイル名は 「MetroAtsConfig.ini」です。 
#### `[Keys]`セクション 
##### 各社のキーの位置
 - **設定名:** `positions = None,Metro,...`
 - **設定値:** 各社のキーの名称（下表の通り）
   - **東急:** `Tokyu`  
   - **未挿入:** `None`  
   - **メトロ:** `Metro`   
   - **東武:** `Tobu`   
   - **西武:** `Seibu`    
   - **相鉄:** `Sotetsu`   
   - **JR:** `JR`  
   - **東葉:** `ToyoKosoku`   

#### `[SignalSW]`セクション 
##### 保安装置選択スイッチの位置
 - **設定名:** `positions = Noset,ATC,...`
 - **設定値:** 保安装置選択スイッチの位置の名称（下表の通り）
   - **非設:** `Noset`  
   - **東急ATS:** `TokyuATS`  
   - **構内:** `InDepot`  
   - **相鉄:** `Sotetsu`  
   - **ATC:** `ATC`  
   - **西武:** `SeibuATS`  
   - **東武:** `Tobu`  
   - **JR:** `JR`  
   - **WS-ATC:** `WS_ATC`  
   - **ATP:** `ATP`  

#### `[output]`セクション 
##### 保安装置選択スイッチ位置の出力
 - **設定名:** `signalsw = 1023`
 - **設定値:** 保安装置選択スイッチ位置の出力パネル番号`(int)`

##### キーの位置の出力
 - **設定名:** `key = 1023`
 - **設定値:** キーの位置の出力パネル番号`(int)`

##### 力行ノッチの出力
 - **設定名:** `power = 1023`
 - **設定値:** 力行ノッチの出力パネル番号`(int)`

##### ブレーキノッチの出力
 - **設定名:** `brake = 1023`
 - **設定値:** ブレーキノッチの出力パネル番号`(int)`
---
### メトロ·東葉保安装置プラグイン(MetroSignal.dll)
プラグインの設定ファイル名は 「MetroSignal.ini」です。 
#### `[panel]`セクション 
##### ATC速度制限出力
 - **設定名:** `ATCLimitUseNeedle = false`
 - **設定値:** `Needle`タイプの出力が使用される場合は`true`に設定し、そうでない場合は`false`に設定する。
##### ORP出力
 - **設定名:** `ORPUseNeedle = true`
 - **設定値:** 出力が東京メトロ南北線タイプの場合は`false`に設定し、そうでない場合は`true`に設定する。
  
#### `[SignalSW]`セクション 
##### 保安装置選択スイッチの位置
 - **設定名:** `positions = Noset,ATC,...`
 - **設定値:** 保安装置選択スイッチの位置（単体モード）の名称（下表の通り）
 - **単体モードは必ず書き込むこと**
   - **非設:** `Noset`  
   - **構内:** `InDepot`  
   - **ATC:** `ATC`  
   - **WS-ATC:** `WS_ATC`  
   - **ATP:** `ATP`  

#### `[output]`セクション 
##### 保安装置選択スイッチ位置の出力
 - **設定名:** `signalsw = 1023`
 - **設定値:** 保安装置選択スイッチ位置の出力パネル番号`(int)`

##### キーの位置の出力
 - **設定名:** `key = 1023`
 - **設定値:** キーの位置の出力パネル番号`(int)`

##### 力行ノッチの出力
 - **設定名:** `power = 1023`
 - **設定値:** 力行ノッチの出力パネル番号`(int)`

##### ブレーキノッチの出力
 - **設定名:** `brake = 1023`
 - **設定値:** ブレーキノッチの出力パネル番号`(int)`
---
### 東急保安装置プラグイン(TokyuSignal.dll)
プラグインの設定ファイル名は 「TokyuSignal.ini」です。 
#### `[panel]`セクション 
##### ATC速度制限出力
 - **設定名:** `ATCLimitUseNeedle = false`
 - **設定値:** `Needle`タイプの出力が使用される場合は`true`に設定し、そうでない場合は`false`に設定する。
  
#### `[SignalSW]`セクション 
##### 保安装置選択スイッチの位置
 - **設定名:** `positions = Noset,ATC,...`
 - **設定値:** 保安装置選択スイッチの位置（単体モード）の名称（下表の通り）
 - **単体モードは必ず書き込むこと**
   - **非設:** `Noset`  
   - **ATC:** `ATC`  
   - **東急ATS:** `TokyuATS`

#### `[output]`セクション 
##### 保安装置選択スイッチ位置の出力
 - **設定名:** `signalsw = 1023`
 - **設定値:** 保安装置選択スイッチ位置の出力パネル番号`(int)`

##### キーの位置の出力
 - **設定名:** `key = 1023`
 - **設定値:** キーの位置の出力パネル番号`(int)`

##### 力行ノッチの出力
 - **設定名:** `power = 1023`
 - **設定値:** 力行ノッチの出力パネル番号`(int)`

##### ブレーキノッチの出力
 - **設定名:** `brake = 1023`
 - **設定値:** ブレーキノッチの出力パネル番号`(int)`
---
### 東武保安装置プラグイン(TobuSignal.dll)
プラグインの設定ファイル名は 「TobuSignal.ini」です。 
#### `[panel]`セクション 
##### ATC速度制限出力
 - **設定名:** `ATCLimitUseNeedle = false`
 - **設定値:** `Needle`タイプの出力が使用される場合は`true`に設定し、そうでない場合は`false`に設定する。
  
#### `[train]`セクション 
##### ATCが有効かどうか
 - **設定名:** `EnableATC = true`
 - **設定値:** ATCが有効な場合は`true`、そうでない場合は`false`に設定する。
##### 最高速度設定
 - **設定名:** `MaxSpeed = 100`
 - **設定値:** 最高速度の値`(int)`

#### `[output]`セクション 
##### キーの位置の出力
 - **設定名:** `key = 1023`
 - **設定値:** キーの位置の出力パネル番号`(int)`

##### 力行ノッチの出力
 - **設定名:** `power = 1023`
 - **設定値:** 力行ノッチの出力パネル番号`(int)`

##### ブレーキノッチの出力
 - **設定名:** `brake = 1023`
 - **設定値:** ブレーキノッチの出力パネル番号`(int)`
---
### 西武保安装置プラグイン(SeibuSignal.dll)
プラグインの設定ファイル名は 「SeibuSignal.ini」です。 
#### `[panel]`セクション 
##### ATC速度制限出力
 - **設定名:** `ATCLimitUseNeedle = false`
 - **設定値:** `Needle`タイプの出力が使用される場合は`true`に設定し、そうでない場合は`false`に設定する。

#### `[output]`セクション  
##### キーの位置の出力
 - **設定名:** `key = 1023`
 - **設定値:** キーの位置の出力パネル番号`(int)`

##### 力行ノッチの出力
 - **設定名:** `power = 1023`
 - **設定値:** 力行ノッチの出力パネル番号`(int)`

##### ブレーキノッチの出力
 - **設定名:** `brake = 1023`
 - **設定値:** ブレーキノッチの出力パネル番号`(int)`
---
### 相鉄·JR保安装置プラグイン(JR_SotetsuSignal.dll)
プラグインの設定ファイル名は 「JR_SotetsuSignal.ini」です。 
#### `[ats]`セクション 
##### ATS-SNが有効かどうか
 - **設定名:** `SNEnable = true`
 - **設定値:** ATS-SNが有効な場合は`true`、そうでない場合は`false`に設定する。
##### P電源ランプが常時点灯
 - **設定名:** `PPowerLampAlwaysLight = true`
 - **設定値:** P電源ランプが常時点灯な場合は`true`、そうでない場合は`false`に設定する。

#### `[output]`セクション 
##### キーの位置の出力
 - **設定名:** `key = 1023`
 - **設定値:** キーの位置の出力パネル番号`(int)`

##### 力行ノッチの出力
 - **設定名:** `power = 1023`
 - **設定値:** 力行ノッチの出力パネル番号`(int)`

##### ブレーキノッチの出力
 - **設定名:** `brake = 1023`
 - **設定値:** ブレーキノッチの出力パネル番号`(int)`