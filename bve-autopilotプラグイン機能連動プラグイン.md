# インストール案内
 - 「MetroAtsBridge.dll」と「bve-autopilot-lib.dll」「bve-autopilot-lib64.dll」ファイルを同じフォルダに入れてください
 - bve-autopilotプラグインの「autopilot.ini」設定ファイルとMetroAtsBridgeプラグインの「MetroAtsBridgeConfig.ini」設定ファイルを共に配置ください
 - **MetroAtsBridge は MetroAts コアプラグイン（MetroAtsCore）を必須依存とします**（単体モードは廃止）。VehiclePluginUsing.xml には MetroAtsCore と **MetroAtsBridge.dll のパス**を指定してください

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

## `[output]`セクション 
### 出力端子のマッピング（論理名 → 端子）
 - autopilot（C++）は **BVE へ直接書き込みません**。毎フレーム計算した論理出力を、`autopilot.ini` の `[panel]`／`[sound]` セクション（`端子番号 = 論理名`）の割り当てに従って、**MetroAtsBridge から渡されたバッファ（表示端子の内容）へ書き込み**ます。MetroAtsBridge はそのバッファを**まとめて BVE の panel／sound 配列へ書き戻し**ます。つまり、C++ が表示端子の内容を書き、MetroAtsBridge が BVE への最終転送を担います。
 - 各論理名の**既定の端子**は、`autopilot.ini` の `[panel]`／`[sound]` セクションから読み取ります（`端子番号 = 論理名` の形式）。
 - `MetroAtsBridgeConfig.ini` の `[output]` セクションに `論理名 = 端子番号` と記述すると、論理名ごとに出力先を**上書き**できます。上書き時は bridge 側の書き込みと C++ 側の書き込みが**同じ値で二重に行われ**、新しい端子への**再割り当て**が有効になります（既定は `autopilot.ini` の割り当て）。

```ini
; autopilot.ini（既定の端子割り当て。端子番号は例です）
[panel]
194 = atoenabled
208 = tascenabled
196 = tascmonitor
51  = brake

[sound]
300 = atostart
301 = inchingstart
```

```ini
; MetroAtsBridgeConfig.ini（[output] による上書き例）
[output]
brake    = 51    ; パネル出力も同じ書式で変更できます
atostart = 300   ; 「atostart」の出力先をサウンド端子300へ変更
```

### 出力書き込みスイッチ（writepanel / writesound）
 - **設定名:** `writepanel = true`
 - **設定値:** BVE の物理パネル配列（表示端子）への書き込みを行うか`(bool)`（既定`true`）
 - **設定名:** `writesound = true`
 - **設定値:** BVE の物理サウンド配列への書き込みを行うか`(bool)`（既定`true`）

このスイッチは、MetroAtsBridge が読み込み時に **`SetPanelSoundWriteEnabled(panel, sound)`** エクスポートで autopilot（C++）へ通知し、**C++ が表示端子（バッファ）への書き込みを行うか**を制御します（既定は `true`＝書き込む）。`writepanel = false`／`writesound = false` とすると、表示端子への書き込みが止まり、BVE の物理パネル／サウンド配列には反映されなくなります（物理灯は点灯せず、音も鳴りません）。一方、論理出力の毎フレームの計算・取得・記録・公開は継続し、`PanelStates`／`SoundStates`（状態暴露）には影響しません。

```ini
[output]
writepanel = false   ; 物理パネル配列（表示端子）への書き込みを止める（状態公開は継続）
writesound = false   ; 物理サウンド配列への書き込みを止める（状態公開は継続）
```

### 論理状態の公開（MetroAtsBridge）
 - MetroAtsBridge は、autopilot（C++）の各論理出力を登録キー **`MetroAtsBridge`** としてコアプラグインへ公開します。コアプラグインの `TryGetPluginState("MetroAtsBridge", out provider)` で取得し、読み取り専用の状態として参照できます（物理パネル配列を解析する必要はありません）。
 - 論理値は、C++ の論理エクスポート（パネル：`GetPanelOutputCount`／`GetPanelOutputName`／`GetPanelOutputValue`、音声：`GetSoundOutputCount`／`GetSoundOutputName`／`GetSoundOutputValue`）から**毎フレーム取得**され、表示端子（物理配列）とは切り離して更新・公開されます（`writepanel`／`writesound` や端子の再割り当ての影響を受けません）。
 - `provider.PanelStates` … autopilot のパネル論理出力（論理名 → 値）。論理名は C++ 側のパネル出力名簿に一致します（例：`brake`／`power`／`atoenabled`／`tascenabled`／`tascmonitor`／`tascbrake`／`atopower`／`speedlimit` など）。
 - `provider.SoundStates` … autopilot の音声論理出力（論理名 → サウンド制御命令値）。論理名は `atostart`（ATO発進音）と `inchingstart`（インチング開始音）です。値はサウンド制御命令（`BveEx.Extensions.Native.SoundPlayMode`：`Stop`=`-10000`／`PlayLooping`=`0`／`Play`=`1`／`Continue`=`2`）です。
 - 音声論理出力の書き込みは `writesound` に従います（`false` の場合は物理サウンド配列へ書き込まず、状態の公開のみ行います）。
 - この連動には、新しいバージョンの bve-autopilot-lib / bve-autopilot-lib64 が必要です。

# ATO運行モード（多モードATC目標速度）
MetroAts コアの **ATO運行モード**（遅速／平常／回復）に対応します。ATO 有効時、BVE 信号の index（CS-ATC 意味）をモード別の**目標速度（km/h）**へ換算し、autopilot（C++）へ下発します。

 - 目標速度の換算表は **MetroAtsBridge 側（C#）に内蔵**されています。`MetroAtsBridgeConfig.ini` での設定は**不要**です（ini キーの追加もありません）。
 - モードはコアの状態キー `ato_mode`（= `MetroAts.ATORunningModeValue`、0=遅速 / 1=平常 / 2=回復）を毎フレーム読み取り、コア側の **Space + I/J** による切替へ自動追従します。
 - 下発は **ATO が有効なとき**（`setATOTASCStatus(2)` を下発している同じ分岐）のみです。**TASC・手動運転には影響しません**。
 - 「現在の閉塞」（pointer-1）と「次閉塞」の各信号 index を、そのときのモードで目標速度へ換算し、autopilot の新規エクスポート **`ATO_setBlockTargetSpeed(index, kmh)`** で下発します。C++ 側は受け取った index の信号速度表を書き換え、ATO の参照速度として使用します（値が変化したときのみ再計算）。
 - デジタル現示の index は **11/12=10、13=15、…、32=110、33=120**（5 km/h 刻み、31=105）です。停止（01/02）・構内（Sxx/SORP）・無効などの index は **0** になります。
 - ORP（index 35）は **ORP35 相当**（遅速20／平常30／回復32）を使用します。

## 目標速度表（現示 → 遅速／平常／回復、km/h）
|現示(km/h)|遅速|平常|回復|
|:---:|:---:|:---:|:---:|
|110|95|105|107|
|100|85|95|97|
|95|80|90|92|
|90|75|85|87|
|85|70|80|82|
|80|65|75|77|
|75|60|70|72|
|70|55|65|67|
|65|50|60|62|
|60|45|55|57|
|55|40|50|52|
|50|35|45|47|
|45|30|40|42|
|40|25|35|37|
|35|20|30|32|
|30|20|25|27|
|25|20|20|22|
|20|15|15|17|
|15|10|10|12|
|10|5|5|7|
|105※|90|100|102|
|120※|105|115|117|
|ORP35|20|30|32|
|01/02・構内(Sxx/SORP)・無効|0|0|0|

 - ※105・120 の行は同じモード差分から推算した値です（実際の路線の現示は通常 110 km/h まで）。
 - この機能には、`ATO_setBlockTargetSpeed` エクスポートを含む**新しいバージョンの bve-autopilot-lib / bve-autopilot-lib64** が必要です。