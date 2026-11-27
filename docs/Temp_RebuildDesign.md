# 一時メモ: 再構築・再作成の設計(下書き)

作成: 2026/11/13 / 作成者: 24CU0110 大川翔生
対象パス: `Assets/#Scripts/` ほか。決定は `Temp_RebuildProgress.md` の「2. 決定事項」、対象の一覧は `Temp_RebuildTargets.md`、現行の値・配線は `Temp_RebuildSnapshot.md`

一時的なメモ。再構築・再作成が終わったら、`Temp_RebuildProgress.md` などとあわせて削除する。`CLAUDE.md` の docs の表には載せていない。

- 確認: `実測`(数値で確認した)、`コード`(ソースを読んだ)、`文書`(既存の docs の記録)、`推定`、`未確認`。
- **状態: 6 章の 7 件を決定した(2026/11/13)。3.6 の名前の維持 3 点を決定した(2026/11/14)。** 決定済みの前提(下の「1」)の上に、設計を書いた。未決は範囲の端・ポートフォリオ(他メンバーのファイルの扱いは 2026/11/27 に決定)。3 章の「案」(F-2〜F-7、C-8、3.7)と、3.6 の他の行(役割が変わるもの)は、案のまま。`SingletonMonoBehaviour` の仕様 4 点を決めた(2026/11/14)。段 0 は、1 ファイルずつ仕様を決めてから変える。
- 根拠の計測は、`PerfFindings.md`(2026/11/13 の追記を含む)と `CurrentStateAnalysis.md`。

## 1. 前提(決定済み。変えない)

| 項目 | 内容 | 出所 |
|---|---|---|
| 基準の解像度 | 2560×1440 × 3(描画 7680×1440)。展示の予定はなくなったので、計測の解像度として使う(展示用 PC) | `Temp_RebuildProgress.md` の「2」(2026/11/12、2026/11/27) |
| 範囲・方式 | 自作スクリプト 36 本を全面刷新。ファイル名・構成・API も変えてよい | 同上 |
| 優先順位 | ① A-1(カメラ構成) ② A-4 の調査(済) ③ A-2 ④ 実機で見る点 ⑤ 自作の動作不良 ⑥ 残りの作り直し | 同上(2026/11/13) |
| カメラ構成 | **(1) 常駐 1 台 + DLSS をシーン別に切り替え可能。** 効果は `推定`。切り分けの実験は取らない | 同上(2026/11/13) |
| 遷移の骨格 | **(1) 踏襲して整理。** 最も軽量で高速な方法 | 同上(2026/11/13) |
| 突入演出 | 一度廃止(`RacingEnter*` 3 ファイルは作り直さない) | 同上(2026/11/13) |
| 計測 | 全段のあとにまとめて行う。カメラの変更の直後に、周回計測を 1 回足す(2026/11/27)。形式(`perf_*.csv` の列、`transitions.csv` のステップ名、`state` の番号)は維持する | 同上(2026/11/12、2026/11/27) |
| 確認 | 各段で、コンパイル + Missing Script 0 + Editor での通し再生 | 同上 |

## 2. 目標

| ID | 目標 | 指標 | 現行 |
|---|---|---|---|
| G1 | 周回でメモリ・VRAM が増えない(A-1) | `private_mb`・`vram` の MB/周 | `base` +908、`maponly` +377、`nodlss` +15(1440p。`実測`)。**目標値は後で決める**(2026/11/27。「6」の約 33 MB/周は使わない) |
| G2 | FPS は最低 60、最高 144(2026/11/27。フレームレートの制限はしない)。実現可能な値は後で決める | `lap_report.py` の State 別 FPS | `base` の走行中は 1440p で 73.4〜74.9、Result は約 53(`実測`) |
| G3 | ステージ・シーンを足しても、DLSS の作成回数とコードの変更範囲が増えない | シーンを足す手順の行数 | 現行は、シーンごとにカメラと DLSS の設定を持つ |
| G4 | 遷移が軽く、速い | 遷移の `work`(`transitions.csv`)、遷移ごとのメモリ | Menu → Intro の `work` は、1440p で 2.0〜3.6 秒、1080p で 1.4〜2.6 秒(`実測`) |
| G5 | 自作の動作不良になりうる箇所を直す | S-2、S-3、S-4 の項目 | 下の「3.3」 |
| G6 | 計測の形式を維持する | 過去の記録と同じ形式で出る | — |

目標でないもの: 見た目の変更、他メンバーの機能(椅子・サウンド・ランキング)、突入演出。

## 3. 設計

### 3.1 全体

```
Manager(常駐)
  GameFlowRunner / TransitionFadeController / TitleLogoOverlay / MultiScreenOutput
  CameraRig(新)  ── 常駐カメラ(Camera + HDAdditionalCameraData + CinemachineBrain)
                      DLSS は常時オン。出力先は MultiScreenOutput の RenderTexture
State のシーン(Load / Splash / Opening / Menu / Map / Result)
  カメラは置かない。置くのは、Cinemachine の仮想カメラ、Volume、StateCameraProfile(新)
```

- 変わるのは、カメラの持ち主だけ。シーンの切り替え(差分ロード)、State の呼び出し、フェードの構造は、踏襲する(`GameFlow.md`)。
- カメラはシーンと一緒に作られて破棄される現行の形をやめる。DLSS のコンテキストを作る回数が、シーンの数・周回の数に比例しなくなる(`推定`)。

### 3.2 カメラ構成

#### 現行(`コード`。`Temp_RebuildSnapshot.md` の「6」と、2026/11/13 に読み直した値)

| シーン | カメラ | FOV | near / far | カリング | Depth | 動的解像度 | Cinemachine |
|---|---|---|---|---|---|---|---|
| `Load` | `Main Camera` | 60 | 0.3 / 500 | レイヤー 10 を除く | -1 | **0** | なし |
| `Splash` | `Main Camera` | `Load` と同じ ID(同じ設定とみられる。動的解像度 0 だけ確認) | | | -1 | **0** | なし |
| `Opening` | `UICanvas/MainCamera` | 60 | 0.01 / 100 | レイヤー 10 を除く | 0 | 1 | Brain + 仮想カメラ 21 台(`CinemachineCamera` 18 + `CinemachineVirtualCamera` 3) |
| `Menu` | `Main Camera` | 50 | 0.01 / 100 | レイヤー 10 を除く | -1 | 1 | Brain + 仮想カメラ 3 台(`CinemachineVirtualCamera`) |
| `Map` | `'###Vehicle###'/MainCamera` | 50 | 0.01 / 500 | 全レイヤー | 0 | 1 | Brain + 仮想カメラ 7 台 |
| `Result` | `Main Camera`(+ 実行時の表示用カメラ、+ 無効の `PrintCamera`) | 60 | 0.3 / 1000 | レイヤー 0〜9 | -1 | **0** | なし |

- 全カメラで、クリアは Skybox(背景色は共通)、Viewport は 0,0,1,1、`TargetDisplay` 0、`allowDeepLearningSuperSampling` 1、品質 `1`(カメラごとの設定。`deepLearningSuperSamplingUseCustomQualitySettings` 1)。
- **DLSS が動くのは、動的解像度が有効な `Opening`・`Menu`・`Map` の 3 台だけ**(`コード`。`HDRenderPipeline.SetupPartnerUpscalers` は、`allowDynamicResolution` が無効なカメラでは DLSS を無効にして戻る)。`Load`・`Splash`・`Result` の DLSS は、設定が有効でも動いていない。
- DLSS のコンテキストは、品質・出力解像度・プリセット・入力解像度の上限・最適設定の使用が変わると、破棄して作り直される(`コード`。`DLSSPass.UpdateViewState`)。**動的解像度や DLSS をシーンごとに切り替えると、そのたびにコンテキストの破棄と作成が起きる**(`コード`。`BeginFrame` が、DLSS が無効になったカメラの状態を破棄する)。
- `HDAdditionalCameraData` の値(アンチエイリアス、Volume のレイヤーマスク、フレーム設定、露出)を読んだのは、`Map` だけ(`antialiasing` 0、`volumeLayerMask` 1)。他は**未読**。

#### 案: 常駐カメラ 1 台

| 項目 | 内容 |
|---|---|
| 置き場所 | `Manager.unity` の `CameraRig`。`Camera.main` のタグを付ける(`RingSpectrumBars`・`EdgeSpectrumBars` が `Camera.main` を使うため。`コード`) |
| 部品 | `Camera`、`HDAdditionalCameraData`、`CinemachineBrain`。DLSS は起動時に有効にして、実行中は変えない |
| 出力 | `MultiScreenOutput` が、起動時に 1 回だけ RenderTexture を設定する(Editor では設定しない)。`MultiScreenSourceCamera`、`SetSourceCamera` は廃止 |
| シーン別の値 | `StateCameraProfile`(新。各 State のシーンに置く)が持つ: カリング、クリア、Volume のレイヤーマスクなど。`CameraRig.Apply(_profile)` を、`GameFlowRunner` が **`Enter()` の前**(画面が覆われている間)に呼ぶ |
| レンズ(FOV・near・far) | Cinemachine の仮想カメラが持つ(Brain がカメラへ反映。`推定`。Cinemachine 6.6 での確認は未)。仮想カメラがない `Load`・`Splash`・`Result` は、`StateCameraProfile` に既定のレンズを持たせるか、仮想カメラを 1 台ずつ置く(未決) |
| 動的解像度 | **常時オン**。DLSS はシーンを切り替えても、止めない・作り直さない(G1) |
| シーン別の DLSS オフ | `StateCameraProfile` の項目として持つ。**既定は全シーンでオン。** 切り替えるとコンテキストが作り直される(上)ので、(3) 相当(Map だけ DLSS)へ戻す保険としてだけ使う |

#### 詰める点

| ID | 内容 | 状況 |
|---|---|---|
| C-1 | Brain の集約。仮想カメラはシーン側に残し、常駐カメラの Brain が選ぶ。シーンの遷移中は、新旧のシーンの仮想カメラが同時にある。優先度の衝突を避ける方法(シーンごとの帯、または古いシーンの仮想カメラを先に無効化)。`SwitchingCamera`(Map の Home キー)は、優先度 10 / 11 を直接書き換える(他メンバー作成) | 決定(6 章) |
| C-2 | `Map` のカメラは車両の子。常駐カメラへ移すと親子でなくなる。Brain が仮想カメラへ追従させるので、親子は不要とみられる(`推定`)。`VehicleController` などがこのカメラを参照していないかは未確認 | 要確認(段 1 の最初) |
| C-3 | `Load`・`Splash`・`Result` も DLSS を通る(常時オンのため)。見た目(UI・黒背景)と負荷が変わらないか | `未確認`。Editor と実機で確認 |
| C-4 | `Result` の表示用カメラ(`ResultState.EnsureDisplayCamera`)は、Overlay の Canvas を映すために実行時に作られている(`コード`)。常駐カメラ + 表示用の常駐カメラ(DLSS なし、描画なし)にするか、Canvas を RenderTexture 側へ載せるか。`PrintCamera`(無効、`Result` の Screen Space - Camera の Canvas が参照)は範囲外で、そのまま | 決定(6 章) |
| C-5 | Opening の曲間 Splash 挿入は、現行は Opening のカメラを `SetActive(false)` にしている(`OpeningState.cs` の 160〜185 行)。常駐カメラでは、それをしない。Splash の画面の間、Opening の 3D が透けないように、`StateCameraProfile` でカリングを切り替えるか、Opening の描画を止める | 決定(6 章) |
| C-6 | カメラを参照する Canvas: `Result` の Screen Space - Camera の Canvas(`PrintCamera` を参照)。`Menu` に `m_Camera` の参照が 1 件(何の参照かは未確認)。`Opening` の `EdgeSpectrumBars`・`RingSpectrumBars` は、親のカメラまたは `Camera.main` を使う | 要確認(段 1 の最初) |
| C-7 | `HDAdditionalCameraData` の全値(`Map` 以外)、仮想カメラのレンズと Brain の設定(ブレンド、更新方式)を、段 1 の最初に控える | 違う値は読んだ(2026/11/27。7 章の K-11)。仮想カメラのレンズは未取得 |
| C-8 | Editor でシーン単体を再生したとき、`Manager` が読み込まれるまでカメラがない(Editor のみ。一瞬)。影響は小さい | 受け入れる案 |
| C-9 | 他メンバーのファイル: `SwitchingCamera`、`CustomizeCameraRotation`(Cinemachine の拡張)、`EdgeSpectrumBars`、`RingSpectrumBars`。変更してよい。復元できるようにし、担当者の変更を優先する(2026/11/27) | 決定(手順は `Temp_RebuildProgress.md` の「8」) |

### 3.3 遷移・State(骨格は踏襲)

構成は、`GameStateId` / `IGameState` / `GameSceneGroup` / `GameFlowGraph` / `GameFlowRunner` / `GameStateBindingBase` / `FlowTiming` / `SessionCacheRefresher` / `TransitionFadeController` のまま(`GameFlow.md`)。直す点:

| ID | 内容 | 出所 | 状況 |
|---|---|---|---|
| F-1 | 緊急リセットで、現 State の `Exit()` を呼ぶ(または購読を `OnDestroy` でも解除する)。`MenuState` の `TcpServer.OnNameReceived` の購読が残り、例外になる恐れ | S-2、S-3(優先順位 ⑤) | 決定(6 章): 購読を `OnDestroy` でも解除する。`Exit()` は呼ばない |
| F-2 | 遷移中の `AdvanceToNext()` の無視で、(Editor と Development Build で)ログを出す | S-2 | 案 |
| F-3 | 「Loading 画面を挟む State」をコードの定数でなく、`GameFlowGraph` のデータにする | S-2 | 案 |
| F-4 | 入口の State を `GameFlowGraph` に持たせ、`Intro` と `Racing` を同じ GameObject に置く前提をやめる(State を足しやすくなる。G3) | S-2 | 案 |
| F-5 | BGM 別の保持秒数を、クリップ名の文字列一致でなく、`AudioClip` の参照で照合する。見つからなければ警告 | S-4 | 案 |
| F-6 | ロゴ・Loading 画面・遷移フェードの描画順を、重ならない値にする(現在はロゴと Loading が同じ 1100) | S-4 | 案 |
| F-7 | `GameFlowRunner` が、シーンを読んだあと、`Enter()` の前に `CameraRig.Apply` を呼ぶ | 3.2 | 案 |
| F-8 | `GameStateId` の値は変えない(`Intro = 4`、`3` は欠番)。計測の `state` 列と対応するため | 計測の形式 | 決定(前提) |

| ID | 内容 | 状況 |
|---|---|---|
| P-1 | **Loading 画面を `Manager` に常駐させる。** 現行は遷移ごとに `Loading` シーンを追加ロードして破棄し、Canvas をモニター数ぶん作る。常駐にすると、遷移ごとのロード・破棄・Canvas の生成がなくなる(`推定`。軽量化。G4)。BGM の先行再生などの動作は、そのまま移す | 決定(6 章)。効果は未測定 |
| P-2 | Menu の間に `Map` を先読みして、Menu → Intro の `work` を縮める | 案。Map を先に常駐させるので、メモリが増える(「最も軽量」と食い違う)。計測してから決める。**本リビルドでは扱わない** |

### 3.4 画面出力

| 項目 | 内容 |
|---|---|
| `MultiScreenOutput` | 常駐カメラを直接持つ。`SetSourceCamera`・古い出力先を外さない問題(S-6)・起動順のエラーが、なくなる。Editor では分割しない仕様を維持する。再構築 |
| `WindowsMonitorInfo`、`MultiScreenTargetSelector` | 同じ役割で再作成。`MultiScreenTargetSelector` の確認済みの 13 件(`MultiScreenOutput.md`)を、テストとして引き継ぐ |
| 実機の確認 | ウィンドウの位置で対応を確かめる方式は、プレイヤーで未確認(`MultiScreenOutput.md`)。再作成のあと、実機で確認する(優先順位 ④) |
| `TransitionFadeController`、`LoadingScreenController` | モニター数を基に Canvas を作る方式は維持。台数が食い違うときの扱いを決める(段 2 で) |

### 3.5 突入演出(廃止)

- 外すもの: `RacingState.m_enterEffectPattern` と呼び出し、`Map.unity` の `m_enterEffectPattern`(4)、`GameStates.md` の突入演出の節、`RacingEnter*` 3 ファイル(作り直さない。現行のファイルは、段 4 の最後に削除)。
- 残るもの: HDRP の Custom Pass の設定は、実行時に登録されるので、シーン・アセットに残らない(`文書`: `GameStates.md`)。
- 必要になったら、あとで作り直す。`BlurFocus` の 3 画面での動作と負荷の確認は、そのときまで不要。

### 3.6 名前と API の方針(案)

「API も変える」(決定済み)の範囲で、**他メンバーのファイルへの影響を最小にする**案。

| 区分 | 方針 | 理由 |
|---|---|---|
| 外から呼ばれる 5 つ(`GameFlowRunner.Instance`、`AdvanceToNext`、`EmergencyReset`、`CurrentId`、`OnStateFadeInComplete`) | 名前と型を維持し、挙動だけ直す | 呼び出し側の他メンバー 7 ファイルの変更をなくす(`Temp_RebuildSnapshot.md` の「4」)。変えるなら担当者への確認が要る |
| `GameStateId`、`AutoDemoDriver`、`SingletonMonoBehaviour`、`AppLog` | 名前を維持する | `AppLog` は 35 ファイル、`SingletonMonoBehaviour` は 4 クラスが使う |
| 役割が変わるもの | 新しい名前にする: `CameraRig`(新)、`StateCameraProfile`(新)。`MultiScreenSourceCamera` は廃止 | 役割が違うので、名前を引き継がない |
| メンバ名 | `m_` / `m_p` / `m_b` / `k_`、引数は `_` 始まり、ヘッダ、波括弧の改行は `CLAUDE.md` と既存の自作ファイルのとおり | 規約 |
| 条件コンパイル | `AppLog` を作るときに決める(`DEVELOPMENT_BUILD` は 6.6 で非推奨) | `Temp_RebuildProgress.md` の「3」 |

#### 3.6 の確認と決定(2026/11/14)

現行コード(`316db9f`。コードの変更なし)で、外から使われている名前を数えた(`コード`)。

| 名前 | 使っている、自作の外のファイル |
|---|---|
| `GameFlowRunner` の `Instance`・`AdvanceToNext`・`EmergencyReset`・`CurrentId`・`OnStateFadeInComplete` | 7 本: `DebugKey`、`GameManager`、`AimRacingResultFlowController`、`AimRacingNameEntryController`、`TrackDriveRuntime`、`TrackDriveSession`、`MenuInputValidation`。`Register`・`Unregister`・`Bootstrap` は、外から使われていない |
| `GameStateId` | 8 本: 上の 7 本のうち `AimRacingNameEntryController` を除く 6 本と、`AmbientSound`、`AimRacingRankingBridge`。`GameManager.CurrentGameState` が `GameFlowRunner.Instance.CurrentId` を返す(`Instance` が `null` なら例外) |
| `AutoDemoDriver` | `DebugKey` だけ(`Start`・`StartLoop`・`CancelLoop`・`IsLooping`・`Tick`) |
| `SingletonMonoBehaviour` | 継承する自作の外のクラス 4 つ: `DebugDevice`、`GameManager`、`HandleManager`、`SoundManager` |
| `AppLog` | 約 35 本(`Temp_RebuildSnapshot.md` の「4」の値。コメントだけの行を除く。今回は再数えていない) |

案に載っていなかった依存(`コード`):

| 依存 | 内容 |
|---|---|
| `TrackDriveSession` → `MenuState` | `MenuState` の private 変数 `m_isEntryTransmissionActive` を、リフレクションで読む(`TrackDriveSession.cs` の 318〜325 行)。見つからなければ `false` を返し、Menu の自動入力の最初の手順が進まない(同 303 行。エラーも警告も出ない)。自動周回(`AutoDemoDriver` 経由)の計測が止まる |
| `MenuInputValidation`(Editor) | `OpeningState`・`MenuState`・`GameStateBindingBase` の型と、`MenuState` の `m_selectionReady`(現行にない)・`m_isSelected`・`m_isConfirming`・`m_triger` をリフレクションで読む。`m_selectionReady` で、すでに壊れている(`GameStates.md`)。`m_isSelected`・`m_isConfirming`・`m_triger` の扱いは、`MenuState` の仕様を決めるときに決める |
| `AimRacingPlayModeGuard`(Editor) | `IntroState`・`RacingState` の型を使う |
| シーンの `PlayerInput` | メソッド名を文字列で保存している。`MenuState` の `OnBrakePedal`・`OnBrakeTriger`・`OnPedal`・`OnSelect`(2 アクション)・`OnTriger`、`OpeningState` の `OnPedal`・`OnTriger`(`Temp_RebuildSnapshot.md` の「3」)。名前が食い違っても、エラーが出ずに入力が届かない |

決定(あなたの回答。「6」にも記録):

| 項目 | 決定 |
|---|---|
| 外から呼ばれる名前と型 | **維持する。** `GameFlowRunner` の 5 つ(`Instance`・`AdvanceToNext`・`EmergencyReset`・`CurrentId`・`OnStateFadeInComplete`)、`GameStateId`、`AutoDemoDriver`、`SingletonMonoBehaviour`、`AppLog`。挙動だけ直す。外部ファイルの変更は 0 本 |
| State のクラス名 | **維持する。** `LoadState`・`SplashState`・`OpeningState`・`MenuState`・`IntroState`・`RacingState`・`ResultState`、`GameStateBindingBase`、`MenuState.m_isEntryTransmissionActive`。外部 3 ファイル(`TrackDriveSession`、`MenuInputValidation`、`AimRacingPlayModeGuard`)を直さない。`MenuInputValidation` の `m_selectionReady` は、別件として直す |
| `PlayerInput` から呼ぶメソッド名 | **維持する。** `OnTriger` の綴りも含める。Input Action 名(`AccelTriger` など)と綴りがそろう |

- 「全面刷新(ファイル名・クラス名も変える)」の決定(`Temp_RebuildProgress.md` の「2」)に対して、上の 3 つは、**名前を変えない例外**。ファイルの中身と構成は作り直す。ファイルを作り直すと `.meta` の GUID が変わるので、シーンの参照は張り直す(控え)。
- 3.6 の次の行は、案のまま: 役割が変わるもの(`CameraRig`・`StateCameraProfile` の新設、`MultiScreenSourceCamera` の廃止)。`static` の接頭辞は、2026/11/14 に決めた(下の「`SingletonMonoBehaviour` の仕様」)。条件コンパイルは、`AppLog` の仕様を決めるときに決める。

#### 3.6 常駐・シングルトンの置き場(2026/11/14)

決定(あなたの回答): **`Manager.unity`、`SingletonMonoBehaviour`、`DontDestroyOnLoad` の 3 つは、すべて使い続ける。それぞれに適したオブジェクトを置くように、調整する。** 2 つ・1 つへの集約はしない。

3 つは、担当する性質が別(`コード`)。

| 仕組み | 担当 | 寿命を決めるもの |
|---|---|---|
| `Manager.unity` | 常駐させる置き場 | シーンの読み込み状態(遷移では Manager 以外を差分でロード/アンロードし、緊急リセットも Manager 以外を破棄する) |
| `SingletonMonoBehaviour` | 一意性(重複は `Destroy(this)`)と、`Instance` での取得。常駐も生成もしない | 置かれたシーン |
| `DontDestroyOnLoad` | シーンに属さないオブジェクトを、シーンの切り替えで破棄させない | 呼ばれたオブジェクト自身 |

置くものの基準(案。調整の仕方は、あなたが決める):

| 仕組み | 置くもの |
|---|---|
| `Manager.unity` | ゲームの進行と同じ寿命で、Inspector の値をシーンに持ち、Hierarchy で見えるべきもの。新設の `CameraRig`・常駐の Loading 画面(P-1)もここ |
| `SingletonMonoBehaviour` | 1 つだけで、他から `Instance` で取りたいクラス。寿命は、置いたシーンで決まる |
| `DontDestroyOnLoad` | Manager より先に、または Manager と無関係に存在すべきもの。実行時に作るもの(起動引数、`BeforeSceneLoad`) |

現状の置き場(`コード`。シーンは、スクリプトの GUID で検索した):

| クラス | 置き場 | 基準との関係 |
|---|---|---|
| `GameFlowRunner`、`TransitionFadeController`、`TitleLogoOverlay`、`MultiScreenOutput`(自作) | `Manager.unity` | 合う。`DontDestroyOnLoad` は使わない |
| `GameManager`(他メンバー) | `Manager.unity` | 合う |
| `SoundManager`、`TcpServer`(他メンバー) | `Manager.unity`。かつ、`DontDestroyOnLoad(gameObject)` も呼ぶ(`SoundManager.cs` 166 行、`TCPserver.cs` 148 行) | 常駐が二重。`TcpServer` は、基底を使わない独自のシングルトン |
| `HandleManager`(他メンバー) | `Map.unity` だけ | シングルトンだが、`Instance` は Map の間しか取れない |
| `DebugDevice`(他メンバー) | どのシーン・Prefab にも置かれていない | 未配置(基底を継承したまま) |
| `AimRacingRankingBridge`(他メンバー) | シーンになく、`BeforeSceneLoad` で作って `DontDestroyOnLoad` | 合う(基底は使わず、独自のシングルトン)。`DontDestroyOnLoad` を、作成時(57 行)と `Awake`(70 行)で 2 回呼ぶ |
| `PerfCsvRecorder`、`PerfAutoLapRunner`、`InputProbe` | `BeforeSceneLoad` で作って `DontDestroyOnLoad` | 合う |

- 他メンバーのファイル(`SoundManager`、`TcpServer`、`HandleManager`、`DebugDevice`、`AimRacingRankingBridge`)の調整は、直す箇所を示してから行う。変更してよいが、復元できるようにし、担当者の変更を優先する(2026/11/27。「6」)。
- 自作の新設(`CameraRig`、Loading 画面)は、設計どおり `Manager.unity` に置く。
- **`Manager`・`OnDestroy`・シングルトンの配置オブジェクトの整理は、再構築・再作成が終わったあとに、あなたが行う(2026/11/14)。** 上の「現状の置き場」の調整は、この整理で行う。再構築・再作成の間は、設計で決めた変更(新設の 2 つを `Manager` に置く、`MenuState` の購読を `OnDestroy` でも解除、`GameFlowRunner` の `Awake` の追加)以外では、既存の配置と `OnDestroy` を動かさない(案)。

#### 3.6 `SingletonMonoBehaviour` の仕様(2026/11/14)

4 点とも、あなたの回答(推奨を採用)。

| 項目 | 決定 | 実装での扱い |
|---|---|---|
| ① `HasInstance` | 足す | `public static bool HasInstance`。未配置でもエラーを出さず、破棄済みも `false`。自作の存在確認(約 17 箇所)は、各ファイルを作り直すときに `HasInstance` へ変える。他メンバーの約 15 箇所は変えない |
| ② `Instance` の未配置エラー | 維持する | 型ごとに 1 回の `LogError`。挙動の変更なし。本物の配置漏れの合図として残す |
| ③ 重複の扱い | 現行のまま | 基底は `Destroy(this)` だけ(変更なし)。`GameFlowRunner` に `Awake` と `Instance != this` の確認を足す(段 2) |
| ④ `static` の接頭辞 | `s_` を踏襲し、bool は `s_b` | 可変の `static` は `s_`(bool は `s_b`)、定数と `static readonly` は `k_`。`CLAUDE.md` の表への追記は、あなたが決める |

- 根拠(`実測`): リリースの `Player.log`(展示用 PC。`PerfRecords` の 26 本)に、`MultiScreenOutput` の未配置エラーが全 26 本(起動の 40〜42 行目付近。起動順)、`GameFlowRunner` の未配置エラーが 11 本(アプリ終了の直前。`GameStateBindingBase.OnDestroy` の `Instance?.Unregister`)。どちらも配置漏れではなく、正常な起動・終了での誤報。他の 2 台(`5600X_3060Ti`・`13600K_4070Ti`)は数えていない。
- 未確認: ③ で、重複側の `GameManager.Start` が走り、Logitech SDK の初期化が 2 回行われる可能性。重複は、Manager を 2 回置いた編集ミスでだけ起きる。
- 変えないもの: `Instance`・`Awake`・`CheckInstance` の名前と署名、`Destroy(this)`(コンポーネントだけ破棄)、`DontDestroyOnLoad` を使わないこと、型制約 `where T : MonoBehaviour`。

#### 3.6 `AppLog` の仕様(2026/11/15)

4 点とも、あなたの回答(推奨を採用)。

| 項目 | 決定 | 実装での扱い |
|---|---|---|
| ① `Log` の条件記号 | `UNITY_EDITOR` + `UNITY_INCLUDE_INSTRUMENTATION` | `DEVELOPMENT_BUILD` の後継(Unity 6.6 移行ガイド。`文書`)。Editor では常に定義される(`実測`)。Development Build では「当面」定義される(`文書`。変わりうる。未確認)。リリースは Managed Code Variant が Release(既定)なら定義なしで、呼び出しごと消える。確実に出したいときは、Managed Code Variant を Instrumented にする(あなたの設定) |
| ② 記号の置き場 | `AppLog` に `k_` の定数 | `k_ConditionEditor`・`k_ConditionInstrumentation`。`MultiScreenOutput.LogUnityDisplayLayout` と `WindowsMonitorInfo.LogAll` の `[Conditional]` も、段 1 で作り直すときに同じ定数へ変える(それまでは `DEVELOPMENT_BUILD` のまま。警告 UAC0009 が残る) |
| ③ `Perf*`・`AutoDemoDriver` の素の `Debug.*` | 素のまま | リリースの `Player.log` に出すのが目的の別系統(`lap_report.py --log` が読む)。「本体は `AppLog`」の規則の例外として docs に書く。各ファイルの再作成時に、あらためて確認する |
| ④ 足さないもの | 足さない | `LogException`・`LogFormat`・「一度だけ出す」・`[nameof(クラス)]` の自動付与 |

- 変えないもの: 名前・6 つの署名・引数名、`Log` がリリースで消えること、`LogWarning`・`LogError` がリリースでも出ること(2026/10/20 の決定)。

### 3.7 計測との関係

- 形式は維持する(前提)。`PerfAutoLapRunner` の DLSS の条件は、カメラ構成で意味が変わる。

| 条件 | 現行 | 新構成での扱い(案) |
|---|---|---|
| `base` | 全シーンのカメラで DLSS | 常駐カメラで常時オン(新しい基準) |
| `nodlss` | DLSS をすべて止める | DLSS をオフにしたまま起動する(対照) |
| `maponly` | Map 以外のカメラの DLSS を止める | `StateCameraProfile` のシーン別オフで、Map のときだけオン(旧 `maponly` 相当。再作成が起きるので、効果は測るまで未確認) |
| `unloadoff` | 破棄の前に DLSS を止める | **意味を失う**(カメラを破棄しない)。bat と `lap_report.py` の条件の扱いは未決 |

- 新構成の基準は、旧 `base`(+908 MB/周)と、同じ解像度で比べる。計測は全段のあとにまとめて行う(前提)。

## 4. 移行計画

段の構成は `Temp_RebuildTargets.md` のまま。決定(カメラ構成、突入演出)で変わる点:

| 段 | 変わる点 |
|---|---|
| 0 | 変更なし(`SingletonMonoBehaviour` に `HasInstance`、`AppLog`) |
| 1 | **カメラの変更一式(2026/11/27 に組み直し。直後に周回計測)。** `CameraRig`・`StateCameraProfile` を追加、`MultiScreenSourceCamera` を廃止(名前と廃止は案)。`GameFlowRunner` の `CameraRig.Apply`、`OpeningState` の曲間挿入のカメラ操作、`ResultState` の表示用カメラ(C-4)。`Opening`・`Menu`・`Map` の Timeline の再バインド。**シーンの 6 つ(と `Manager`)を一括で変える**: 常駐カメラとシーンのカメラが同時に RenderTexture へ描かないよう、導入と撤去を分けない。カメラの GameObject にある部品(`AudioListener`、`StudioListener`、`SwitchingCamera` ほか)と、`Opening` のカメラの子を移す。最初に C-2・C-6・C-7 を確認して控える |
| 2 | `GameFlowGraph` に入口 State・Loading 画面を挟む State(F-3、F-4)。Loading 画面の常駐化(P-1)は、段 2 と段 4 にまたがる |
| 3 | `RacingState` から突入演出を外す。`MenuState` の購読(F-1) |
| 4 | `RacingEnter*` 3 ファイルは作り直さない(`保留`)。現行のファイルは、この段の最後に削除。`LoadingScreenController` は F-5、F-6、P-1 |
| 5 | `PerfAutoLapRunner` の条件を再定義(3.7) |
| 6 | 変更なし |

- 各段の確認: コンパイル、Missing Script 0、Editor での通し再生。段 1 は、さらに 3 画面の実機でシーン 6 つの見た目(C-3)を目視する(あなたの確認)。
- 他メンバーのファイルは、直す箇所の一覧を見せてから直す。すべて変更してよいが、復元できるようにし、担当者の変更を優先する(2026/11/27。`Temp_RebuildTargets.md` の「注意」)。
- コミットは、段の区切りごと。プッシュの前に、あなたへ確認する。

## 5. リスク

| ID | リスク | 対応 |
|---|---|---|
| R-1 | 常駐カメラでも増える(原因 H1・H2 が未切り分け。`PerfFindings.md`) | `StateCameraProfile` のシーン別オフで、(3) 相当(Map だけ DLSS)へ設定だけで戻す。ただし、戻すと DLSS の作成が周回ごとに 1 回起きる(旧 `maponly` の +377 MB/周に近い。`推定`) |
| R-2 | 常時オンで、`Load`・`Splash`・`Result` の見た目や負荷が変わる(C-3) | 段 1 の目視。問題があれば、この 3 シーンだけ DLSS オフ(再作成が起きるので、最後の手段) |
| R-3 | シーンごとのカメラの設定の取りこぼし(`HDAdditionalCameraData` の未読分) | 段 1 の最初に全値を控える(C-7) |
| R-4 | Cinemachine の優先度の衝突、Cinemachine 6.6 の挙動の違い(UP-5) | C-1 の設計。Editor での確認 |
| R-5 | DLSS のコンテキストが、動的解像度・品質・プリセットの変更で作り直される | 実行中に変えない制約にする(3.2) |
| R-6 | 他メンバーのファイルで、担当者の変更とこちらの変更がぶつかる | 復元できるようにし、担当者の変更を優先する(2026/11/27)。段 1・2 の前に、直す箇所の一覧を作る |
| R-7 | 計測が最後なので、効果の確認が遅い(`Temp_RebuildProgress.md` の「次の一手」の 4) | 決定(2026/11/27): カメラの変更の直後に周回計測を行う |

## 6. 未決と決定

2026/11/13 に、下書きの案どおりに 7 件を決めた(あなたの回答)。

| 項目 | 決定 | 状態 |
|---|---|---|
| G1 の目標値(MB/周) | **1 日 140〜160 プレイを、再起動なしで回せる増加。** 換算は約 33 MB/周以下(`推定`。1 周目の最大 VRAM 約 9.5 GB(10/22 の 4 条件で 9,034〜9,964 MB)から、総量 16,050 MB の 90%(仮の値)= 14,445 MB までの約 4,950 MB を、150 プレイで割った値)。旧 `base` +908、`nodlss` +15(`実測`)と比べる | 決定 |
| Opening・Menu の FPS の下限 | 常時オンでは DLSS が残るので、決めない。(3) 相当へ戻す場合に決める | 決定(保留) |
| C-1 の方式(優先度の衝突) | シーンごとの優先度の帯 | 決定 |
| C-4(`Result` の表示用カメラ) | 表示用の常駐カメラ(DLSS なし、描画なし) | 決定 |
| C-5(曲間の Splash 挿入) | `StateCameraProfile` のカリングで切り替える | 決定 |
| P-1(Loading 画面の常駐化) | 採用(軽量化)。効果は、全段のあとの計測で確認する | 決定 |
| F-1(緊急リセットの購読の残り) | `MenuState` の購読を `OnDestroy` でも解除する(`Exit()` は呼ばない。副作用が小さい) | 決定 |
| 3.6: 外から呼ばれる名前と型(`GameFlowRunner` の 5 つ、`GameStateId`、`AutoDemoDriver`、`SingletonMonoBehaviour`、`AppLog`)(2026/11/14) | 維持する | 決定 |
| 3.6: State のクラス名、`GameStateBindingBase`、`MenuState.m_isEntryTransmissionActive`(2026/11/14) | 維持する(`TrackDriveSession` が private 変数をリフレクションで読むため) | 決定 |
| 3.6: `PlayerInput` から呼ぶメソッド名(`OnPedal`・`OnTriger` ほか 8 件)(2026/11/14) | 維持する(`OnTriger` の綴りも) | 決定 |
| 常駐・シングルトンの仕組み: `Manager.unity`・`SingletonMonoBehaviour`・`DontDestroyOnLoad`(2026/11/14) | 3 つとも使い続ける。それぞれに適したオブジェクトを置くよう調整する(置く基準と現状は、3.6 の「常駐・シングルトンの置き場」。基準は案) | 決定 |
| 3.6: `SingletonMonoBehaviour` の `HasInstance`(2026/11/14) | 足す | 決定 |
| 3.6: `Instance` の未配置エラー(2026/11/14) | 維持する | 決定 |
| 3.6: シングルトンの重複の扱い(2026/11/14) | 現行のまま(`Destroy(this)`。`GameFlowRunner` に `Awake` と `Instance != this` を足す) | 決定 |
| 3.6: `static` の接頭辞(2026/11/14) | `s_`(bool は `s_b`)、定数と `static readonly` は `k_` | 決定 |
| 3.6: `AppLog` の `Log` の条件記号(2026/11/15) | `UNITY_EDITOR` + `UNITY_INCLUDE_INSTRUMENTATION` | 決定 |
| 3.6: 条件記号の置き場(2026/11/15) | `AppLog` の `k_` の定数(2 ファイルは段 1 で追随) | 決定 |
| 3.6: `Perf*`・`AutoDemoDriver` の素の `Debug.*`(2026/11/15) | 素のまま(規則の例外。再作成時にあらためて確認) | 決定 |
| 3.6: `AppLog` に足さないもの(2026/11/15) | `LogException`・`LogFormat`・一度だけ出す・自動プレフィックスは足さない | 決定 |
| 他メンバーの担当者への確認(誰が、誰に) | 2026/11/27: すべてのファイルは変更してよい。いつでも復元できるようにし、担当者の変更を優先する(手順は `Temp_RebuildProgress.md` の「8」) | 決定 |
| 範囲の端(`.cs` 以外)、ポートフォリオの残り | 案がなかったので、未決のまま(`Temp_RebuildProgress.md` の「そのほかの未決」) | 未決 |

- **2026/11/27 の変更:** 次の展示の予定がなくなったので、上の表の「G1 の目標値」と「Opening・Menu の FPS の下限」は使わない。G2 は FPS の最低 60・最高 144、G1 の値は後で決める(実現可能な値も後で決める。`Temp_RebuildProgress.md` の「2」)。
- 3 章の「案」(F-2〜F-7、C-8、3.7 の計測の条件)は、この回答の対象に入っていない。**案のまま**で、該当する段の着手前に確認する。3.6 は、名前の維持 3 点を 2026/11/14 に決めた(上の 3 行)。他の行は案のまま。

## 7. コードとシーンの照合で分かったこと(2026/11/27)

`b8f808b` のコードと、シーン・Prefab の YAML を読んだ(`コード`)。Editor では未確認で、「影響」は `推定`。**対応は未決**で、段 1 の仕様として 1 件ずつ決める。

| ID | 分かったこと | 影響 |
|---|---|---|
| K-1 | `Opening`・`Menu`・`Map` の Timeline が、各シーンのカメラの `CinemachineBrain` にバインドされている。`Menu` は、`CinemaCamera.prefab`(`PlayableDirector` 5 個。うち 1 個は Play On Awake)のバインド 7 件を、シーンで上書きしている | シーンをまたぐ参照は保存できない。実行時に再バインドしないと、映像のカメラが切り替わらない |
| K-2 | `Load`・`Splash`・`Opening`・`Menu`・`Map`・`Result` の `AudioListener` は、カメラにある。`Map` のカメラには、FMOD の `StudioListener` もある | カメラを撤去すると、音の受け手がなくなる |
| K-3 | `Map` のカメラに、`SwitchingCamera`、`TransformLogData`(中身はすべてコメント)、`SceneViewCamera`(有効)、`DebugInputVehicles`(無効)がある | 移し先が要る。`SwitchingCamera` は優先度 10 / 11 を直接書くので、C-1 の優先度の帯と衝突する |
| K-4 | `Opening` のカメラ(`UICanvas/MainCamera`)の子が 9 個(`OpeningEffects/LineEffects/` の Prefab 7、`FX_EdgeBars` 2) | カメラを移すと、画面に固定した演出が外れる |
| K-5 | Brain の既定ブレンドが違う(`Menu` は EaseInOut 1.25 秒、`Opening`・`Map` は Cut)。`LensModeOverride` が有効なのは `Menu` だけ | 常駐の Brain では、シーン別の値が要る |
| K-6 | `OpeningState` の曲間挿入の `Camera.main` の無効化は、常駐カメラを止める。`ResultState.EnsureDisplayCamera` は、カメラを足す。`PerfAutoLapRunner` の `maponly`・`unloadoff` は、カメラのシーン名で判定する(`base` の計測には影響しない) | 段 1 で 2 つの State を変える。計測の条件は段 5 で定義し直す |

追加の照合(2026/11/27。`コード`。Editor では未確認):

| ID | 分かったこと | 影響 |
|---|---|---|
| K-7 | FMOD の部品でシーン・Prefab に置かれているのは、`Map` のカメラの `StudioListener` だけ(`attenuationObject` なし)。FMOD の音を鳴らす部品は `Map` にある。`SoundManager` の 3D 効果音は Unity の 3D 音声で、`AudioListener` の位置で聞こえ方が変わる。シーンに置かれた `AudioSource` は `Opening` の 1 個(2D)だけ | 受け手は、カメラと同じ位置に置く。`StudioListener` を `Manager` に移すと、FMOD の初期化が、最初の `Map` の読み込みから起動時へ移るとみられる(`推定`) |
| K-8 | `Map` の `###Vehicle###/MainCamera` を外から参照するのは、親の Transform と Timeline の結び付けだけ。`SwitchingCamera` は仮想カメラを名前で探し、自分の GameObject の Transform と `Camera` を使わない。`SceneViewCamera` と `MultiScreenSourceCamera` は `Camera` が必須。`DebugInputVehicles` は、同じ GameObject の `VehicleController` を使うが、ない | カメラの部品だけを外して、`SwitchingCamera` を残せる |
| K-9 | K-6 の訂正: `Opening` と `Map` のカメラは `Untagged`。`Opening` の State が読み込むシーン(`Opening`・`Manager`・`MapEnvironment`)に `MainCamera` タグのカメラはなく、曲間挿入の `Camera.main` は null になって、無効化は行われないとみられる | 常駐カメラに `MainCamera` タグを付けると、無効化が働いて常駐カメラが止まる。`Opening`・`Map` の `Camera.main` の結果も変わる。タグの扱いは未決 |
| K-10 | K-4 の子 9 個は、シーンですべて無効。親子の関係を除くシーン内の参照(Timeline の結び付けを含む)と、コードからの参照がない。`RingSpectrumBars` の 3 個は `faceOutward` が有効で、カメラを使わない | 現行では 9 個は表示されないとみられ、`EdgeSpectrumBars` の負荷もない。C-6 と 3.2 の「`Camera.main` を使う」は、現行の設定では当たらない |
| K-11 | 6 シーンのカメラで違う値: 位置・向き、FOV、near / far、カリング(`Map` は全レイヤー、`Result` はレイヤー 0〜9、他は 10 を除く)、動的解像度(`Opening`・`Menu`・`Map` だけ有効)、`probeLayerMask`(`Opening` だけ 1023)、FSR2 の許可(`Opening`・`Map` は無効)、物理カメラの値(`Menu`)、Brain の既定ブレンド(`Menu` は EaseInOut 1.25 秒、`Opening`・`Map` は Cut)と `LensModeOverride`(`Menu` だけ有効)。`Depth` は、1 台になるので不要。通常の遷移・緊急リセット・曲間の Splash 挿入は、画面を覆ってからシーンを読み込み・破棄する | 常駐カメラには、シーン別の値の適用が要る。値は、覆われている間に切り替えられる。`Load`・`Splash`・`Result` は仮想カメラがないので、位置とレンズの持ち方が要る |
| K-12 | `Load`・`Splash`・`Result` のシーンには、3D の描画物(`MeshRenderer` ほか)と Prefab がない。仮想カメラの優先度の最大は、`Opening` 10、`Menu` 10、`Map` 11。Brain は、有効になるたびに前の仮想カメラの記録を消す(Cinemachine の `BlendManager.OnEnable`) | 3 シーンのカメラに映るのは、`MapEnvironment` と空とみられる(`推定`)。仮想カメラを置くなら、曲間の挿入のために、`Splash` は `Opening` より高い優先度が要る。Brain を有効のままシーンを替えると、前の位置からのブレンドを切る対応が要るとみられる(`推定`) |
| K-13 | 既定ブレンドが Cut でないのは `Menu` だけ。`CinemachineBrain.ResetState()` の次の更新は、ブレンドなしで切り替わる。`Menu` の `LensModeOverride` の既定は Perspective で、仮想カメラのレンズは上書きなし(None)、6 台のカメラも物理カメラではない | ブレンドを切らないと、`Menu` に入るときに前のシーンの位置から動くとみられる(`推定`)。K-11 の物理カメラの値の違いは、実行時の見た目に影響しないとみられる |
| K-14 | `Camera.main` を使うコードは、`OpeningState`(曲間の挿入)、`EdgeSpectrumBars`(K-10 の削除のあと、どのシーンにも置かれない)、`RingSpectrumBars`(現行の設定では使わない)、FMOD の VR 向けの表示の処理。`Assets` の DLL に、`Camera` と `get_main` の両方の名前を持つものはない。ワールド空間の Canvas を持つシーン・Prefab もない | 常駐カメラのタグで挙動が変わるのは、実質は `OpeningState` の曲間の無効化だけとみられる(`推定`) |
| K-15 | 仮想カメラがあるのは、`Opening`・`Menu`(`CinemaCamera.prefab` を含む)・`Map` だけ。優先度を実行中に書き換える自作・メンバーのコードは `SwitchingCamera`(10 / 11)。曲間の挿入は、Timeline を止めてから `Splash` を読み込み、`Splash` を破棄してから再生する。`GameFlowRunner` に、カメラを扱うコードはない | 2 シーンの仮想カメラの優先度が影響するのは、画面を覆った遷移と曲間の挿入。挿入は、`Splash` の優先度が `Opening`(最大 10)より高ければ切り替わるとみられる(`推定`)。段 1 の範囲の「`GameFlowRunner` のカメラの部分」は、変える箇所がないとみられる |
| K-16 | 仮想カメラ 36 台のうち、実効の優先度が 0 より大きいのは 9 台(`Opening`・`Menu`・`Map` の `POV`・`Bonnet`・`Bumper`。10 が 8 台、`Map` の `Bumper` が 11)。残る 27 台は 0。`SwitchingCamera` は、名前が一致する仮想カメラを、読み込み済みの全シーンから探す | 帯に分けるとき、書き換えが要るのは 9 台と定数。`Map` の読み込み時に `Menu` が残っていると、`SwitchingCamera` が `Menu` の仮想カメラを選び、開始の視点が `Bumper` にならないことがあるとみられる(現行からの挙動。`推定`) |
| K-17 | `ResultState.EnsureDisplayCamera` が作るカメラは、ビルドだけで作られ、`Camera` の `clearFlags`(単色)とカリング 0 を設定する。`HDAdditionalCameraData` の `clearColorMode` は既定(`Sky`)のまま。HDRP 17.6 は、`fullscreenPassthrough` が有効なカメラの描画を、準備の段階で打ち切る | 現行の表示用カメラは、空などを毎フレーム描いているとみられる(`推定`)。常駐の表示用カメラは、`fullscreenPassthrough` で描画を省ける見込み(`推定`。ビルドで表示の確認が要る) |

決まった対応:

- K-1(2026/11/27): シーンを読み込んだ直後に(起動時に読み込み済みのシーンも対象)、各 Timeline の `CinemachineBrain` 向けの出力へ、常駐の Brain を自動で割り当てる。シーンごとの登録はしない。部品の名前は未決。
- K-2(2026/11/27): `AudioListener` と FMOD の `StudioListener` は、2 つとも常駐カメラに付ける。6 シーンのカメラの `AudioListener` と、`Map` の `StudioListener` は外す。
- K-3・K-8(2026/11/27): `SwitchingCamera` を別のオブジェクトへ移し、`Map` の `###Vehicle###/MainCamera` は削除する。`SceneViewCamera`・`TransformLogData`・`DebugInputVehicles` はシーンからなくなる(スクリプトは残す)。移し先は、`###Vehicle###` の下の新しいオブジェクト `CameraSwitcher`。優先度 10 / 11 と C-1 の帯の衝突は、未決のまま。
- K-4・K-10(2026/11/27): `Opening` のカメラの子 9 個は、カメラのオブジェクトと一緒にシーンから削除する(Prefab とスクリプトは残す)。追従の部品は作らない。
- K-11(2026/11/27): シーン別のカメラの値は、各シーンに置く自作の部品が持ち、読み込み時に自分で常駐カメラへ適用して、破棄時に前の値へ戻す。後から読み込んだシーンを優先する。3.2 の表の「`CameraRig.Apply(_profile)` を、`GameFlowRunner` が `Enter()` の前に呼ぶ」は採らない。
- K-11・K-12(2026/11/27): `Load`・`Splash`・`Result` には、現行のカメラと同じ位置・向き・レンズの仮想カメラを 1 台ずつ置く。`Splash` の仮想カメラは `Opening` より高い優先度にする(値は未決)。
- K-5・K-13(2026/11/27): シーンの部品が、値を適用・復帰するたびに Brain をリセットし、シーンをまたぐブレンドをしない。部品には、シーンで違う値(カリング、`probeLayerMask`、FSR2 の許可、Brain の既定ブレンド、`LensModeOverride`)を現行のまま持たせる。
- K-9・K-14(2026/11/27): 常駐カメラに `MainCamera` タグを付ける。`OpeningState` の曲間挿入のカメラの無効化は外す(C-5)。
- K-3・K-15(2026/11/27): 仮想カメラの優先度は、シーンごとに別の帯の値にする。現行の仮想カメラの値と `SwitchingCamera` の定数を変える。帯は `Load` 100、`Opening` 200、`Menu` 300、`Map` 400、`Result` 500、`Splash` 900。書き換えるのは、優先度が 0 より大きい 9 台(帯+10、帯+11)と定数(410 / 411)。追加する 3 台は 110・510・910。
- K-16(2026/11/27): `SwitchingCamera` は、自分と同じシーンの仮想カメラだけを探すように直す。
- 画面出力(2026/11/27): `MultiScreenSourceCamera` と `SetSourceCamera` を廃止し、`MultiScreenOutput` が常駐カメラを直接持つ(3.4 のとおり)。起動時に 1 回だけ出力先を設定し、Editor では分割しない。
- 部品の名前(2026/11/27): `CameraRig`(`Manager`)、`SceneCameraProfile`(6 シーン。下書きの `StateCameraProfile` の名前は使わない)、`TimelineBrainBinder`(`Manager`)。置き場所は `Assets/#Scripts/Camera/`。この章より前の `StateCameraProfile` は、`SceneCameraProfile` と読む。
- K-17(2026/11/27): 常駐の表示用カメラは `Manager` に置き、`fullscreenPassthrough` を有効にして、常駐カメラより先に描く順にする。`ResultState.EnsureDisplayCamera` は外す。ビルドで表示を確認する(未確認)。
- 画面出力の名前(2026/11/27): `MultiScreenOutput` は、作り直して `MultiMonitorOutput` にする。この章より前の `MultiScreenOutput` は、作り直し後は `MultiMonitorOutput` と読む。
- シーンの変え方(2026/11/27): 一時的な Editor スクリプトを作り、Editor のメニューから実行する。値は現行のシーンから読んで写す。

3.2 の「詰める点」の状況:

- C-2: `Map.unity` の中で、ほかのオブジェクトから `MainCamera` への参照は、Timeline のバインドだけだった。
- C-6: `Result` の `PrintCamera` は、`PrintCanvas` と `RankingCertificatePrinter` が参照する(範囲外のまま)。`Menu` の `EntryTransmission` の Canvas は `Camera` を参照するが、描画モードは Overlay。
- C-7: `HDAdditionalCameraData` は、独自のフレーム設定が 6 台とも無効で、`volumeLayerMask`(1)と `antialiasing`(0)も同じ。違うのは、動的解像度、FSR2 の許可、`probeLayerMask`(`Opening` は 1023)。`Camera` は、FOV、near / far、カリング、Depth などが違う。仮想カメラのレンズは未取得。
