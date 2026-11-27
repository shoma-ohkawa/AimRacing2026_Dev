# 一時メモ: 再構築・再作成の進捗(どの PC からでも再開する)

作成: 2026/11/12(同日に、方針と手順を追記) / 作成者: 24CU0110 大川翔生
対象パス: `Assets/#Scripts/` ほか。計画(対象の一覧)は `Temp_RebuildTargets.md`

一時的なメモ。再構築・再作成が終わったら、`Temp_RebuildTargets.md` とあわせて削除する。`CLAUDE.md` の docs の表には載せていない(`CLAUDE.md` の「進行中の作業」から指す)。

- 確認: `実測`(数値で確認した)、`コード`(ソースを読んだ)、`文書`(既存の docs の記録)、`推定`、`未確認`。
- **この表と実際のコードが食い違ったら、git のコミット(コード)を正とする。** 表を直す。

## 1. 再開の手順(どの PC でも同じ)

1. `git pull`。ワークツリーは `main` だけを使う(`CLAUDE.md`)。
2. このファイルを読み、「4. 現在位置」から続ける。対象の詳細は `Temp_RebuildTargets.md`、設計は `Temp_RebuildDesign.md`。全面刷新で失う現行の値・配線・呼び出し側は、`Temp_RebuildSnapshot.md`(控え)。
3. Unity は 6000.6.5f1。Editor で開いているシーン・Prefab は、ファイルを触る前に保存して閉じる(`.unity`・`.prefab` の YAML はマージが難しい: `VersionControl.md`)。
4. 作業の区切り(1 ファイルが終わるごと、または 1 日の終わり)で、「5. 進捗表」と「6. 作業ログ」を更新する。Unity で保存してから、コミットする。プッシュの前に、あなたへ確認する。
5. 別の PC で続ける前に、プッシュ済みであること。**同じ段を 2 台で同時に触らない。**

## 2. 決定事項(変えない前提)

| 日付 | 決定 | 出所 |
|---|---|---|
| 2026/11/12 | 展示の解像度は 2560×1440 × 3(描画 7680×1440) | あなたの指示 |
| 2026/11/12 | 計測は新しく取らず、`PerfRecords/` の現在の記録を使う。作り直した効果の確認は、全段のあとにまとめて行う | あなたの指示 |
| 2026/11/12 | 再構築・再作成の範囲は、自作スクリプト全体(先頭のヘッダが `@author 24CU0110 大川翔生` の 36 本・8,093 行) | あなたの指示 |
| 2026/11/12 | 自作でないもの(描画系スクリプト、Volume Profile、HDRP、シーン、他メンバーのモジュール)は、必要なものを `Temp_RebuildTargets.md` の「2」に一覧にした | あなたの指示 |
| 2026/11/12 | **方式は全面刷新。** ファイル名・クラス名・構成も変える。シーン・Prefab の参照は張り直し、Inspector の値は取り直す | あなたの回答 |
| 2026/11/12 | **API も変える。** 呼び出し側は、他メンバーのファイルを含めて直す | あなたの回答 |
| 2026/11/12 | 各段の確認は、コンパイル + Missing Script 0 + Editor での通し再生 | あなたの回答 |
| 2026/11/12 | コードの書式は、既存の自作ファイルに合わせる | あなたの回答 |
| 2026/11/12 | 計測の記録の形式(`perf_*.csv` の列、`transitions.csv` のステップ名)は維持する | あなたの回答 |
| 2026/11/12 | 進める順は、設計 → 控え → 段 0〜6 | あなたの回答 |
| 2026/11/12 | `docs/Temp_PortfolioRepository.md` は削除した。`Tools/Portfolio/`、`Templates/PortfolioKit/`、`E:\AimRacing\AimRacing2026_Portfolio` は、削除の選択がなかったので残している。GitHub の `AimRacing2026_Portfolio` と Release `v1.0.0` は公開中で、触らない | あなたの指示 |
| 2026/11/13 | **優先順位は、次の順にする。** ① A-1 の解消(カメラ構成の決定) ② A-4(増加の原因)の調査 ③ A-2(放置中の増加)の測定 ④ 実機で見る点(`BlurFocus` の 3 画面での動作と負荷、左・中央・右の並び、Opening・Menu の FPS の下限) ⑤ 自作の動作不良になりうる箇所(S-2 の購読の残り、S-4 の BGM 別の保持秒数の文字列一致) ⑥ 残りの作り直し。作り直しと独立した安い改善(電柱ケーブル、法線マップ、フォントのアトラス)は、他メンバーの担当なので別扱い。カメラ構成だけが ① に直結する。遷移の骨格と突入演出の既定は、展示のリスクに影響しない | あなたの回答(根拠は `PerfFindings.md` の課題の一覧と、`CurrentStateAnalysis.md` の横断的な傾向) |
| 2026/11/13 | **突入演出(Racing に入るときの `RacingEnterEffect` 系)は、一度廃止する。** 段 4 の `Effect/RacingEnter/` の 3 ファイルは作り直さない(`保留`)。`RacingState` の参照と、`Map.unity` の `m_enterEffectPattern` も外す。必要になったら、あとで作り直す。`BlurFocus` の 3 画面での動作・負荷の確認も、このときまで不要 | あなたの回答(「一度廃止」。解釈は、作業ログに記録) |
| 2026/11/13 | **カメラ構成は (1): 常駐 1 台 + DLSS をシーン別に切り替え可能。** カメラを Manager に常駐させ、DLSS は常時オン(コンテキストを作るのを 1 回にする)。シーン別に DLSS をオフにする設定(データ)も持ち、(3) 相当の運用へ設定だけで戻せる。選んだ理由は、ステージ・シーンを追加しても、DLSS の作成回数がシーン数に比例しないこと。効果は `推定`(実測なし)。切り分けの実験(`PerfFindings.md` の E1・E3)は取らない。Cinemachine の Brain は常駐カメラへ集約する(設計で詰める)。Map のカメラは車両の子なので、作り直しが要る | あなたの回答(推奨を採用) |
| 2026/11/13 | **遷移の骨格は (1): 踏襲して整理。** `GameFlowGraph` の 1 か所定義、差分ロード、どのシーンからでも起動できる Bootstrap を残す。選んだ理由は、最も軽量で高速なこと(遷移の重さはシーンの読み込みとカメラの作成が支配的で、差分ロードが最も有利。`推定`)。S-2・S-3 の問題(購読の残りなど)は、作り直しで直す。読み込みの先読みなどで遷移の `work` を縮められるかは、設計で扱う | あなたの回答(推奨を採用) |
| 2026/11/13 | **設計の未決 7 件を、`Temp_RebuildDesign.md` の案どおりに決めた。** ① G1 の目標値: 1 日 140〜160 プレイを再起動なしで回せる増加(約 33 MB/周以下。`推定`) ② Opening・Menu の FPS の下限: (3) 相当へ戻す場合に決める ③ Cinemachine の優先度: シーンごとの帯 ④ `Result` の表示用カメラ: 常駐の表示用カメラ(DLSS なし) ⑤ 曲間の Splash 挿入: `StateCameraProfile` のカリング ⑥ Loading 画面: `Manager` に常駐(効果は全段のあとに確認) ⑦ 緊急リセット: `MenuState` の購読を `OnDestroy` でも解除(`Exit()` は呼ばない)。未決のまま: 他メンバーの担当者への確認、範囲の端・ポートフォリオ。3 章の他の案(F-2〜F-7、C-8、3.6、3.7)は、案のまま | あなたの回答(「案どおりに決める」) |
| 2026/11/13 | **進め方: 再構築・再作成は、勝手に進めず、1 つずつ、確認と仕様の決定をしながら進める。** 1 ファイル(または 1 つのまとまり)ごとに、現行の挙動、変える点の候補、決めることの選択肢と推奨を示し、あなたが決めてから変更する。「進める」などの指示を、未決の仕様の承認として扱わない。案は、あなたが決めるまで案のまま(「承認と解釈」として記録しない)。次のファイルへは、自動で進まない | あなたの指示(「再生成、再構築の際は勝手に行わず一つずつ確認や仕様を決めながら進めていきたい」)。段 0 を仕様の決定なしで書き直したため、復元した |
| 2026/11/14 | **名前と API(`Temp_RebuildDesign.md` の 3.6)のうち、名前の維持を 3 点決めた。** ① 外から呼ばれる名前と型(`GameFlowRunner` の 5 つ、`GameStateId`、`AutoDemoDriver`、`SingletonMonoBehaviour`、`AppLog`)は維持 ② State のクラス名(7 つ)、`GameStateBindingBase`、`MenuState.m_isEntryTransmissionActive` は維持(`TrackDriveSession` が private 変数をリフレクションで読むため。名前を変えると、エラーなしで自動周回が止まる) ③ `PlayerInput` から呼ぶメソッド名(`OnPedal`・`OnTriger` ほか 8 件)は維持(`OnTriger` の綴りも)。この 3 点は、「全面刷新(クラス名も変える)」への、名前を変えない例外。3.6 の他の行(役割が変わるもの、`static` の接頭辞)は案のまま | あなたの回答(3 件とも推奨を採用) |
| 2026/11/14 | **常駐・シングルトンの仕組みは、`Manager.unity`・`SingletonMonoBehaviour`・`DontDestroyOnLoad` の 3 つとも使い続ける。それぞれに適したオブジェクトを置くよう、調整する。** 2 つ・1 つへの集約はしない。置く基準と現状の置き場は、`Temp_RebuildDesign.md` の 3.6(基準は案) | あなたの回答(「３つを使用のままでいきますが、それぞれに適したオブジェクトを置くように調整を行います」) |
| 2026/11/14 | **`SingletonMonoBehaviour` の仕様 4 点: ① `HasInstance` を足す ② `Instance` の未配置エラーは維持する ③ 重複は現行のまま(`Destroy(this)`。`GameFlowRunner` に `Awake` と `Instance != this` を足す) ④ `static` は `s_`(bool は `s_b`)、定数と `static readonly` は `k_`。** 根拠は、リリースの `Player.log` の未配置エラー(起動の `MultiScreenOutput` が 26 本、終了直前の `GameFlowRunner` が 11 本。どちらも誤報)。詳細は `Temp_RebuildDesign.md` の 3.6 | あなたの回答(「4点とも推奨」) |
| 2026/11/14 | **`Manager`(`Manager.unity`)、`OnDestroy`、シングルトンの配置オブジェクトの整理は、再構築・再作成が終わったあとに、あなたが行う。** 上の「3 つとも使い続け、適したオブジェクトを置く」調整は、この整理のこと。再構築・再作成の間は、既存の配置と `OnDestroy` を、設計で決めた変更(新設の `CameraRig`・Loading 画面を `Manager` に置く、`MenuState` の購読を `OnDestroy` でも解除、`GameFlowRunner` の `Awake` の追加)以外では動かさない(私の進め方。案) | あなたの指示(「再構成、再作成が終わったらManager,OnDestroy,シングルトンの配置オブジェクトの整理を行うので把握しておいてください」) |
| 2026/11/15 | **`AppLog` の仕様 4 点: ① `Log` の条件は `UNITY_EDITOR` + `UNITY_INCLUDE_INSTRUMENTATION`(`DEVELOPMENT_BUILD` の後継) ② 記号は `AppLog` の `k_` の定数にする(`MultiScreenOutput`・`WindowsMonitorInfo` の `[Conditional]` は、段 1 で追随) ③ `Perf*`・`AutoDemoDriver` の素の `Debug.*` は、素のまま(規則の例外) ④ `LogException`・`LogFormat`・一度だけ出す・自動プレフィックスは足さない。** 名前・署名、`Log` がリリースで消えること、`LogWarning`・`LogError` がリリースでも出ることは変えない。詳細は `Temp_RebuildDesign.md` の 3.6 | あなたの回答(「4点とも推奨」) |
| 2026/11/27 | **描画パイプラインは、HDRP のまま再構築を進める。** URP の試験(`AimRacing2026_URPTest`。`Dev` の `b8f808b` の複製)は、再構築の前提にしない。理由は、設計と計測の記録が HDRP の DLSS を前提にしていること。URP の試験は、FPS・VRAM が未測定で、Volumetric Fog・雲・物理ベースの空がない(`文書`: 試験側の `docs/UrpMigrationTest.md`) | あなたの回答(「HDRP で進める」。推奨を採用) |
| 2026/11/27 | **次の展示の予定はない。** 展示の日を基にした期限は置かない。範囲は、2026/11/12 の決定(自作スクリプト全体)から変えていない。展示を根拠にしていた項目(解像度と計測の基準の PC、優先順位、目標 G1・G2)の扱いは未決で、この行では変えない | あなたの回答(「展示の予定はない」) |
| 2026/11/27 | **目標 G1(周回の増加)・G2(走行中の FPS)は見直す。** 新しい基準は未決。2026/11/13 の G1 の決定(約 33 MB/周以下)は、展示の運用条件からの換算なので、新しい基準を決めたら置き換える | あなたの回答(「見直す」) |
| 2026/11/27 | **G2: FPS は、最低 60、最高 144 とする。G1(周回の増加量)は、後で決める。** どちらも、現実的に可能な数値は、後で決める。2026/11/13 の G1 の値(約 33 MB/周以下)と、走行中 50 FPS 以上の下限は、目標として使わない | あなたの指示(「周の増加量は後々決定」「FPSは最低60FPS 最高144FPSとします」「現実的に可能な数値はどちらも後々に決定予定」) |
| 2026/11/27 | **フレームレートの制限は足さない。** 「最高 144」は、144 に制限する意味ではない(現行は `vSyncCount` 0、`targetFrameRate` の指定なし。`コード`) | あなたの回答(「制限はしない」) |
| 2026/11/27 | **カメラの変更の直後に、周回計測を行う。** 2026/11/12 の「計測は全段のあとにまとめて」に、この 1 回を足す(全段のあとの計測は変えない)。試作での切り分けは取らない(2026/11/13 の決定のまま)。測る PC、効かなかった場合の戻り先、変更の範囲(段の区切り)は未決 | あなたの回答(「変更の直後に測る」) |
| 2026/11/27 | **カメラの変更の前後は、展示用 PC(`Ultra9_5060Ti`。Core Ultra 9 285K / RTX 5060 Ti)で測る。** 変更前の基準は、同じ PC で、カメラの変更に着手する前のコード(`b8f808b`)から取り直す(案。ビルドが変わるため)。解像度は未決 | あなたの回答(「展示用 PC で測る」) |
| 2026/11/27 | **計測の解像度は、2560×1440 × 3(描画 7680×1440)。** | あなたの回答(「2560×1440 × 3」。推奨を採用) |
| 2026/11/27 | **段 1 を「カメラの変更一式」に組み直す。** 範囲は、カメラの常駐化に要る新設、`MultiScreenOutput`・`MultiScreenSourceCamera`、`GameFlowRunner`・`OpeningState`・`ResultState` のカメラの部分、`Opening`・`Menu`・`Map` の Timeline の再バインド、`Manager` と 6 シーン、他メンバーのファイル(`SwitchingCamera` ほか)。終えた直後に周回計測する。`GameFlowRunner`・`OpeningState`・`ResultState` の全体の作り直しは、元の段で行う。`WindowsMonitorInfo`・`MultiScreenTargetSelector` の作り直しは、計測の後に回す。**各対象の仕様(新設の名前、`MultiScreenSourceCamera` の廃止など)は案のままで、1 つずつ決める** | あなたの回答(「組み直す」。推奨を採用) |
| 2026/11/27 | **作り直しの方式は、全面刷新のまま**(2026/11/12 の決定を変えない。`.meta` も新しくし、シーンの参照は張り直し、Inspector の値は取り直す)。`.meta` を残す案は採らない。2026/11/14 の名前の維持も変えない | あなたの回答(「全面刷新のまま」) |
| 2026/11/27 | **追加の作業範囲(自作でないもの)は、一覧のすべてを対象にする。** `Temp_RebuildTargets.md` の「2」(描画系スクリプト、Volume Profile・HDRP・ライティング、シーン・Prefab、他メンバーのモジュール)と、同日の照合で見つけた漏れ(`SceneViewCamera`、`TransformLogData`、`DebugInputVehicles`、`Opening` のカメラの子の Prefab 7)。電柱ケーブルは一覧にあるので含める(2026/11/13 の「別扱い」から変える)。一覧にない法線マップ(T-2)とフォントのアトラス(U-1)は、この決定の対象外。各対象の扱い(修正・再作成・削除)、時期、担当者への確認は未決 | あなたの回答(「一覧すべて」) |
| 2026/11/27 | **追加分のうち、`Result` の描画、負荷の削減、整理・削除をいつ進めるかは、そのときに決める。** カメラの変更に必要な分は、段 1 に含める(同日の決定のまま) | あなたの回答(「そのとき決定」) |
| 2026/11/27 | **すべてのファイル(他メンバーのものを含む)は、変更してよい。** 条件は、① いつでも復元できるようにする ② 担当者が変更を加えた場合は、担当者の変更を優先する。これで、「担当者へ確認してから直す」という方針は置き換える。復元と優先の具体的な手順は未決 | あなたの回答(「すべてのファイルは変更可能です」「いつでも復元できるようにする必要や、担当者が変更を加えた場合はそちらの変更を優先します」) |
| 2026/11/27 | **復元と、担当者の変更の優先の手順を決めた**(「8」)。段に入る前の Git のタグと、変えた他メンバーのファイルの一覧で復元する。競合は、担当者の版を残す | あなたの回答(「その手順にする」。推奨を採用) |
| 2026/11/27 | **段 1 の Timeline の再バインドは、自動で割り当てる。** シーンを読み込んだ直後に(起動時に読み込み済みのシーンも対象)、各 Timeline の `CinemachineBrain` 向けの出力へ、常駐の Brain を割り当てる。`PlayableDirector` をシーンごとに登録しない。割り当てる部品は自作側に作り、名前は未決。読み込みと同時に再生する 1 個(`Menu`)で、再生グラフの作り直しが要るかは未確認 | あなたの回答(「自動で割り当てる」。推奨を採用) |
| 2026/11/27 | **段 1 の音の受け手: `AudioListener` と FMOD の `StudioListener` は、2 つとも常駐カメラに付ける。** 6 シーンのカメラの `AudioListener` と、`Map` のカメラの `StudioListener` は外す。FMOD の初期化が起動時に移るとみられる点(`推定`)は、Editor で確認する(未確認) | あなたの回答(「2 つとも常駐に付ける」。推奨を採用) |
| 2026/11/27 | **段 1 の `Map` のカメラのオブジェクト: `SwitchingCamera` を別のオブジェクトへ移し、`###Vehicle###/MainCamera` は削除する。** `SceneViewCamera`・`TransformLogData`・`DebugInputVehicles` は、このシーンからなくなる(スクリプトのファイルは残す)。`MultiScreenSourceCamera` のスクリプトを廃止するかは未決。移し先は未決 | あなたの回答(「移して削除する」。推奨の「残して部品を外す」は採らない) |
| 2026/11/27 | **`SwitchingCamera` の移し先は、`Map` の `###Vehicle###` の下に新しく作るオブジェクト `CameraSwitcher`。** 移したあと、設定(`m_horizonLevelSpeed` 18、仮想カメラの一覧 `POV`・`Bonnet`・`Bumper`)が引き継がれていることを確認する(未確認) | あなたの回答(「CameraSwitcher に移す」。推奨を採用) |
| 2026/11/27 | **`Opening` のカメラの子 9 個(`LineRenderer` の Prefab 7、`FX_EdgeBars` 2)は、`Opening` のカメラのオブジェクトと一緒に、シーンから削除する。** Prefab とスクリプトのファイルは残す。常駐カメラに追従させる部品は作らない。削除のあと、`EdgeSpectrumBars` はどのシーンにも置かれないので、`Temp_RebuildTargets.md` の「再作成」の扱いは未決 | あなたの回答(「一緒に削除する」。推奨を採用) |
| 2026/11/27 | **シーン別のカメラの値は、各シーンに置く自作の部品が持ち、部品が自分で常駐カメラへ適用する。** シーンの読み込み時に適用し、破棄時に前の値へ戻す。後から読み込んだシーンを優先する。`GameFlowRunner` が `Enter()` の前に適用する設計の下書きの案は採らない。部品の名前は未決 | あなたの回答(「部品が自分で適用」。推奨を採用) |
| 2026/11/27 | **仮想カメラのない `Load`・`Splash`・`Result` には、現行のカメラと同じ位置・向き・レンズの仮想カメラを 1 台ずつ置く。** 6 シーンとも、位置とレンズは Brain が仮想カメラから反映する。曲間の挿入で切り替わるように、`Splash` の仮想カメラは `Opening` より高い優先度にする(値は未決) | あなたの回答(「仮想カメラを置く」。推奨を採用) |
| 2026/11/27 | **シーンを替えるときは、前の位置からブレンドせずに切り替える(現行と同じ)。** シーンの部品が、値を適用・復帰するたびに Brain をリセットする。部品には、シーンで違う値を現行のまま持たせる(カリング、`probeLayerMask`、FSR2 の許可、Brain の既定ブレンド、`LensModeOverride`。仮想カメラを足す 3 シーンの既定ブレンドは Cut)。`Menu` の中の仮想カメラのブレンドが変わらないことは、Editor で確認する(未確認) | あなたの回答(「ブレンドしない」。推奨を採用) |
| 2026/11/27 | **常駐カメラに `MainCamera` タグを付ける。** どの State でも `Camera.main` は常駐カメラになる。`OpeningState` の曲間挿入のカメラの無効化は外す(2026/11/13 の C-5 の決定のとおり) | あなたの回答(「タグを付ける」。推奨を採用) |
| 2026/11/27 | **仮想カメラの優先度は、シーンごとに別の帯の値にする**(2026/11/13 の C-1 の決定のとおり)。現行の仮想カメラの値と、`SwitchingCamera`(他メンバー作成)の定数は変える。帯の値と、変える台数は未決。`Splash` は、曲間の挿入のため、`Opening` より高い帯にする | あなたの回答(「シーンごとに分ける」。推奨の「`Splash` だけ高くする」は採らない) |
| 2026/11/27 | **仮想カメラの優先度の帯: `Load` 100、`Opening` 200、`Menu` 300、`Map` 400、`Result` 500、`Splash` 900。** 書き換えるのは、現行の優先度が 0 より大きい 9 台(10 は帯+10、11 は帯+11)と、`SwitchingCamera` の定数(410 / 411)。追加する `Load`・`Result`・`Splash` の仮想カメラは、110・510・910。優先度が 0 の 27 台は変えない | あなたの回答(「この案にする」。推奨を採用) |
| 2026/11/27 | **`SwitchingCamera` は、自分と同じシーンの仮想カメラだけを探すように直す。** 他メンバーのファイルの変更なので、「8」の手順(別のコミット、変えたファイルの一覧)に従う。直す前の現象(開始の視点が `Bumper` にならないことがある)は、再現していない(未確認) | あなたの回答(「自分のシーンに絞る」。推奨を採用) |
| 2026/11/27 | **`MultiScreenSourceCamera` と `MultiScreenOutput.SetSourceCamera` を廃止し、`MultiScreenOutput` が常駐カメラを Inspector で直接持つ。** 起動時に 1 回だけ出力先を設定する。Editor で分割しない挙動は変えない | あなたの回答(「廃止して直接持つ」。推奨を採用) |
| 2026/11/27 | **新しい部品は、`CameraRig`(常駐。シーンの値の適用と Brain のリセット)、`SceneCameraProfile`(各シーン。違う値を持ち、自分で適用)、`TimelineBrainBinder`(常駐。Timeline への Brain の割り当て)の 3 つ。** ファイルは `Assets/#Scripts/Camera/` に置く。下書きの `StateCameraProfile` の名前は使わない | あなたの回答(「この 3 つにする」。推奨を採用) |
| 2026/11/27 | **常駐の表示用カメラ(C-4)は、`Manager` に置き、`HDAdditionalCameraData` の Fullscreen Passthrough を有効にして HDRP の描画を省く。** 常駐カメラより先に描く順にする。`ResultState.EnsureDisplayCamera` は外す。ビルドで画面が正しく表示されることを確認する(未確認) | あなたの回答(「描画を省く」。推奨を採用) |
| 2026/11/27 | **`MultiScreenOutput` は、作り直して `MultiMonitorOutput` に名前を変える。** `MultiScreenOutput.md` などの現行の記述は、変更のときに直す。日付つきの記録は書き換えない。`WindowsMonitorInfo`・`MultiScreenTargetSelector` の名前は、計測の後の作り直しで決める | あなたの回答(「MultiMonitorOutput」。推奨を採用) |
| 2026/11/27 | **段 1 のシーンの変更は、一時的な Editor スクリプトで適用する。** 私がスクリプトを書き、あなたが Editor のメニューから実行する。現行のシーンの値を読んで写す。担当者の版を取り直したときは、同じスクリプトでやり直す。シーンの YAML は直接書き換えない | あなたの回答(「Editor スクリプトで行う」。推奨を採用) |
| 2026/11/27 | **段 0 の Editor での確認は、段 1 の着手前に済ませる。** 条件は、`error CS` がない、`AppLog.cs` に `UAC0009` が出ない、Missing Script の警告がない、`Load` から `Result` を経て次の周に入るまでエラーがない。合格したら段 0 を完了にして、タグ `before-stage1` を付ける(プッシュの前に確認する) | あなたの回答(「着手前に確認する」。推奨を採用) |
| 2026/11/27 | **段 0 は完了とする。** 段 0 の変更より前の記録にもあるエラー 5 種と Missing Script の警告 1 件(「6. 作業ログ」)は、除いて合格とする。`SceneCameraFollowSetter` をシーンから外すかは未決 | あなたの回答(「完了にする」。推奨を採用) |
| 2026/11/27 | **カメラの変更の前の基準は、展示用 PC の既存の 2560×1440 × 3 の周回記録(`PerfRecords/Ultra9_5060Ti/perf`。`base` 5 回で中央値 908 MB/周)を使う。** 変更後の結果で判断がつかないとき(増え方が `nodlss` と `base` の中間になる場合など)だけ、`before-stage1` をビルドして取り直す。同日の「変更前の基準は取り直す」の案は採らない | あなたの回答(「既存の記録を使う」。推奨を採用) |
| 2026/11/27 | **段 1 の実装の順:** 0 Unity が書き換えた 2 ファイルを戻す、1 `CameraRig`、2 `SceneCameraProfile`、3 `TimelineBrainBinder`、4 `MultiMonitorOutput`、5 シーンを変える一時的な Editor スクリプト、6 切り替え(スクリプトを実行して `Manager` と 6 シーンを変え、`OpeningState`・`ResultState` を直し、`MultiScreenOutput`・`MultiScreenSourceCamera` を削除する。`SwitchingCamera` の修正は別のコミット)。1〜5 は 1 ファイルずつ仕様を示し、決定の後に書いて、コンパイルを確認する。6 までは、新しい部品を使わない | あなたの回答(「一度この順で進めるようにします」) |

根拠(計測と分析)は、`PerfFindings.md` の 2026/11/12 の追記と、`CurrentStateAnalysis.md`。

## 3. 方針と手順

### 方針

| 項目 | 内容 |
|---|---|
| 方式 | 全面刷新。ファイル名・クラス名・構成も変える。`.meta` の GUID も変わるので、シーン・Prefab の参照は張り直す |
| 内容 | API も変える。他メンバーのファイルを直すときは、直す箇所を示す。すべて変更してよいが、いつでも復元できるようにし、担当者の変更を優先する(2026/11/27) |
| 確認 | 各段で、① コンパイル(私が Unity 付属の Roslyn で確認) ② Missing Script 0 ③ Editor での通し再生(あなたが確認)。実機ビルドと計測は、全段のあとにまとめて(カメラの変更の直後に、周回計測を 1 回足す。2026/11/27) |
| 書式 | 既存の自作ファイルに合わせる(波括弧は改行、Allman、スペース 4)。`CLAUDE.md` の例(波括弧を 1 段下げ、タブ)とは違うが、「波括弧を改行する」の文言は満たす。命名・ヘッダ・コメントは `CLAUDE.md` どおり |
| 計測の形式 | 維持する。`perf_*.csv` の列(`schema` 2)、`transitions.csv` のステップ名、`state` 列の番号と State の対応(Splash 0、Opening 1、Menu 2、Intro 4、Racing 5、Result 6、Load 7)。`GameStateId` の値を変えるなら、計測の側で変換する。`lap_report.py`・`server.py`・`viewer.html` は、そのまま使う |

### 既定(あなたが変えなければ、この方針で進める。案)

| 項目 | 既定 |
|---|---|
| コミット | 段(またはフェーズ)の区切りごと。プッシュの前に、毎回あなたへ確認する |
| docs | 段ごとに、関連する docs を直す。節の見出しは変えない(他の docs とコードが参照している) |
| 他メンバーのファイル | 触る前に、直す箇所の一覧を見せる |
| 条件コンパイル | `DEVELOPMENT_BUILD` は Unity 6.6 で非推奨(警告 UAC0009)。置き換えは、`AppLog` を作るときに決める。調べた範囲(下)では、公式の置き換えの表は見つからなかった |

`DEVELOPMENT_BUILD` の調査(2026/11/12。`文書`、Web の要約。Unity 公式の移行表は未確認):

- Unity 6.6 で `UNITY_64` と `DEVELOPMENT_BUILD` が非推奨になった。`#if` と `[Conditional]` で使うと、`DEVELOPMENT_BUILD` は UAC0009 の警告。後継は、Player Setting の Managed Code Variant。6.6 では動く。フォーラムの告知は、6.8 で削除としている。
- `DEBUG` は、旧来は `UNITY_EDITOR || DEVELOPMENT_BUILD` と同じ。Managed Code Variant が Debug のときだけ成り立つ可能性がある(未確認)。`UNITY_ENABLE_CHECKS` は、`DEVELOPMENT_BUILD` と同じではない(Input System の PR の記述)。実行時の判定は `Debug.isDebugBuild`(ただし引数の評価は省けない)。
- 参照: [フォーラムの告知](https://discussions.unity.com/t/unity-64-and-development-build-deprecation-and-managed-code-variants/1721546)、[6.6 のアップグレードガイド](https://docs.unity.com/en-us/engine/6000.7/manual/upgrade-guides/upgrade-guide-unity66.md)。

### 手順

| フェーズ | 内容 | 成果物 |
|---|---|---|
| 0 設計 | 目標、構成(カメラ、遷移、State、画面出力)、名前と API の方針、移行計画を決める。**検討中の 2 件(カメラ構成、遷移の骨格)が決まるまで、段 0 以降は始めない** | `Temp_RebuildDesign.md`(一時。決まってから作る) |
| 1 控え | 全面刷新で失うものを、先に記録する。現行の Inspector の値(秒数・色・BGM 別の保持秒数・`GameStateId` の整数・各 State の設定)、シーンの配線(どのシーンの、どの GameObject に何が付いているか)、呼び出し側(他メンバーのファイルを含む)。**設計に依存しないので、設計と並行して進められる** | `Temp_RebuildSnapshot.md`(一時。2026/11/12 に作成済み) |
| 2 実装 | 段 0 → 6。各段: 設計の確認 → 実装 → コンパイル → シーンの張り直し → Missing Script 0 → Editor での通し再生 → docs → コミット | コード、シーン |
| 3 仕上げ | 実機ビルド、計測(まとめて。効果の確認)、docs の更新、一時ファイルの削除。**これとは別に、`Manager`・`OnDestroy`・シングルトンの配置オブジェクトの整理を、あなたが行う(2026/11/14。時期は、再構築・再作成の終了後。計測の前か後か、一時ファイルの削除との前後は未決)** | |

## 4. 現在位置

**フェーズ 0(設計)。検討中だった 2 件(カメラ構成、遷移の骨格)は、2026/11/13 に決めた(どちらも (1)。「2. 決定事項」)。`Temp_RebuildDesign.md` を同日に作成し、その「6」の 7 件を決めた。3.6(名前と API の方針)のうち、名前の維持 3 点と、3 つの仕組みを使い続けること、`SingletonMonoBehaviour` の仕様 4 点を 2026/11/14 に決めた(「2. 決定事項」)。`AppLog` の仕様 4 点も、2026/11/15 に決めた。段 0 の 2 ファイル(`SingletonMonoBehaviour.cs`、`AppLog.cs`)は書き直した(「5. 進捗表」は作業中。Editor での確認が残る)。次は段 1(カメラ)。** フェーズ 1(控え)は、2026/11/12 に作成した(`Temp_RebuildSnapshot.md`)。優先順位は、2026/11/13 に決めた(「2. 決定事項」)。コードの変更は、`SingletonMonoBehaviour.cs` と `AppLog.cs` だけ(2026/11/26 にコミット)。アセットの変更は、まだない。

2026/11/27: 段 1 に入る前に、問題点をコードとシーンで照合し(「6. 作業ログ」)、方針を 1 つずつ確定している。① 描画パイプラインは HDRP のままと決めた。② 次の展示の予定はない(範囲は自作全体のまま)。展示を根拠にしていた目標(G1・G2)は見直し、G2 は FPS の最低 60・最高 144、G1 は後で決めると決めた(実現可能な値も後で決める)。フレームレートの制限は足さない。③ カメラの変更の直後に、展示用 PC(2560×1440 × 3)で周回計測を行う(戻り先は未決)。④ 段 1 を「カメラの変更一式」に組み直した。⑤ 作り直しの方式は全面刷新のまま。**方針(①〜⑤)は確定。次は、段 1 の仕様を 1 件ずつ決める。** 照合で分かった依存(`Temp_RebuildDesign.md` の「7」)の対応と、他メンバーの担当者への確認を含む。未決: 計測で効かなかった場合の戻り先、G1 の値、現実的に可能な FPS の値。変更前の基準の計測は、未実施。追加の作業範囲(自作でないもの)は、一覧のすべてと決めた(扱いは対象ごとに決める。`Result` の描画、負荷の削減、整理・削除の時期は、そのときに決める)。他メンバーのファイルは、すべて変更してよいと決めた(復元できるようにし、担当者の変更を優先する)。復元と優先の手順も決めた(「8」)。段 1 の 2 件目(Timeline の再バインド)は、自動で割り当てると決めた。段 1 の 3 件目の ①(音の受け手の置き場)は、2 つとも常駐カメラに付けると決めた。② は、`SwitchingCamera` を `CameraSwitcher` へ移して、`MainCamera` を削除すると決めた。4 件目(`Opening` のカメラの子 9 個)は、カメラと一緒に削除すると決めた。段 1 の 5 件目(シーン別のカメラの値)の ① は、各シーンの部品が自分で適用すると決めた。② は、`Load`・`Splash`・`Result` に仮想カメラを置くと決めた。③ は、シーンをまたぐブレンドをしないと決めた。④ は、常駐カメラに `MainCamera` タグを付けると決めた(5 件目は完了)。6 件目(仮想カメラの優先度)は、帯の値と、書き換える 9 台まで決めた。7 件目(`SwitchingCamera` の仮想カメラの探し方)は、自分のシーンに絞ると決めた。8 件目(画面出力との接続)は、`MultiScreenSourceCamera` を廃止して直接持つと決めた。9 件目(部品の名前)は、`CameraRig`・`SceneCameraProfile`・`TimelineBrainBinder` の 3 つと決めた。10 件目(表示用カメラ)は、描画を省くと決めた。11 件目(名前)は、`MultiMonitorOutput` と決めた。把握している仕様の未決は、これでなくなった。段 1 の着手の手順の ① は、Editor スクリプトで適用すると決めた。② 段 0 の Editor での確認は、着手前に済ませると決めた。2026/11/27 の Editor での確認は、この PC の `Library` の ShaderGraph パッケージの欠けでコンパイルが通らず、できていない(「6. 作業ログ」)。欠けたキャッシュのフォルダは、同日に削除したが、開き直しても展開されなかったので、`Library` ごと退避した(「6. 作業ログ」)。`Library` を作り直して、コンパイルは通り、Editor での通し再生も終えた(2026/11/27)。ログには、段 0 より前の記録にもあるエラーと Missing Script の警告が残る(「6. 作業ログ」)。同日に、段 0 を完了と決め、docs をコミットして、そのコミットにタグ `before-stage1` を付ける。コミット `97c649f` とタグは、同日にプッシュした。変更前の基準は、既存の 1440p の記録を使うと決めた。段 1 の実装の順を決め(「2. 決定事項」)、順の 0 は終えた。**次は、順の 1(`CameraRig`)の仕様を示して決める。**照合の結果は、`Temp_RebuildDesign.md` の「7」の K-7〜K-17。

検討していたこと(2026/11/13 に、どちらも (1) で決定。選択肢と材料の記録):

| 項目 | 選択肢 | 材料 |
|---|---|---|
| カメラ構成 | (1) 常駐 1 台 + DLSS をシーン別に切り替え可能 (2) 常駐 1 台に統合 (3) シーンごとのカメラを維持し、DLSS を Map だけに残す | 増加の主因は DLSS のカメラの作成と破棄(`nodlss` で 95〜99% 減。`実測`)。(3) は実測済み: 1440p で +908 → +377 MB/周(2 回で一致)、Opening 43.8 / Menu 65.7 FPS(`実測`)。(1)(2) の効果は `推定`(破棄されたカメラが解放されない原因 A-4 が未特定)。計測は最後なので、(1) は戻せる保険つき。**A-4 は 2026/11/13 に調べた**(`PerfFindings.md` の追記): 解放の経路はソースの上では動き、既知の問題は見つからず、原因は未特定。DLSS のコンテキストは、カメラが作られるたびに 2 回作られるとみられ(読み取り)、作成・破棄の回数を減らす (1)(2) とは矛盾しない。切り分けの実験(E1〜E3)は未実施 |
| 遷移の骨格 | (1) 踏襲して整理 (2) State を純 C# クラスにする (3) シーン構成から変える | (1) は、現行の利点(`GameFlowGraph` の 1 か所定義、差分ロード、どのシーンからでも起動できる Bootstrap)を残せる(`CurrentStateAnalysis.md` の S-2)。(2)(3) は影響が大きく、Load/Unload の回数やメモリへの影響が未検証 |

控えで分かったこと(`コード`。詳細は `Temp_RebuildSnapshot.md`):

- `Map.unity` の `RacingState.m_enterEffectPattern` は 4 = `BlurFocus`。コードの既定と `GameStates.md` の記述は `LaunchCombo`。`BlurFocus` は、3 画面での動作と負荷が未確認。
- `garage!move.asset`(V-6)は、`Map.unity` の `Glitch` という Volume が使っている。未参照ではない。
- カメラは 6 シーンに 1 台ずつ(`Result` だけ +1 台、無効)。すべて DLSS が有効。`Map` のカメラは車両の子で、Cinemachine の Brain は `Map`・`Menu`・`Opening` にある。カメラ構成の設計の材料。
- 自作の型をシーンに置いているのは 14 種類。UnityEvent・`PlayerInput` から自作のメソッドを呼ぶ配線は、`Menu`(6 件)と `Opening`(2 件)。
- 自作の外から呼ばれるのは、`GameFlowRunner`、`GameStateId`、`AutoDemoDriver`、`SingletonMonoBehaviour`(4 クラスが継承)、`AppLog`(35 ファイル)など。

次の一手:

優先順位(「2. 決定事項」の 2026/11/13)に従う。

1. カメラ構成(優先順位 ①)は、(1) で決めた。A-4 の調査(優先順位 ②)は終えた(原因は未特定)。切り分けの実験(`PerfFindings.md` の追記の E1・E3)は取らない。
2. 遷移の骨格は、(1) で決めた。突入演出は「一度廃止」と決めた。
3. `Temp_RebuildDesign.md` の 3.6 の名前の維持 3 点と、`SingletonMonoBehaviour` の仕様 4 点(2026/11/14)と、`AppLog` の仕様 4 点(2026/11/15)は、決めた。段 0 の 2 ファイルは書き直し、2026/11/27 に完了にした。**次は段 1(カメラ)**(「2. 決定事項」の進め方。自動では進まない)。3.6 の他の行(役割が変わるもの)、未決の範囲の端・ポートフォリオ、3 章の他の案(F-2〜F-7、C-8、3.7)は、該当する段の着手前に確認する。
4. カメラの変更の直後に周回計測を行うと、2026/11/27 に決めた(「2. 決定事項」)。測るのは展示用 PC(2560×1440 × 3)。変更の範囲は、段 1(カメラの変更一式)。

そのほかの未決:

| 項目 | 内容 |
|---|---|
| Opening・Menu の FPS の下限 | カメラ構成が (3) のとき、1440p で Opening が 43.8、Menu が 65.7 FPS になる。走行中の下限 50 は決まっているが、この 2 つは未決。**常時オン((1))では DLSS が残るので決めない。(3) 相当へ戻す場合に決める(2026/11/13)。2026/11/27 に、FPS の目標を最低 60・最高 144 に変えた(現実的に可能な値は後で決める。「2. 決定事項」)** |
| 他メンバー作成のファイル | **決定済み(2026/11/27): すべて変更してよい**(「2. 決定事項」)。復元と担当者優先の手順は「8」 |
| 範囲の端 | `.cs` 以外(`Tools/PerfViewer/`、`Tools/Portfolio/`)を含めるか。ヘッダのない自作ファイルがあるか(未確認) |
| 突入演出の既定 | **決定済み(2026/11/13): 一度廃止**(「2. 決定事項」)。`Map.unity` は `BlurFocus`(4)、コードの既定は `LaunchCombo` だった。廃止の影響範囲(`RacingState`、`Map.unity`、`GameStates.md`)は、段 3・段 4 で直す |
| ポートフォリオの残り | `Tools/Portfolio/`、`Templates/PortfolioKit/`(未追跡で、この PC だけにある)、`E:\AimRacing\AimRacing2026_Portfolio` の扱い |
| `Manager`・`OnDestroy`・シングルトンの配置の整理 | あなたが、再構築・再作成の終了後に行う(2026/11/14)。材料は、`Temp_RebuildDesign.md` の 3.6(現状の置き場の表、置く基準の案、仕様 4 点)と、`OnDestroy` の誤報(終了直前の `GameFlowRunner` 未配置エラー 11 本。`GameStateBindingBase.OnDestroy` の `Instance?.Unregister`。`HasInstance` で避けられる)。**この整理が一時ファイルの削除より後になる場合は、材料を `CommonFoundation.md` などの恒久の docs へ移してから削除する(`CLAUDE.md` の「進行中の作業」は、4 つの一時ファイルの削除を終了条件にしている)** |

## 5. 進捗表

状態: `未着手` / `設計中` / `作業中` / `完了` / `保留`。

**全面刷新のため、ファイル名・構成が変わる。この表の行は、設計のあとで作り直す。** 区分は、作り直しの大きさの目安。

「完了」の条件: ① Unity 6000.6.5f1 でコンパイルが通る(`error CS` 0 件) ② 関連するシーン・Prefab で、Missing Script がない ③ Editor で通し再生できた(あなたが確認) ④ 関連する docs を直した ⑤ コミット済み。実機・計測は、全段のあと。

### 自作スクリプト(`Assets/#Scripts/` からのパス。現行のファイル)

| 段 | ファイル | 区分 | 状態 | 更新(日付・PC) | メモ |
|---|---|---|---|---|---|
| 0 | `Utility/SingletonMonoBehaviour.cs` | 再作成 | 完了 | 2026/11/27 `13600K_4070Ti` | 仕様 4 点は決定済み。`HasInstance` を足した。Editor でのコンパイルと通し再生を確認済み(2026/11/27) |
| 0 | `Utility/AppLog.cs` | 再作成 | 完了 | 2026/11/27 `13600K_4070Ti` | 仕様 4 点は決定済み(3.6)。条件記号を `UNITY_INCLUDE_INSTRUMENTATION` に変え、`k_` の定数を足した。Roslyn でコンパイルと呼び出しの除去を確認済み。Editor でのコンパイル、`AppLog` から UAC0009 が消えたこと、通し再生を確認済み(2026/11/27)。Development Build での出力は未確認(完了の条件には含まない)。`MultiScreenOutput` の `[Conditional]` は段 1、`WindowsMonitorInfo` は作り直すとき(計測の後) |
| 1 | `Camera/MultiScreenOutput.cs` | 再構築 | 未着手 | | カメラの変更一式(直後に周回計測。2026/11/27) |
| 1 | `Camera/MultiScreenSourceCamera.cs` | 再構築 | 未着手 | | 同上。廃止は案 |
| 1 | `Camera/WindowsMonitorInfo.cs` | 再作成 | 未着手 | | 計測の後に回す(2026/11/27) |
| 1 | `Camera/MultiScreenTargetSelector.cs` | 再作成 | 未着手 | | 同上 |
| 2 | `GameManager/Flow/GameStateId.cs` | 再作成 | 未着手 | | 計測の `state` 列の番号の対応は保つ |
| 2 | `GameManager/Flow/IGameState.cs` | 再作成 | 未着手 | | |
| 2 | `GameManager/Flow/GameSceneGroup.cs` | 再作成 | 未着手 | | |
| 2 | `GameManager/Flow/GameFlowGraph.cs` | 再作成 | 未着手 | | |
| 2 | `GameManager/Flow/GameStateBindingBase.cs` | 再作成 | 未着手 | | |
| 2 | `GameManager/Flow/GameFlowRunner.cs` | 再構築 | 未着手 | | カメラの部分は段 1(2026/11/27) |
| 2 | `GameManager/Flow/FlowTiming.cs` | 再作成 | 未着手 | | |
| 2 | `GameManager/Flow/SessionCacheRefresher.cs` | 再作成 | 未着手 | | |
| 2 | `GameManager/Flow/TransitionFadeController.cs` | 再作成 | 未着手 | | |
| 3 | `GameManager/GameStates/LoadState.cs` | 再作成 | 未着手 | | |
| 3 | `GameManager/GameStates/SplashState.cs` | 再作成 | 未着手 | | |
| 3 | `GameManager/GameStates/OpeningState.cs` | 再構築 | 未着手 | | カメラの部分は段 1(2026/11/27) |
| 3 | `GameManager/GameStates/MenuState.cs` | 再作成 | 未着手 | | |
| 3 | `GameManager/GameStates/IntroState.cs` | 再作成 | 未着手 | | |
| 3 | `GameManager/GameStates/RacingState.cs` | 再作成 | 未着手 | | |
| 3 | `GameManager/GameStates/ResultState.cs` | 再構築 | 未着手 | | カメラの部分は段 1(2026/11/27) |
| 4 | `UI/Loading/LoadingScreenController.cs` | 再作成 | 未着手 | | |
| 4 | `UI/Loading/TitleLogoOverlay.cs` | 再作成 | 未着手 | | |
| 4 | `UI/TimeRemainingCountdown.cs` | 再作成 | 未着手 | | |
| 4 | `Effect/RacingEnter/RacingEnterEffect.cs` | 再作成 | 保留 | 2026/11/13 `13600K_4070Ti` | 一度廃止(「2. 決定事項」)。作り直さない |
| 4 | `Effect/RacingEnter/RacingEnterBlurPass.cs` | 再作成 | 保留 | 2026/11/13 `13600K_4070Ti` | 同上 |
| 4 | `Effect/RacingEnter/RacingEnterEffectPattern.cs` | 再作成 | 保留 | 2026/11/13 `13600K_4070Ti` | 同上 |
| 5 | `Perf/PerfCsvRecorder.cs` | 再作成 | 未着手 | | CSV の形式(`schema` 2)は変えない |
| 5 | `Perf/PerfAutoLapRunner.cs` | 再構築 | 未着手 | | |
| 5 | `Perf/PerfTransitionRecorder.cs` | 再作成 | 未着手 | | ステップ名は変えない |
| 5 | `Perf/PerfNativeMetrics.cs` | 再作成 | 未着手 | | |
| 5 | `Perf/PerfCsvFormat.cs` | 再作成 | 未着手 | | |
| 5 | `Utility/AutoDemoDriver.cs` | 再作成 | 未着手 | | |
| 6 | `Editor/ProjectZipWhitelist.cs` | 再作成 | 未着手 | | |
| 6 | `Editor/CurveSignAdjustWindow.cs` | 再作成 | 未着手 | | |

### 自作でないもの(`Temp_RebuildTargets.md` の「2」。まとまりごと)

| 節 | まとまり | 内容 | 状態 | 更新(日付・PC) | メモ |
|---|---|---|---|---|---|
| 2-A | カメラ構成 | `SwitchingCamera.cs`、`CustomizeCameraRotation.cs`、`SceneViewCamera.cs`、`TransformLogData.cs`、`DebugInputVehicles.cs`、`Opening` のカメラの子の Prefab 7 | 未着手 | | 後ろの 4 件は、2026/11/27 に漏れを追加 |
| 2-A | Opening の負荷 | `EdgeSpectrumBars.cs`、`RingSpectrumBars.cs` | 未着手 | | |
| 2-A | Map の毎フレームの無駄 | `UtilityPoleCable.cs`(と Prefab)、`goal_destroyAtEndScene.cs`、`BlinkingUI.cs` | 未着手 | | |
| 2-A | 自作に合わせる | `DebugKey.cs`、`SplashFade.cs` | 未着手 | | 自作の API が決まってから |
| 2-A | 削除 | `Glitch.cs`、`GarageGlitchTitle.cs`、`CarVisible1.cs`、`Entry.cs`、`UI_Meter.cs` | 未着手 | | 消す前に参照を確認 |
| 2-B | Map の Volume | `Map2025_tmp terae.asset`(V-1)、`Map2025.asset`(V-2) | 未着手 | | |
| 2-B | Opening・Menu の Volume | `Opening 2025 Volume Profile.asset`(V-4)、`Opening2024 Volume Profile.asset`(V-5)、`MenuScene.asset`(V-7) | 未着手 | | |
| 2-B | HDRP の設定 | `HDRenderPipelineAsset.asset`(H-1)、`HDRenderPipelineGlobalSettings.asset`(H-2)、`ProjectSettings/` の 3 本(H-3) | 未着手 | | |
| 2-B | Rich FX・未使用 | `DefaultSettingsVolumeProfile.asset`(V-3)、Rich FX(V-10、M-3)、`garage!move.asset`(V-6)、`DefaultLookDevProfile.asset`(V-8) | 未着手 | | |
| 2-B | ライティング | `*.lighting`(L-3)、`OcclusionCullingData.asset`(L-4) | 未着手 | | |
| 2-C | シーン・Prefab | `Manager.unity` ほか 8 シーン、`chu~car~jo~.prefab`(L-1)、`CinemaCamera.prefab` | 未着手 | | 自作の再作成のあとで、参照を張り直す |
| 2-D | 他メンバーのモジュール | `SoundManager`、`GameManager`、`TCPserver` ほか | 未着手 | | 自作の API を変えたときに、呼び出し側を直す(担当者の変更を優先する。2026/11/27) |

## 6. 作業ログ(新しい順に追記。書き換えない)

| 日付 | PC | 内容 | コミット |
|---|---|---|---|
| 2026/11/27 | 開発用 `13600K_4070Ti` | あなたの指示で、段 1 の実装の順を「2. 決定事項」に記録し、順の 0 を行った: このプロジェクトの Unity が停止していることを確認して、`HDRenderPipelineGlobalSettings.asset` と `Wire.mat` をコミット済みの内容へ戻した(戻す前の内容は、この PC の一時フォルダに控えた)。docs をコミットしてプッシュする。コード・アセットの内容の変更はなし | この行を追加したコミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | あなたの回答(既存の記録を使う)を「2. 決定事項」に記録した。実装の順の案を作った。この PC で、このプロジェクトの Unity は閉じている(ロックファイルなし)。実装の順は未決。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | あなたの指示で、`PerfRecords/Ultra9_5060Ti/perf` を `lap_report.py` で集計した(読み取りのみ。`実測`)。`base` は 5 回で、`private` の増え方の中央値 908 MB/周(813〜976)、走行中 FPS の最終周の中央値 73.5。`nodlss` は 2 回で 13・17、`maponly` は 2 回で 374・380。10/27 の追記で `PerfRecords` に未コピーとした 10/23 の 2 本は、現在はある。記録の `meta.json` にコミットの情報はなく、ビルドの版は未確認。2026/10/23 より後の `ProjectSettings` の変更は `EditorBuildSettings.asset` だけで、11/10 の再保存に、有効なプラットフォーム別の上書きの追加はない(`実測`)。基準の決定はまだ。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | あなたの回答(プッシュする)で、`main`(`97c649f`)とタグ `before-stage1` をプッシュし、リモートが同じコミットを指すことを確認した(`実測`)。基準の計測の前提: 展示用 PC の 2560×1440 の周回記録は 2026/10/20〜10/23 で、そのあとに `Assets`・`ProjectSettings` の変更がある(2026/10/27、11/9、11/10、11/26 のコミット。`実測`)。計測の条件は未決。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | あなたの指示で、docs の 4 ファイル(段 1 の仕様と着手の手順の決定、K-7〜K-17 の照合、復元の手順、段 0 の完了、`Library` の作り直し)をコミットする。このコミットにタグ `before-stage1` を付ける。プッシュは確認後。Unity が書き換えた HDRP のグローバル設定は含めない。コード・アセットの変更はなし | この行を追加したコミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 0 を完了にした(あなたの回答「完了にする」)。完了の条件の ① コンパイル ③ 通し再生は同日に確認、② 段 0 で変えたシーン・Prefab はない、④ docs は 2026/11/14〜15 に更新、⑤ コミットは `b8f808b`。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 0 の Editor での通し再生(あなたの回答: 問題なく終わった)。`Logs/Editor.log` で、`Load` → `Splash` → `Opening` → `Menu` → `Intro` → `Racing` → `Result` → `Load` → `Splash` → `Opening`(次の周)の遷移を確認し、例外はない(`実測`)。残るのは、エラー 5 種(`MultiScreenOutput` と `GameFlowRunner` の未配置、ADB 端末なし 2 件、ランキング UDP の配送失敗)と、Missing Script の警告 1 件。6 件とも、`PerfRecords` の 2026/10/19〜10/27 の `Player.log`(29 本中 11〜26 本)にも出ている(`実測`)。Missing Script は、車両の本体の `SceneCameraFollowSetter`(全行コメントでクラスがない。`コード`)とみられる(`推定`)。段 0 の完了の判定は、確認待ち | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | `Library` の作り直し後に確認した(`実測`。`Logs/Editor.log`): パッケージ 75 個に欠けはなく、ShaderGraph は 4,941 ファイル。`error CS` は 0 件。`UAC0009` は `AppLog.cs` に出ず、`MultiScreenOutput.cs`・`WindowsMonitorInfo.cs`・FMOD の分が残る。Missing Script の警告はない。通し再生は未実施。Unity が `HDRPDefaultResources/HDRenderPipelineGlobalSettings.asset` の `m_RuntimeSettings` の一覧を空にした(未コミット。過去のコミット `8275310` は、ビルド後の状態を反映したもの) | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | あなたの回答(`Library` ごと作り直す)を受け、このプロジェクトの Unity が停止していることを確認して、`Library`(46,364 ファイル、約 8.2 GB。Git の管理外)を `D:\AimRacing\AimRacing2026_Dev_Library_20261127` へ移した。削除はしていない。移動の前後で、全ファイルの SHA-256 の一覧が一致した(`実測`)。エディタのビルド設定(`EditorUserBuildSettings.asset` など)も移したので、作り直し後は初期値になるとみられる。作り直しと段 0 の確認は未実施 | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | キャッシュの削除後に Unity を開き直したが、`com.unity.shadergraph` は展開されず、`com.unity.visualeffectgraph` が ShaderGraph を参照できないコンパイルエラーになった。`Logs/Editor.log` に `Restoring resolved packages state from cache` があり、保存済みの解決結果が使い回されたとみられる(`推定`)。残るパッケージ 74 個に欠けはない(`実測`)。Git の管理下のファイルの変更は、docs だけ。段 0 の確認は未実施 | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | あなたの回答(閉じたので削除する)を受け、このプロジェクトの Unity が停止していること、ロックファイルがないこと、対象がリンクでないことを確認して、`Library/PackageCache/com.unity.shadergraph@58bcb150677d`(2,504 ファイル。Git の管理外)を削除した(`実測`)。展開し直しと、段 0 の確認は未実施。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 0 の Editor での確認は、コンパイルエラーで再生できなかった。ログの `error CS` は、すべて `Library/PackageCache/com.unity.shadergraph@58bcb150677d` の中。Editor に同梱の同じ版(17.6.0)の 4,941 ファイルのうち、2,437 がキャッシュにない(`Editor/Serialization`、`Editor/ShaderGUI`、`GraphTemplates` ほか)。パッケージ 75 個で欠けが見つかったのは、この 1 個(`実測`)。欠けた原因は未確認(フォルダの作成は 2026/11/20 11:17、最終変更は同日 14:04)。Git の管理下のファイルを Unity が書き換えた跡はない。段 0 の確認条件は、どれも未判定。修復は未実施 | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 1 の着手の ② の回答(段 0 の確認は着手前)を「2. 決定事項」に記録し、通し再生の手順(`Load` から再生し、`U` の自動周回)を `DebugKey.md` で確認した(`文書`)。段 0 の確認は、まだ。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 1 の着手の ① の回答(Editor スクリプト)を「2. 決定事項」に記録した。段 0 のコミット(`b8f808b`)のあとに、`Assets`・`ProjectSettings`・`Packages` の変更はない(`コード`)。② の決定はまだ。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 1 の 11 件目の回答(`MultiMonitorOutput`)を「2. 決定事項」に記録した。着手の手順の確認で、この PC に Unity 6000.6.5f1 があり、シーンの保存形式はテキストであることを確認した(`コード`)。手順の決定はまだ。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 1 の 10 件目の回答(表示用カメラは描画を省く)を「2. 決定事項」に記録した。11 件目の前提を確認した: `MultiScreenOutput` の名前を使うのは、`Manager.unity` とカメラの 2 スクリプト(と docs)で、`MultiMonitorOutput` という型はない(`コード`)。11 件目の決定はまだ。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 1 の 9 件目の回答(部品は 3 つ)を「2. 決定事項」に記録した。10 件目の前提を調べ、`Temp_RebuildDesign.md` の K-17 に記録した(`コード`と`推定`。Editor・ビルドでは未確認)。10 件目の決定はまだ。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 1 の 8 件目の回答(`MultiScreenSourceCamera` を廃止して直接持つ)を「2. 決定事項」に記録した。9 件目の前提として、案の 3 つのクラス名が `Assets` とパッケージにないことを確認した(`コード`)。9 件目の決定はまだ。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 1 の 7 件目の回答(`SwitchingCamera` は自分のシーンに絞る)を「2. 決定事項」に記録した。8 件目の前提として、`MultiScreenOutput`・`MultiScreenSourceCamera`・`ResultState.EnsureDisplayCamera` を読んだ(`コード`)。8 件目の決定はまだ。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 1 の 6 件目の帯の値(書き換えは 9 台)を「2. 決定事項」に記録した。7 件目の前提を確認した: `SwitchingCamera` を呼ぶ他のコード・シーンはなく、遷移は次のシーンを読み込んでから前のシーンを破棄する(`コード`)。7 件目の決定はまだ。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 1 の 6 件目の回答(シーンごとに帯を分ける)を「2. 決定事項」に記録した。仮想カメラ 36 台の優先度を調べ、0 より大きいのは 9 台と分かった(案の提示では 36 台の変更が要ると書いた。訂正)。`Temp_RebuildDesign.md` の K-16 に記録した(`コード`。Editor では未確認)。帯の値の決定はまだ。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 1 の 5 件目の ④ の回答(`MainCamera` タグを付ける)を「2. 決定事項」に記録した。6 件目の前提を調べ、`Temp_RebuildDesign.md` の K-15 に記録した(`コード`。Editor では未確認)。6 件目の決定はまだ。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 1 の 5 件目の ③ の回答(シーンをまたぐブレンドをしない)を「2. 決定事項」に記録した。④ の前提を調べ、`Temp_RebuildDesign.md` の K-14 に記録した(`コード`。Editor では未確認)。④ の決定はまだ。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 1 の 5 件目の ② の回答(3 シーンに仮想カメラを置く)を「2. 決定事項」に記録した。③ の前提を調べ、`Temp_RebuildDesign.md` の K-13 に記録した(`コード`。Editor では未確認)。③ の決定はまだ。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 1 の 5 件目の ① の回答(部品が自分で適用)を「2. 決定事項」に記録した。② の前提を調べ、`Temp_RebuildDesign.md` の K-12 に記録した(`コード`。Editor では未確認)。② の決定はまだ。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 1 の 4 件目の回答(9 個をカメラと一緒に削除)を「2. 決定事項」に記録した。5 件目を調べた: 6 シーンのカメラ、`HDAdditionalCameraData`、Brain の違う値を読み、`Temp_RebuildDesign.md` の K-11 と C-7 に記録した(`コード`。Editor では未確認。仮想カメラのレンズは未取得)。5 件目の決定はまだ。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | `SwitchingCamera` の移し先(`CameraSwitcher`)を「2. 決定事項」に記録した。段 1 の 4 件目を調べた: `Opening` のカメラの子 9 個はすべて無効で、参照がない(`コード`。Editor では未確認)。結果は `Temp_RebuildDesign.md` の K-10 と、`Temp_RebuildTargets.md` の「3」に追記した。4 件目の決定はまだ。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 1 の 3 件目の ② の回答(`SwitchingCamera` を移して `MainCamera` を削除)を「2. 決定事項」に記録した。移し先を調べた: `###Vehicle###` は車両の本体(Rigidbody、`VehicleController` ほか)で、仮想カメラ `POV`・`Bonnet`・`Bumper` はその子。本体にも `DebugInputVehicles` が 1 個ある(無効。`m_wheelController` の設定あり)ので、残る。`SceneCameraFollowSetter` は全行コメント(`コード`。Editor では未確認)。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 1 の 3 件目の ① の回答(2 つの受け手を常駐カメラに付ける)を「2. 決定事項」に記録した。② の前提を確認した: `Map` の Brain は `BlendUpdateMethod` が `LateUpdate` で、`SceneViewCamera` が `Update` で動かした位置は上書きされる。`SwitchingCamera` の一覧は仮想カメラ 3 個、`m_horizonLevelSpeed` は 18(`コード`。Editor では未確認)。② の決定はまだ。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 1 の 3 件目を調べた(音の受け手と、`Map` のカメラの部品)。結果は `Temp_RebuildDesign.md` の「7」の K-7〜K-9 に追記した。K-9 は、K-6 の曲間挿入の記述の訂正(`コード`)。仕様の決定はまだ。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 1 の 2 件目を調べた。Brain に結び付く Timeline は 4 本(各 1 トラック)で、`PlayableDirector` は `Opening` 1、`Map` 1、`Menu`(`CinemaCamera.prefab`)5(結び付けの上書きは 7 件)(`コード`)。回答を受け、読み込み直後に常駐の Brain を自動で割り当てると記録した。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 段 1 の 1 件目を調べた。段 1 で関係する他メンバーのもの(`SwitchingCamera`、`SceneViewCamera`、`TransformLogData`、`DebugInputVehicles`、`EdgeSpectrumBars`、`Opening` のカメラの子の Prefab)は、シーンの変更と自作側の対応で、スクリプトと Prefab を変えずに済む見込み(`推定`。案)。作成者の記載があるのは `TransformLogData`・`CarLoadTransform`(土田修平)と、`DebugInputVehicles` のコメントだけ(`コード`)。回答を受け、すべてのファイルを変更可(復元できるようにし、担当者の変更を優先)と記録して、「担当者へ確認」の記述を直した。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 描画系のスクリプト、Volume Profile ほかを照合し(`Temp_RebuildTargets.md` の「3」)、一覧の漏れを「2」に足した。追加の作業範囲は一覧のすべてと決めた(「2. 決定事項」)。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 再構築の方針(①〜⑤)を確定し、「2. 決定事項」に記録した。照合で分かったことを `Temp_RebuildDesign.md` の「7」に追記した。目標の変更は `Perf.md` の PDCA にも追記した。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 下の行の照合の訂正: `PerfAutoLapRunner` の変更は、`base` の周回計測には要らない(DLSS の引数がなければ、カメラに触れない。`コード`: `OnFlowBegin`、`ApplyToggles`)。要るのは、`maponly`・`unloadoff` など、シーンのカメラを止める条件を使うとき。方針の決定(検証の時期、PC、解像度ほか)は「2. 決定事項」に記録した | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 「展示の予定はない」との回答を「2. 決定事項」に記録した。展示を根拠にしていた項目(解像度と計測の基準の PC、優先順位、目標 G1・G2)の扱いは未決。コード・アセットの変更はなし | 未コミット |
| 2026/11/27 | 開発用 `13600K_4070Ti` | 再構築の問題点を、現行コード(`b8f808b`)とシーンの YAML で照合した(`コード`。Editor では未確認)。設計になかった依存: ① `Opening`・`Menu`(`CinemaCamera.prefab`)・`Map` の Timeline が、各シーンのカメラの `CinemachineBrain` を参照する ② 6 シーン(`Load`・`Splash`・`Opening`・`Menu`・`Map`・`Result`)の `AudioListener` はカメラにあり、`Map` は FMOD の `StudioListener` もある ③ `Map` のカメラに `SwitchingCamera`・`SceneViewCamera`・`TransformLogData`・`DebugInputVehicles`(無効)が載っている ④ `Opening` のカメラに子が 9 個(LineRenderer の Prefab 7、`EdgeSpectrumBars` 2) ⑤ Brain の既定ブレンドが違う(`Menu` は EaseInOut 1.25 秒、`Opening`・`Map` は Cut)。段 1 は、`OpeningState`(`Camera.main` の無効化)・`ResultState`(表示用カメラの作成)・`PerfAutoLapRunner`(シーン名の DLSS の条件)も変えないと完結しない。カメラの設定は、独自のフレーム設定が全台で無効。描画パイプラインを HDRP のままと決めた(「2. 決定事項」)。コード・アセットの変更はなし | 未コミット |
| 2026/11/26 | 開発用 `5600X_3060Ti` | 11/14〜11/15 の未コミットの変更(`SingletonMonoBehaviour.cs`、`AppLog.cs`、docs 4 本)を、コミットしてプッシュする。段 0 の 2 ファイルは、Unity Editor での確認が未なので「作業中」のまま。未追跡の `Readme.txt` と `Tools/Portfolio/PortfolioRepositoryTemplate.md` は含めない | この行を追加したコミット |
| 2026/11/15 | 開発用 `5600X_3060Ti` | `AppLog` の仕様 4 点を決め(「2. 決定事項」)、`AppLog.cs` を変えた。変更は、`Log` の条件記号を `DEVELOPMENT_BUILD` から `UNITY_INCLUDE_INSTRUMENTATION` に変えたこと、記号の `k_` の定数 2 つの追加、ヘッダの最終更新日だけ。名前・署名・`LogWarning`・`LogError` は現行のまま。Unity 同梱の Roslyn で、`SingletonMonoBehaviour.cs` と一緒に、警告をエラー扱いにしてコンパイルが通ることを確認した。呼び出し側を別にコンパイルし、`Log` の呼び出しが、記号なしと `DEVELOPMENT_BUILD` だけでは除去され、`UNITY_EDITOR` と `UNITY_INCLUDE_INSTRUMENTATION` では残ることを確認した(`実測`)。`docs/CommonFoundation.md`・`Temp_RebuildDesign.md` の 3.6・6 章・`PerfFindings.md` の E-2 を更新した。未確認: Development Build で `Log` が出ること、UAC0009 が消えたこと(Unity Editor)。`MultiScreenOutput`・`WindowsMonitorInfo` の `[Conditional]` は未変更(段 1)。未コミット | 未コミット |
| 2026/11/15 | 開発用 `5600X_3060Ti` | `AppLog` の調査: `[Conditional("DEVELOPMENT_BUILD")]` の置き換え先は `UNITY_INCLUDE_INSTRUMENTATION`(Unity 公式の 6.6 移行ガイド。`文書`)、素の `Debug.Log` を使う `Perf*`・`AutoDemoDriver` の 22 か所がリリースの `Player.log` に出る(`lap_report.py --log` が読む)ことを確認した(`コード`)。仕様の決定は、まだ。コード・アセットの変更はなし。未コミット | 未コミット |
| 2026/11/14 | 開発用 `5600X_3060Ti` | 「再構築・再作成が終わったら、`Manager`・`OnDestroy`・シングルトンの配置オブジェクトの整理を行う」との連絡を受け、「2. 決定事項」・手順のフェーズ 3・「4. 現在位置」の未決に記録した。再構築・再作成の間は、設計で決めた変更以外で、既存の配置と `OnDestroy` を動かさない方針にした(案)。`Temp_RebuildDesign.md` の 3.6 にも追記した。コード・アセットの変更はなし。未コミット | 未コミット |
| 2026/11/14 | 開発用 `5600X_3060Ti` | `SingletonMonoBehaviour` の仕様 4 点を決め(「2. 決定事項」)、`SingletonMonoBehaviour.cs` を変えた。変更は `HasInstance`(`public static bool`。未配置・破棄済みは、エラーなしで `false`)の追加と、ヘッダの最終更新日だけ。名前・署名・`Instance` の未配置エラー・`Destroy(this)` は現行のまま。Unity 同梱の Roslyn で `AppLog.cs` と一緒にコンパイルし、エラー・警告 0(`UNITY_EDITOR` 定義。Unity Editor でのコンパイルではない)。`docs/CommonFoundation.md` と `Temp_RebuildDesign.md` の 3.6・6 章を更新した。未確認: Editor での通し再生、Missing Script(アセットの変更はなく、自作の存在確認の置き換えもまだ)。未コミット | 未コミット |
| 2026/11/14 | 開発用 `5600X_3060Ti` | `Manager.unity`・`DontDestroyOnLoad`・`SingletonMonoBehaviour` の役割の違い(寿命、一意性とアクセス、Manager より先に作るもの)を整理し、「3 つとも使い続け、それぞれに適したオブジェクトを置くよう調整する」と決まった(「2. 決定事項」)。置く基準(案)と現状の置き場を、設計の 3.6 に記録した。調整が要りそうな点: `SoundManager`・`TcpServer` は Manager に置いたうえで `DontDestroyOnLoad` も呼ぶ、`HandleManager` は Map だけ、`DebugDevice` は未配置(いずれも他メンバーのファイル)。`SingletonMonoBehaviour` の 4 点(`HasInstance`、未配置エラー、重複の扱い、`static` の接頭辞)は未回答。コード・アセットの変更はなし。未コミット | 未コミット |
| 2026/11/14 | 開発用 `5600X_3060Ti` | 3.6(名前と API の方針)を、現行コード(`316db9f`)と照合した。外から使われる名前を数え(`GameFlowRunner` の 5 つは他メンバーの 7 本、`GameStateId` は 8 本、`AutoDemoDriver` は `DebugKey` だけ)、案になかった依存を見つけた(`TrackDriveSession` が `MenuState.m_isEntryTransmissionActive` をリフレクションで読む。`MenuInputValidation`・`AimRacingPlayModeGuard` が State の型名を使う。`PlayerInput` がメソッド名を文字列で保存)。名前の維持 3 点を決めた(「2. 決定事項」)。`Temp_RebuildDesign.md` の 3.6・6 章と、この進捗を更新した。コード・アセットの変更はなし。未コミット | 未コミット |
| 2026/11/13 | 開発用 `13600K_4070Ti` | 段 0 の 2 ファイル(`SingletonMonoBehaviour.cs`、`AppLog.cs`)を、仕様を決めずに書き直した(コンパイルは通った)が、「勝手に行わず一つずつ確認や仕様を決めながら進めたい」との指示で、未コミットの変更(コードと docs の 5 ファイル)をすべて `7d93c62` の状態へ復元した。コード・アセットは変更前のまま。3.6 は案に戻った。進め方を「2. 決定事項」に記録した。未コミット | 未コミット |
| 2026/11/13 | 開発用 `13600K_4070Ti` | 設計の未決 7 件を案どおりに決めた(「2. 決定事項」)。`Temp_RebuildDesign.md` の 6 章・状態・各行を更新した。G1 の目標値は、1 周目の最大 VRAM 約 9.5 GB から総量の 90%(仮)までの約 4,950 MB を 150 プレイで割った約 33 MB/周以下(`推定`)。未決は 2 件(他メンバーの担当者、範囲の端・ポートフォリオ)。コード・アセットの変更はなし | 未コミット |
| 2026/11/13 | 開発用 `13600K_4070Ti` | `Temp_RebuildDesign.md` の下書きを作成した(目標、カメラ構成、遷移・State、画面出力、突入演出の廃止、名前と API の方針、計測との関係、移行計画、リスク、未決)。作成の途中で、**DLSS が動くのは動的解像度が有効な `Opening`・`Menu`・`Map` の 3 台だけ**(`Load`・`Splash`・`Result` は無効。`コード`)と分かり、`PerfFindings.md` の 2026/11/13 の追記の「1 周に約 16〜18 回の作成」を直した(約 6〜8 回、`推定`)。常時オンにすると `Load`・`Splash`・`Result` も DLSS を通るので、見た目と負荷を段 1 で確認する(設計の C-3)。`CLAUDE.md` の参照も更新した。コード・アセットの変更はなし | 未コミット |
| 2026/11/13 | 開発用 `13600K_4070Ti` | カメラ構成を (1)(常駐 1 台 + DLSS をシーン別に切り替え可能)、遷移の骨格を (1)(踏襲して整理)で決めた。「2. 決定事項」に記録し、「4. 現在位置」と次の一手を更新した。次は `Temp_RebuildDesign.md`。コード・アセットの変更はなし | 未コミット |
| 2026/11/13 | 開発用 `13600K_4070Ti` | 切り分けの実験(E1・E3)は取らないと決めた。突入演出は「一度廃止」と回答があったので、決定事項に記録し、段 4 の 3 ファイルを `保留` にした(解釈: 作り直さず、`RacingState` の参照と `Map.unity` の設定も外す。違えば直す)。カメラ構成と遷移の骨格は、回答が質問の形(カメラ: ステージ・シーンを追加するときの推奨、遷移: 最も軽量で高速な方法)だったので、未決のまま。コード・アセットの変更はなし | 未コミット |
| 2026/11/13 | 開発用 `13600K_4070Ti` | 優先順位 ② の A-4 を調べた。HDRP 17.6.0 の DLSS の解放コード、`PerfAutoLapRunner` の止める処理、HDRP アセットの設定、Unity・NVIDIA の公開情報を読んだ。結果は `PerfFindings.md` の追記(2026/11/13)。原因は未特定。新しく分かったのは、`unloadoff` の条件はコードの上では満たされていたこと、DLSS のコンテキストは 1 台につき 2 回作られるとみられること。切り分けの実験(E1〜E3)は未実施。コード・アセットの変更はなし | 未コミット |
| 2026/11/13 | 開発用 `13600K_4070Ti` | 優先順位を決めた(「2. 決定事項」)。根拠は、`PerfFindings.md` の課題の一覧と `CurrentStateAnalysis.md` の横断的な傾向。最優先は A-1(カメラ構成)。(3)(`maponly`)でも、1440p で VRAM が 90% に達するのは約 14 プレイ(外挿)で、1 日 140〜160 プレイには足りない。カメラ構成、遷移の骨格、突入演出の既定は、まだ決めていない。コード・アセットの変更はなし(この進捗の更新のみ) | 未コミット |
| 2026/11/12 | 開発用 `13600K_4070Ti` | フェーズ 1(控え)を作成した(`Temp_RebuildSnapshot.md`): 自作 14 種類の配線と Inspector の値、`PlayerInput`・UnityEvent の配線、呼び出し側、カメラ・Volume の置き方、Build Settings の順。`Map.unity` の `m_enterEffectPattern` が `BlurFocus` であること、`garage!move.asset` が使われていることが分かった。`Temp_RebuildTargets.md` の V-6 の行を直した。コード・アセットの変更はなし | 控えを追加したコミット(`git log -1 -- docs/Temp_RebuildSnapshot.md`) |
| 2026/11/12 | 開発用 `13600K_4070Ti` | 方針を決めた(全面刷新、API も変える、確認の方法、書式、計測の形式、進める順)。カメラ構成と遷移の骨格は検討中。`AppLog` の条件コンパイルを調べた(`DEVELOPMENT_BUILD` は 6.6 で非推奨)。コード・アセットの変更はなし | 控えを追加したコミット(`git log -1 -- docs/Temp_RebuildSnapshot.md`) |
| 2026/11/12 | 開発用 `13600K_4070Ti`(`D:\AimRacing\AimRacing2026_Dev`) | 範囲を決め、`Temp_RebuildTargets.md` と、この進捗表を作成した。コード・アセットの変更はなし。この PC では Unity Editor が動いていた(プロジェクトを開いているかは未確認)。未追跡の `Templates/` は、この PC だけにある | `bb7f39f` |

## 7. 更新のルール

- 状態を変えたら、「更新」の欄に日付と PC(`13600K_4070Ti` など、`CLAUDE.md` の PC の表のフォルダ名)を書く。
- 自作スクリプトを作り直したら、先頭のヘッダの最終更新日を直す(`CLAUDE.md`)。
- 作業ログは追記だけにする。決定が変わったら、「2. 決定事項」に行を足す(古い行は消さない)。
- 終わったら、`CLAUDE.md` の「進行中の作業」の節と、`docs/Temp_Rebuild*.md` の 4 つ(進捗、対象、控え、設計)を削除する。

## 8. 復元と、担当者の変更の優先(2026/11/27 に決定)

すべてのファイルは変更してよい。条件は、いつでも復元できることと、担当者が変更を加えた場合は、担当者の変更を優先すること(「2. 決定事項」)。

### 復元

1. 各段に入る前の状態に、Git のタグを付けて、プッシュする(段 1 は `before-stage1`)。プッシュの前に、あなたへ確認する。
2. 他メンバーのファイルの変更は、自作の変更とは別のコミットにする。
3. 変えた他メンバーのファイル(パス、内容、コミット)の一覧を、再構築の後も残る docs に記録する(ファイル名は、最初の変更のときに決める)。
4. 戻すときは、タグを指定して `git restore` で戻す。シーンは、関係するスクリプトと `.meta` も一緒に戻す。全面刷新で `.meta` が新しくなるので、シーンだけを戻すと参照が切れる可能性がある(`推定`)。確実に戻せるのは、段の単位。

### 担当者の変更の優先

| 場面 | 扱い |
|---|---|
| 変更の前 | `git pull` して、対象のファイルに、ほかの人の変更がないかを確認する |
| 担当者の変更がある | 担当者の版を土台にして、こちらの変更を載せる |
| 同じ箇所がぶつかる | 担当者の版を残し、こちらの変更は取り下げて相談する |
| シーンと Prefab | 手でマージせず、担当者の版を採ってから、こちらの変更をやり直す |

Git を通さずに受け取った変更(Zip など)は検知できないので、受け取ったら知らせる。
