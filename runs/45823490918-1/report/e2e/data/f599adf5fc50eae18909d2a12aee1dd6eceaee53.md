# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: visual.spec.ts >> UI: 部品（暗い配色） >> C-3: 開いたヘルプ
- Location: e2e/visual.spec.ts:703:7

# Error details

```
Error: expect(locator).toHaveScreenshot(expected) failed

Locator: locator('#helpMenu .pop')
  254 pixels (ratio 0.01 of all image pixels) are different.

  Snapshot: help-menu-dark.png

Call log:
  - Expect "toHaveScreenshot(help-menu-dark.png)" locator('#helpMenu .pop') with timeout 5000ms
    - verifying given screenshot expectation
  - waiting for locator('#helpMenu .pop')
    - locator resolved to <div class="pop">…</div>
  - taking element screenshot
    - disabled all CSS animations
  - waiting for fonts to load...
  - fonts loaded
  - attempting scroll into view action
    - waiting for element to be stable
  - 254 pixels (ratio 0.01 of all image pixels) are different.
  - waiting 100ms before taking screenshot
  - waiting for locator('#helpMenu .pop')
    - locator resolved to <div class="pop">…</div>
  - taking element screenshot
    - disabled all CSS animations
  - waiting for fonts to load...
  - fonts loaded
  - attempting scroll into view action
    - waiting for element to be stable
  - captured a stable screenshot
  - 254 pixels (ratio 0.01 of all image pixels) are different.

```

# Page snapshot

```yaml
- generic [ref=e2]:
  - banner [ref=e3]:
    - heading "Modelith" [level=1] [ref=e4]
    - navigation "メニュー" [ref=e10]:
      - group [ref=e11]:
        - generic "ファイル" [ref=e12] [cursor=pointer]
      - group [ref=e13]:
        - generic "編集" [ref=e14] [cursor=pointer]
      - group [ref=e15]:
        - generic "表示" [ref=e16] [cursor=pointer]
        - text: ✓ ✓ ✓ ✓
      - group [ref=e17]:
        - generic "図" [ref=e18] [cursor=pointer]
      - group [ref=e19]:
        - generic "プラグイン" [ref=e20] [cursor=pointer]
      - group [ref=e21]:
        - generic "ヘルプ" [active] [ref=e22] [cursor=pointer]
        - generic [ref=e23]:
          - link "不具合・要望を送る（GitHub）" [ref=e24] [cursor=pointer]:
            - /url: https://github.com/modelith/modelith/issues/new/choose
          - link "このバージョンのテスト結果" [ref=e25] [cursor=pointer]:
            - /url: reports/requirements.html
          - link "ソースコード" [ref=e26] [cursor=pointer]:
            - /url: https://github.com/modelith/modelith/tree/adc9980cdc04ee288d0d0bb730f2c71643335956
          - link "ライセンス（AGPL-3.0＋プラグイン例外）" [ref=e27] [cursor=pointer]:
            - /url: https://github.com/modelith/modelith/blob/adc9980cdc04ee288d0d0bb730f2c71643335956/README.md#license
          - link "同梱ソフトウェアのライセンス" [ref=e28] [cursor=pointer]:
            - /url: licenses.txt
          - generic [ref=e29]: Copyright (C) 2026 The Modelith Authors無保証です。上のライセンスの条件で再配布・改変できます。
          - generic [ref=e30]: SysML®・OMG® は Object Management Group, Inc. の登録商標、KerML™ は同社の商標です。Modelith は OMG と関係がなく、その認定・推奨も受けていません。
          - generic [ref=e31]: Modelith 0.0.0 (0000000)保存形式や操作は予告なく変わります。保存先の無い文書は、このブラウザの下書きにだけ残ります。手元に残すには「ファイル → 名前を付けて保存」。
    - group "履歴" [ref=e32]:
      - button "元に戻す" [disabled] [ref=e33]
      - button "やり直す" [disabled] [ref=e37]
    - generic "テキストと図の同期状態" [ref=e41]: 同期済み
  - main [ref=e44]:
    - complementary "サイドバー" [ref=e45]:
      - tablist "サイドバーの切り替え" [ref=e46]:
        - tab "エクスプローラー" [selected] [ref=e47] [cursor=pointer]
        - tab "モデル" [ref=e48] [cursor=pointer]
        - tab "図" [ref=e49] [cursor=pointer]
      - tree "ファイル" [ref=e51]:
        - generic [ref=e52]:
          - generic [ref=e53]: 開いているファイル
          - button "＋" [ref=e54] [cursor=pointer]
        - generic "保存先なし（ブラウザに下書き保存）" [ref=e55] [cursor=pointer]:
          - generic [ref=e56]: ✎
          - generic [ref=e57]: electric-kettle.sysml
          - button "閉じる" [ref=e58]: ×
        - generic [ref=e59]: フォルダ
        - generic [ref=e61]:
          - text: フォルダを開くと、中の .sysml ファイルを一覧して編集・上書き保存できます。
          - button "フォルダを開く" [ref=e62] [cursor=pointer]
    - separator "ツリーの幅を変更" [ref=e63]
    - region "図" [ref=e64]:
      - tablist "図のタブ" [ref=e65]:
        - tab "トレーサビリティ タブを閉じる" [selected] [ref=e66] [cursor=pointer]:
          - img [aria-hidden] [ref=e67]:
            - generic [ref=e69]: R
          - generic [ref=e70]: トレーサビリティ
          - button "タブを閉じる" [ref=e71]: ×
        - tab "制御ループ タブを閉じる" [ref=e72] [cursor=pointer]:
          - img [aria-hidden] [ref=e73]:
            - generic [ref=e75]: Cs
          - generic [ref=e76]: 制御ループ
          - button "タブを閉じる" [ref=e77]: ×
        - tab "ibd Kettle タブを閉じる" [ref=e78] [cursor=pointer]:
          - img [aria-hidden] [ref=e79]:
            - generic [ref=e81]: P
          - generic [ref=e82]: ibd Kettle
          - button "タブを閉じる" [ref=e83]: ×
        - tab "sd BoilAndKeepWarm タブを閉じる" [ref=e84] [cursor=pointer]:
          - img [aria-hidden] [ref=e85]:
            - generic [ref=e87]: Oc
          - generic [ref=e88]: sd BoilAndKeepWarm
          - button "タブを閉じる" [ref=e89]: ×
        - group [ref=e90]:
          - generic "図を開く" [ref=e91] [cursor=pointer]: ＋
      - generic [ref=e92]:
        - toolbar "要素パレット" [ref=e93]:
          - button "選択" [pressed] [ref=e94] [cursor=pointer]
          - button "移動" [ref=e98] [cursor=pointer]
          - button "関心事" [ref=e103] [cursor=pointer]:
            - img [aria-hidden] [ref=e104]:
              - generic [ref=e106]: Cn
          - button "要求" [ref=e108] [cursor=pointer]:
            - img [aria-hidden] [ref=e109]:
              - generic [ref=e111]: R
          - button "検証" [ref=e113] [cursor=pointer]:
            - img [aria-hidden] [ref=e114]:
              - generic [ref=e116]: V
          - button "解析" [ref=e118] [cursor=pointer]:
            - img [aria-hidden] [ref=e119]:
              - generic [ref=e121]: An
          - button "部品定義" [ref=e123] [cursor=pointer]:
            - img [aria-hidden] [ref=e124]:
              - generic [ref=e126]: P
        - generic [ref=e128]:
          - generic [ref=e129]:
            - text: フェーズ
            - combobox "フェーズ" [ref=e130]:
              - option "すべて" [selected]
              - option "利用者要求（7）"
              - option "システム要求（4）"
              - option "方式設計（29）"
              - option "検証（3）"
          - button "トレースの抜け 1 件" [ref=e131] [cursor=pointer]
        - button "新しい図を作成" [ref=e132] [cursor=pointer]
        - button "線：直角" [ref=e133] [cursor=pointer]
        - button "整列" [ref=e134] [cursor=pointer]
      - generic [ref=e135]:
        - img [ref=e136]:
          - generic [ref=e137]:
            - generic [ref=e138]:
              - generic [ref=e139]:
                - generic [ref=e141] [cursor=pointer]
                - generic [ref=e142]: k1
              - generic [ref=e143]:
                - generic [ref=e145] [cursor=pointer]
                - generic [ref=e146]: k2
              - generic [ref=e147]:
                - generic [ref=e149] [cursor=pointer]
                - generic [ref=e150]: k3
              - generic [ref=e151]:
                - generic [ref=e153] [cursor=pointer]
                - generic [ref=e154]: boil
              - generic [ref=e155]:
                - generic [ref=e157] [cursor=pointer]
                - generic [ref=e158]: «frame»
              - generic [ref=e159]:
                - generic [ref=e161] [cursor=pointer]
                - generic [ref=e162]: «frame»
              - generic [ref=e163]:
                - generic [ref=e165] [cursor=pointer]
                - generic [ref=e166]: «derive»
              - generic [ref=e167]:
                - generic [ref=e169] [cursor=pointer]
                - generic [ref=e170]: «derive»
              - generic [ref=e171]:
                - generic [ref=e173] [cursor=pointer]
                - generic [ref=e174]: «derive»
              - generic [ref=e175]:
                - generic [ref=e177] [cursor=pointer]
                - generic [ref=e178]: «satisfy»
              - generic [ref=e179]:
                - generic [ref=e181] [cursor=pointer]
                - generic [ref=e182]: «satisfy»
              - generic [ref=e183]:
                - generic [ref=e185] [cursor=pointer]
                - generic [ref=e186]: «satisfy»
              - generic [ref=e187]:
                - generic [ref=e189] [cursor=pointer]
                - generic [ref=e190]: «verify»
              - generic [ref=e191]:
                - generic [ref=e193] [cursor=pointer]
                - generic [ref=e194]: «verify»
            - generic [ref=e195]:
              - generic [ref=e196]:
                - generic [ref=e199]: «concern def»
                - generic [ref=e200]: 利用者要求（継承）
                - generic [ref=e201]: Convenience
                - generic [ref=e202]: 少ない待ち時間で、飲みたい温度のお湯
                - generic [ref=e203]: が手に入ること
              - generic [ref=e204]:
                - generic [ref=e207]: «concern def»
                - generic [ref=e208]: 利用者要求（継承）
                - generic [ref=e209]: Safety
                - generic [ref=e210]: 空だき・転倒・やけどの危険がないこと
              - generic [ref=e211]:
                - generic [ref=e214]: «requirement def»
                - generic [ref=e215]: 利用者要求（継承）
                - generic [ref=e216]: <'N1'> QuickBoilNeed
                - generic [ref=e217]: 朝の支度の間にお湯が沸くこと
              - generic [ref=e218]:
                - generic [ref=e221]: «requirement def»
                - generic [ref=e222]: 利用者要求（継承）
                - generic [ref=e223]: <'N2'> KeepWarmNeed
                - generic [ref=e224]: 選んだ温度のお湯をしばらく保てること
              - generic [ref=e225]:
                - generic [ref=e228]: «requirement def»
                - generic [ref=e229]: 利用者要求（継承）
                - generic [ref=e230]: <'N3'> SafeUseNeed
                - generic [ref=e231]: うっかり空だきしても危なくないこと
              - generic [ref=e232]:
                - generic [ref=e235]: «requirement def»
                - generic [ref=e236]: システム要求（継承）
                - generic [ref=e237]: <'K1'> BoilTimeReq
                - generic [ref=e238]: 水 1.0 L を 20 ℃ から 100 ℃ まで 5
                - generic [ref=e239]: 分以内に沸かすこと
                - generic [ref=e240]: "{ boilTime <= maxBoilTime }"
              - generic [ref=e241]:
                - generic [ref=e244]: «requirement def»
                - generic [ref=e245]: システム要求（継承）
                - generic [ref=e246]: <'K2'> KeepWarmAccuracyReq
                - generic [ref=e247]: 保温中の水温を設定温度の ±3 ℃ 以内に
                - generic [ref=e248]: 保つこと
                - generic [ref=e249]: "{ tempError <= 3 [K] }"
              - generic [ref=e250]:
                - generic [ref=e253]: «requirement def»
                - generic [ref=e254]: システム要求（継承）
                - generic [ref=e255]: <'K3'> DryBoilCutoffReq
                - generic [ref=e256]: 空だきを検知したら 10 s 以内にヒータ
                - generic [ref=e257]: ーを切ること
                - generic [ref=e258]: "{ cutoffTime <= 10 [s] }"
                - generic "トレースの抜け： この要求を確かめる検証がありません" [ref=e259]: "!"
              - generic [ref=e262]:
                - generic [ref=e265]: «requirement»
                - generic [ref=e266]: システム要求（継承）
                - generic [ref=e267]: kettleRequirements
              - generic [ref=e268]:
                - generic [ref=e271]: «part def»
                - generic [ref=e272]: 方式設計（継承）
                - generic [ref=e273]: HeaterController
                - generic [ref=e274]: target = 100 [degC]
              - generic [ref=e275]:
                - generic [ref=e278]: «part def»
                - generic [ref=e279]: 方式設計（継承）
                - generic [ref=e280]: Heater
              - generic [ref=e281]:
                - generic [ref=e284]: «analysis def»
                - generic [ref=e285]: 検証（継承）
                - generic [ref=e286]: BoilTimeAnalysis
                - generic [ref=e287]: 定格電力と熱損失から沸騰までの時間を
                - generic [ref=e288]: 求める
              - generic [ref=e289]:
                - generic [ref=e292]: «verification def»
                - generic [ref=e293]: 検証（継承）
                - generic [ref=e294]: BoilTest
              - generic [ref=e295]:
                - generic [ref=e298]: «verification def»
                - generic [ref=e299]: 検証（継承）
                - generic [ref=e300]: KeepWarmTest
        - generic [ref=e301]:
          - button "拡大" [ref=e302] [cursor=pointer]: +
          - button "縮小" [ref=e303] [cursor=pointer]: −
          - button "全体を表示" [ref=e304] [cursor=pointer]: 全体
          - button "全体図の表示" [pressed] [ref=e305] [cursor=pointer]: 全体図
        - generic [ref=e307]:
          - generic [ref=e308]: 全体図
          - button "全体図を閉じる" [ref=e309] [cursor=pointer]: ×
    - separator "テキストの幅を変更" [ref=e336]
    - region "SysML v2 テキスト" [ref=e337]:
      - generic [ref=e338]:
        - generic [ref=e339]: electric-kettle.sysml
        - generic [ref=e340]: SysML v2 テキスト：要素 44、関係 52
      - generic [ref=e341]:
        - generic [aria-hidden]: "/* * 電気ケトル（湯沸かしと保温） * Modelith のサンプルモデル。要求 → 構造 → 制御 → 振る舞い → 検証 を一つのモデルで管理する。 */ package ElectricKettle { private import ISQ::*; private import SI::*; private import ScalarValues::*; // フェーズ管理：要素やパッケージに @Phase を付けて分類する（パッケージに付けると中の要素が継承） metadata def Phase { attribute stage : PhaseKind; } enum def PhaseKind { enum StakeholderNeeds; enum SystemRequirements; enum Architecture; enum Verification; } // --------------------------------------------------------------- // 1. 利用者と関心事 // --------------------------------------------------------------- package Users { @Phase { stage = PhaseKind::StakeholderNeeds; } part def User; part def Regulator; concern def Convenience { doc /* 少ない待ち時間で、飲みたい温度のお湯が手に入ること */ stakeholder user : User; } concern def Safety { doc /* 空だき・転倒・やけどの危険がないこと */ stakeholder user : User; stakeholder regulator : Regulator; } requirement def <'N1'> QuickBoilNeed { doc /* 朝の支度の間にお湯が沸くこと */ } requirement def <'N2'> KeepWarmNeed { doc /* 選んだ温度のお湯をしばらく保てること */ } requirement def <'N3'> SafeUseNeed { doc /* うっかり空だきしても危なくないこと */ } } // --------------------------------------------------------------- // 2. システム要求 // --------------------------------------------------------------- package Requirements { @Phase { stage = PhaseKind::SystemRequirements; } private import Users::*; private import Structure::*; requirement def <'K1'> BoilTimeReq { doc /* 水 1.0 L を 20 ℃ から 100 ℃ まで 5 分以内に沸かすこと */ subject kettle : Kettle; attribute boilTime : TimeValue; attribute maxBoilTime : TimeValue = 300 [s]; require constraint { boilTime <= maxBoilTime } } requirement def <'K2'> KeepWarmAccuracyReq { doc /* 保温中の水温を設定温度の ±3 ℃ 以内に保つこと */ subject kettle : Kettle; attribute tempError : TemperatureValue; require constraint { tempError <= 3 [K] } } requirement def <'K3'> DryBoilCutoffReq { doc /* 空だきを検知したら 10 s 以内にヒーターを切ること */ subject kettle : Kettle; attribute cutoffTime : TimeValue; require constraint { cutoffTime <= 10 [s] } } requirement kettleRequirements { subject kettle : Kettle; frame concern convenience : Convenience; frame concern safety : Safety; requirement k1 : BoilTimeReq; requirement k2 : KeepWarmAccuracyReq; requirement k3 : DryBoilCutoffReq; } #derivation dependency from BoilTimeReq to QuickBoilNeed; #derivation dependency from KeepWarmAccuracyReq to KeepWarmNeed; #derivation dependency from DryBoilCutoffReq to SafeUseNeed; } // --------------------------------------------------------------- // 3. 構造 // --------------------------------------------------------------- package Structure { @Phase { stage = PhaseKind::Architecture; } private import Signals::*; private import Physics::*; attribute def KettleParams { attribute capacity : VolumeValue = 1.0 [L]; attribute heaterPower : PowerValue = 1250 [W]; attribute hysteresis : TemperatureValue = 2 [K]; } part def Kettle { attribute params : KettleParams; part panel : ControlPanel; part sensor : TempSensor; part controller : HeaterController; part heater : Heater; part water : WaterVessel; interface modeIf : ModeInterface connect panel.modeOut to controller.modeIn; interface tempIf : TempInterface connect sensor.tempOut to controller.tempIn; interface powerIf : PowerInterface connect controller.powerOut to heater.powerIn; flow of Heat from heater.heatOut to water.heatIn; flow of Temperature from water.tempOut to sensor.tempIn; } part def ControlPanel { port modeOut : ModePort; } part def TempSensor { port tempIn : ~TempPort; port tempOut : TempPort; } part def HeaterController { attribute target : TemperatureValue = 100 [degC]; port modeIn : ~ModePort; port tempIn : ~TempPort; port powerOut : PowerPort; exhibit state modes : Behavior::KettleStates; perform action control : Behavior::ControlStep; constraint law : OnOffLaw; } part def Heater { port powerIn : ~PowerPort; port heatOut : HeatPort; } part def WaterVessel { doc /* 制御対象：水の温度 */ port heatIn : ~HeatPort; port tempOut : TempPort; constraint balance : HeatBalance; } } // --------------------------------------------------------------- // 4. 信号とインタフェース // --------------------------------------------------------------- package Signals { @Phase { stage = PhaseKind::Architecture; } item def Mode { attribute target : TemperatureValue; } item def Temperature { attribute value : TemperatureValue; } item def PowerCmd { attribute on : Boolean; } item def Heat { attribute power : PowerValue; } port def ModePort { out item mode : Mode; } port def TempPort { out item temp : Temperature; } port def PowerPort { out item cmd : PowerCmd; } port def HeatPort { out item heat : Heat; } interface def ModeInterface { end src : ModePort; end dst : ~ModePort; } interface def TempInterface { end src : TempPort; end dst : ~TempPort; } interface def PowerInterface { end src : PowerPort; end dst : ~PowerPort; } } // --------------------------------------------------------------- // 5. 物理と制御則（制約式） // --------------------------------------------------------------- package Physics { @Phase { stage = PhaseKind::Architecture; } constraint def HeatBalance { doc /* 水の熱容量 × 温度変化 = 加熱 − 放熱 */ in c : Real; in mass : MassValue; in dTdt : Real; in P : PowerValue; in loss : PowerValue; c * mass * dTdt == P - loss } constraint def OnOffLaw { doc /* 設定温度から hysteresis だけ下がったら加熱を再開する */ in T : TemperatureValue; in target : TemperatureValue; in hysteresis : TemperatureValue; in on : Boolean; on == (T < target - hysteresis) } } // --------------------------------------------------------------- // 6. 振る舞い // --------------------------------------------------------------- package Behavior { @Phase { stage = PhaseKind::Architecture; } private import Signals::*; state def KettleStates { entry; then idle; state idle; state heating; state keepWarm; state fault; transition idle_to_heat first idle accept StartPressed then heating; transition heat_to_warm first heating accept TargetReached then keepWarm; transition warm_to_heat first keepWarm accept TooCool then heating; transition heat_to_fault first heating accept DryDetected then fault; transition fault_to_idle first fault accept Lifted then idle; } item def StartPressed; item def TargetReached; item def TooCool; item def DryDetected; item def Lifted; action def ControlStep { doc /* 0.5 s ごとに実行する制御の 1 ステップ */ in item temp : Temperature; in item mode : Mode; out item cmd : PowerCmd; action readSensor; then action checkDryBoil; then action decideHeater; then action writeOutput; } } // --------------------------------------------------------------- // 7. シナリオ // --------------------------------------------------------------- package Scenarios { @Phase { stage = PhaseKind::Architecture; } private import Structure::*; private import Signals::*; occurrence def BoilAndKeepWarm { doc /* 湯沸かしを始め、沸いたら保温に切り替わるまで */ part user : Users::User; part panel : ControlPanel; part controller : HeaterController; part heater : Heater; part sensor : TempSensor; message pressStart of Mode from user to panel; then message selectMode of Mode from panel to controller; then message heatOn of PowerCmd from controller to heater; then message reached of Temperature from sensor to controller; then message heatOff of PowerCmd from controller to heater; } } // --------------------------------------------------------------- // 8. 要求の充足 // --------------------------------------------------------------- package Allocation { @Phase { stage = PhaseKind::Architecture; } private import Requirements::*; private import Structure::*; part kettle : Kettle; satisfy kettleRequirements.k1 by kettle.heater; satisfy kettleRequirements.k2 by kettle.controller; satisfy kettleRequirements.k3 by kettle.controller; } // --------------------------------------------------------------- // 9. 解析と検証 // --------------------------------------------------------------- package Verification { @Phase { stage = PhaseKind::Verification; } private import Requirements::*; private import Structure::*; analysis def BoilTimeAnalysis { doc /* 定格電力と熱損失から沸騰までの時間を求める */ subject kettle : Kettle; in attribute startTemp : TemperatureValue = 20 [degC]; return attribute boilTime : TimeValue; } verification def BoilTest { subject kettle : Kettle; objective { verify kettleRequirements.k1; } analysis boil : BoilTimeAnalysis; return verdict : VerdictKind; } verification def KeepWarmTest { subject kettle : Kettle; objective { verify kettleRequirements.k2; } return verdict : VerdictKind; } } }"
        - textbox "SysML v2 テキスト" [ref=e342]: "/* * 電気ケトル（湯沸かしと保温） * Modelith のサンプルモデル。要求 → 構造 → 制御 → 振る舞い → 検証 を一つのモデルで管理する。 */ package ElectricKettle { private import ISQ::*; private import SI::*; private import ScalarValues::*; // フェーズ管理：要素やパッケージに @Phase を付けて分類する（パッケージに付けると中の要素が継承） metadata def Phase { attribute stage : PhaseKind; } enum def PhaseKind { enum StakeholderNeeds; enum SystemRequirements; enum Architecture; enum Verification; } // --------------------------------------------------------------- // 1. 利用者と関心事 // --------------------------------------------------------------- package Users { @Phase { stage = PhaseKind::StakeholderNeeds; } part def User; part def Regulator; concern def Convenience { doc /* 少ない待ち時間で、飲みたい温度のお湯が手に入ること */ stakeholder user : User; } concern def Safety { doc /* 空だき・転倒・やけどの危険がないこと */ stakeholder user : User; stakeholder regulator : Regulator; } requirement def <'N1'> QuickBoilNeed { doc /* 朝の支度の間にお湯が沸くこと */ } requirement def <'N2'> KeepWarmNeed { doc /* 選んだ温度のお湯をしばらく保てること */ } requirement def <'N3'> SafeUseNeed { doc /* うっかり空だきしても危なくないこと */ } } // --------------------------------------------------------------- // 2. システム要求 // --------------------------------------------------------------- package Requirements { @Phase { stage = PhaseKind::SystemRequirements; } private import Users::*; private import Structure::*; requirement def <'K1'> BoilTimeReq { doc /* 水 1.0 L を 20 ℃ から 100 ℃ まで 5 分以内に沸かすこと */ subject kettle : Kettle; attribute boilTime : TimeValue; attribute maxBoilTime : TimeValue = 300 [s]; require constraint { boilTime <= maxBoilTime } } requirement def <'K2'> KeepWarmAccuracyReq { doc /* 保温中の水温を設定温度の ±3 ℃ 以内に保つこと */ subject kettle : Kettle; attribute tempError : TemperatureValue; require constraint { tempError <= 3 [K] } } requirement def <'K3'> DryBoilCutoffReq { doc /* 空だきを検知したら 10 s 以内にヒーターを切ること */ subject kettle : Kettle; attribute cutoffTime : TimeValue; require constraint { cutoffTime <= 10 [s] } } requirement kettleRequirements { subject kettle : Kettle; frame concern convenience : Convenience; frame concern safety : Safety; requirement k1 : BoilTimeReq; requirement k2 : KeepWarmAccuracyReq; requirement k3 : DryBoilCutoffReq; } #derivation dependency from BoilTimeReq to QuickBoilNeed; #derivation dependency from KeepWarmAccuracyReq to KeepWarmNeed; #derivation dependency from DryBoilCutoffReq to SafeUseNeed; } // --------------------------------------------------------------- // 3. 構造 // --------------------------------------------------------------- package Structure { @Phase { stage = PhaseKind::Architecture; } private import Signals::*; private import Physics::*; attribute def KettleParams { attribute capacity : VolumeValue = 1.0 [L]; attribute heaterPower : PowerValue = 1250 [W]; attribute hysteresis : TemperatureValue = 2 [K]; } part def Kettle { attribute params : KettleParams; part panel : ControlPanel; part sensor : TempSensor; part controller : HeaterController; part heater : Heater; part water : WaterVessel; interface modeIf : ModeInterface connect panel.modeOut to controller.modeIn; interface tempIf : TempInterface connect sensor.tempOut to controller.tempIn; interface powerIf : PowerInterface connect controller.powerOut to heater.powerIn; flow of Heat from heater.heatOut to water.heatIn; flow of Temperature from water.tempOut to sensor.tempIn; } part def ControlPanel { port modeOut : ModePort; } part def TempSensor { port tempIn : ~TempPort; port tempOut : TempPort; } part def HeaterController { attribute target : TemperatureValue = 100 [degC]; port modeIn : ~ModePort; port tempIn : ~TempPort; port powerOut : PowerPort; exhibit state modes : Behavior::KettleStates; perform action control : Behavior::ControlStep; constraint law : OnOffLaw; } part def Heater { port powerIn : ~PowerPort; port heatOut : HeatPort; } part def WaterVessel { doc /* 制御対象：水の温度 */ port heatIn : ~HeatPort; port tempOut : TempPort; constraint balance : HeatBalance; } } // --------------------------------------------------------------- // 4. 信号とインタフェース // --------------------------------------------------------------- package Signals { @Phase { stage = PhaseKind::Architecture; } item def Mode { attribute target : TemperatureValue; } item def Temperature { attribute value : TemperatureValue; } item def PowerCmd { attribute on : Boolean; } item def Heat { attribute power : PowerValue; } port def ModePort { out item mode : Mode; } port def TempPort { out item temp : Temperature; } port def PowerPort { out item cmd : PowerCmd; } port def HeatPort { out item heat : Heat; } interface def ModeInterface { end src : ModePort; end dst : ~ModePort; } interface def TempInterface { end src : TempPort; end dst : ~TempPort; } interface def PowerInterface { end src : PowerPort; end dst : ~PowerPort; } } // --------------------------------------------------------------- // 5. 物理と制御則（制約式） // --------------------------------------------------------------- package Physics { @Phase { stage = PhaseKind::Architecture; } constraint def HeatBalance { doc /* 水の熱容量 × 温度変化 = 加熱 − 放熱 */ in c : Real; in mass : MassValue; in dTdt : Real; in P : PowerValue; in loss : PowerValue; c * mass * dTdt == P - loss } constraint def OnOffLaw { doc /* 設定温度から hysteresis だけ下がったら加熱を再開する */ in T : TemperatureValue; in target : TemperatureValue; in hysteresis : TemperatureValue; in on : Boolean; on == (T < target - hysteresis) } } // --------------------------------------------------------------- // 6. 振る舞い // --------------------------------------------------------------- package Behavior { @Phase { stage = PhaseKind::Architecture; } private import Signals::*; state def KettleStates { entry; then idle; state idle; state heating; state keepWarm; state fault; transition idle_to_heat first idle accept StartPressed then heating; transition heat_to_warm first heating accept TargetReached then keepWarm; transition warm_to_heat first keepWarm accept TooCool then heating; transition heat_to_fault first heating accept DryDetected then fault; transition fault_to_idle first fault accept Lifted then idle; } item def StartPressed; item def TargetReached; item def TooCool; item def DryDetected; item def Lifted; action def ControlStep { doc /* 0.5 s ごとに実行する制御の 1 ステップ */ in item temp : Temperature; in item mode : Mode; out item cmd : PowerCmd; action readSensor; then action checkDryBoil; then action decideHeater; then action writeOutput; } } // --------------------------------------------------------------- // 7. シナリオ // --------------------------------------------------------------- package Scenarios { @Phase { stage = PhaseKind::Architecture; } private import Structure::*; private import Signals::*; occurrence def BoilAndKeepWarm { doc /* 湯沸かしを始め、沸いたら保温に切り替わるまで */ part user : Users::User; part panel : ControlPanel; part controller : HeaterController; part heater : Heater; part sensor : TempSensor; message pressStart of Mode from user to panel; then message selectMode of Mode from panel to controller; then message heatOn of PowerCmd from controller to heater; then message reached of Temperature from sensor to controller; then message heatOff of PowerCmd from controller to heater; } } // --------------------------------------------------------------- // 8. 要求の充足 // --------------------------------------------------------------- package Allocation { @Phase { stage = PhaseKind::Architecture; } private import Requirements::*; private import Structure::*; part kettle : Kettle; satisfy kettleRequirements.k1 by kettle.heater; satisfy kettleRequirements.k2 by kettle.controller; satisfy kettleRequirements.k3 by kettle.controller; } // --------------------------------------------------------------- // 9. 解析と検証 // --------------------------------------------------------------- package Verification { @Phase { stage = PhaseKind::Verification; } private import Requirements::*; private import Structure::*; analysis def BoilTimeAnalysis { doc /* 定格電力と熱損失から沸騰までの時間を求める */ subject kettle : Kettle; in attribute startTemp : TemperatureValue = 20 [degC]; return attribute boilTime : TimeValue; } verification def BoilTest { subject kettle : Kettle; objective { verify kettleRequirements.k1; } analysis boil : BoilTimeAnalysis; return verdict : VerdictKind; } verification def KeepWarmTest { subject kettle : Kettle; objective { verify kettleRequirements.k2; } return verdict : VerdictKind; } } }"
      - generic [ref=e343]:
        - generic [ref=e344]:
          - generic [ref=e345]: 問題 1 件
          - button "知らせの重さ…" [ref=e346] [cursor=pointer]
          - button "すべてコピー" [ref=e347] [cursor=pointer]
        - button "△ 64 行目：<'K3'> DryBoilCutoffReq：この要求を確かめる検証がありません（verify）" [ref=e348] [cursor=pointer]
```

# Test source

```ts
  612 |     title: "F-PLUG-9: 追加されていないプラグインの案内（エクスプローラーと問題一覧）",
  613 |     shot: "plugin-missing",
  614 |     act: async (page) => {
  615 |       await openPluginProject(page, { [PLUGIN_ID]: { version: "0.1.0", enabled: true } });
  616 |       await expect(page.locator("#explorer .plugnote")).toBeVisible();
  617 |       return [page.locator(".treepane"), page.locator("#problems")];
  618 |     },
  619 |   },
  620 |   {
  621 |     title: "F-PLUG-8: プラグインを追加する前の確認",
  622 |     shot: "plugin-add",
  623 |     act: async (page) => {
  624 |       await openPluginProject(page, {});
  625 |       await putFiles(page, { "modelith-plugin.json": PLUGIN_MANIFEST, "rules.yaml": PLUGIN_RULES }, "trace-rules");
  626 |       await pickDirNext(page, "trace-rules");
  627 |       await openPluginList(page);
  628 |       await page.locator("#pluginsAdd").click();
  629 |       await expect(page.locator("#dialogText")).toContainText("を追加します");
  630 |       return [page.locator("#dialog .box")];
  631 |     },
  632 |   },
  633 |   {
  634 |     title: "F-PLUG-8: フォルダを開いていないときに、画面に機能を追加するプラグインを追加する前の確認（このブラウザだけを選べる）",
  635 |     shot: "plugin-add-browser",
  636 |     act: async (page) => {
  637 |       await putFiles(page, { "modelith-plugin.json": SCRIPT_MANIFEST, "main.js": SCRIPT_CODE }, "sync-plugin");
  638 |       await pickDirNext(page, "sync-plugin");
  639 |       await openPluginList(page);
  640 |       await page.locator("#pluginsAdd").click();
  641 |       await expect(page.locator('#dialogPick input[value="browser"]')).toBeChecked();
  642 |       return [page.locator("#dialog .box")];
  643 |     },
  644 |   },
  645 |   {
  646 |     title: "F-PLUG-6: プラグインの実行の許可（外部と通信できるプラグイン）",
  647 |     shot: "plugin-trust",
  648 |     act: async (page) => {
  649 |       await openScriptProject(page, { [SCRIPT_ID]: { version: "1.2.0", enabled: true } }, installedScript());
  650 |       return [page.locator("#dialog .box")];
  651 |     },
  652 |   },
  653 |   {
  654 |     title: "F-PLUG-6・F-PLUG-8: 実行中の TypeScript のプラグインと、チェックルールのプラグインの一覧",
  655 |     shot: "plugin-list-script",
  656 |     act: async (page) => {
  657 |       await openScriptProject(page, { [SCRIPT_ID]: { version: "1.2.0", enabled: true }, [PLUGIN_ID]: { version: "0.1.0", enabled: true } }, { ...installedScript(), ...installedPlugin() });
  658 |       await page.locator('#dialogButtons [data-id="allow"]').click();
  659 |       await openPluginList(page);
  660 |       await expect(page.locator(`#plugins .plug[data-plugin="${SCRIPT_ID}"] .pst`)).toHaveText("実行中");
  661 |       return [page.locator("#plugins .box")];
  662 |     },
  663 |   },
  664 |   {
  665 |     title: "F-PLUG-8: このブラウザに追加したプラグイン（実行中と、プロジェクトのものを優先しているもの）の一覧",
  666 |     shot: "plugin-list-browser",
  667 |     act: async (page) => {
  668 |       await putBrowserPlugin(page, {
  669 |         id: SCRIPT_ID,
  670 |         enabled: true,
  671 |         info: { id: SCRIPT_ID, name: "要求の同期", version: "1.2.0", runtime: "browser", main: "main.js", permissions: ["model:read", "edits:propose", "network"] },
  672 |         files: { "modelith-plugin.json": SCRIPT_MANIFEST, "main.js": SCRIPT_CODE },
  673 |       });
  674 |       await putBrowserPlugin(page, {
  675 |         id: PLUGIN_ID,
  676 |         enabled: true,
  677 |         info: { id: PLUGIN_ID, name: "トレーサビリティのチェック", version: "0.0.9", runtime: "rules" },
  678 |         files: { "modelith-plugin.json": PLUGIN_MANIFEST.replace('"0.1.0"', '"0.0.9"'), "rules.yaml": PLUGIN_RULES },
  679 |       });
  680 |       await page.reload();
  681 |       await page.locator('#dialogButtons [data-id="allow"]').click();
  682 |       await openPluginProject(page, { [PLUGIN_ID]: { version: "0.1.0", enabled: true } }, installedPlugin());
  683 |       await openPluginList(page);
  684 |       await expect(page.locator(`#plugins .plug[data-plugin="${SCRIPT_ID}"] .pst`)).toHaveText("実行中");
  685 |       await expect(page.locator("#plugins .plug")).toHaveCount(3);
  686 |       return [page.locator("#plugins .box")];
  687 |     },
  688 |   },
  689 |   {
  690 |     title: "F-PLUG-8: フォルダを開いていないときのプラグインの一覧",
  691 |     shot: "plugin-no-project",
  692 |     act: async (page) => {
  693 |       await openPluginList(page);
  694 |       return [page.locator("#plugins .box")];
  695 |     },
  696 |   },
  697 | ];
  698 | 
  699 | for (const scheme of ["light", "dark"] as const) {
  700 |   test.describe(`UI: 部品（${scheme === "light" ? "明るい" : "暗い"}配色）`, () => {
  701 |     test.use({ colorScheme: scheme });
  702 |     for (const scene of scenes) {
  703 |       test(scene.title, async ({ page }) => {
  704 |         // Arrange
  705 |         await openApp(page);
  706 |         // Act
  707 |         const targets = await scene.act(page);
  708 |         await settle(page);
  709 |         // Assert
  710 |         for (const [i, target] of targets.entries()) {
  711 |           const name = `${scene.shot}${i ? `-${i + 1}` : ""}${scheme === "dark" ? "-dark" : ""}.png`;
> 712 |           await expect(target).toHaveScreenshot(name);
      |                                ^ Error: expect(locator).toHaveScreenshot(expected) failed
  713 |         }
  714 |       });
  715 |     }
  716 |   });
  717 | }
  718 | 
```