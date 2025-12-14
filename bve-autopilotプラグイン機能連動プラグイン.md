# インストール案内
 - 「MetroAtsBridge.dll」と「bve-autopilot-lib.dll」ファイルを同じフォルダに入れてください
 - bve-autopilotプラグインの「autopilot.ini」設定ファイルとMetroAtsBridgeプラグインの「MetroAtsBridgeConfig.ini」設定ファイルを共に配置ください
 - 最後に、VehiclePluginUsing.xmlファイルには**MetroAtsBridge.dllのパスのみ**を指定してください
 - _bve-autopilotがBveEXプラグインではないため、bve-autopilotに必要な情報を提供するために、**新CS-ATC関連の地上子（例：#12、#31）をすべて保留する必要があります**_

# 設定ファイルの説明
bve-autopilotプラグインの設定ファイルについては以下を参照してください：
[bve-autopilot Wiki](https://github.com/magicant/bve-autopilot/wiki)  

MetroAtsBridgeプラグインの設定ファイル名は 「MetroAtsBridgeConfig.ini」です。 
## `[standalonemode]`セクション 
### 単体モードキーの位置
 - **設定名:** `keyposition = Tokyu`
 - **設定値:** キーの位置（単体モード）の名称（下表の通り）
 - **単体モードは必ず書き込むこと**
   - **東急:** `Tokyu`  
   - **メトロ:** `Metro`   
   - **東武:** `Tobu`   
   - **西武:** `Seibu`    
   - **相鉄:** `Sotetsu`   
   - **JR:** `JR`  
   - **東葉:** `ToyoKosoku` 
### 運転切替スイッチ(単体モード)
 - **設定名:** `tasckey = P`
 - **設定値:** 指定したキーボードのキー名（bveのATSキー番号ではない、[詳細は](https://learn.microsoft.com/ja-jp/dotnet/api/system.windows.forms.keys?view=windowsdesktop-8.0)）
  
## `[Keys]`セクション 
### TASCを有効にするキー位置
 - **設定名:** `tascpositions = Tokyu,...`
 - **設定値:** TASCを有効にするキー位置の名称（下表の通り）
   - **東急:** `Tokyu`  
   - **メトロ:** `Metro`   
   - **東武:** `Tobu`   
   - **西武:** `Seibu`    
   - **相鉄:** `Sotetsu`   
   - **JR:** `JR`  
   - **東葉:** `ToyoKosoku`   
### ATOを有効にするキー位置
 - **設定名:** `atopositions = Metro,...`
 - **設定値:** ATOを有効にするキー位置の名称（下表の通り）
   - **東急:** `Tokyu`  
   - **メトロ:** `Metro`   
   - **東武:** `Tobu`   
   - **西武:** `Seibu`    
   - **相鉄:** `Sotetsu`   
   - **JR:** `JR`  
   - **東葉:** `ToyoKosoku`   