# インストール案内
 - 「MetroAtsBridge.dll」と「bve-autopilot-lib.dll」「bve-autopilot-lib64.dll」ファイルを同じフォルダに入れてください
 - bve-autopilotプラグインの「autopilot.ini」設定ファイルとMetroAtsBridgeプラグインの「MetroAtsBridgeConfig.ini」設定ファイルを共に配置ください
 - **MetroAtsBridge は MetroAts 核心プラグイン（MetroAtsCore）を必須依存とします**（単体モードは廃止）。VehiclePluginUsing.xml には MetroAtsCore と **MetroAtsBridge.dll のパス**を指定してください

# 設定ファイルの説明
bve-autopilotプラグインの設定ファイルについては以下を参照してください：
[bve-autopilot Wiki](https://github.com/magicant/bve-autopilot/wiki)  

MetroAtsBridgeプラグインの設定ファイル名は 「MetroAtsBridgeConfig.ini」です。 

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