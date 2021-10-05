# <a name="basic">基本ナビゲーションフロー</a>
- 曲がり角ごとの直線に分解する。（一本道の曲がったルートも対応。ルートの引き方が重要）
- アナウンス：for リンク in ルート
    - **アナウンス1**. リンクの距離、次のリンクを進むためのアクション（曲がる、乗る）をアナウンス
    - while そろそろ
        - **アナウンス2-1** 一定間隔で残り距離をアナウンス
        - **アナウンス2-2** POIに近づいたらアナウンス
    - **アナウンス3**. そろそろですをアナウンス（リンクの終端に近づいた）
    - **アナウンス4**. 次のリンクを進むためのアクション（曲がる、乗る）をアナウンス（リンクの終端に到達）
- が基本構造
- エレベータに乗る・降りる時は少し特殊な処理
	- エレベータの近くの手前で曲がっていても、曲がるはアナウンスしないとか
	- 乗って、出口に向いたらエレベーターのボタンを読み上げるとか
	- 降りて左右に進む場合は降りたら左右にとか
- 例外処理的なのが
	- ルートから逸れた
	- 反対方向に進んで居る
	- 進むべき方向から方向がずれた



# ナビ実装詳細（NavNavigator.mm）
## <a name="index">もくじ</a>
項目|説明
---|---
[ナビ Delegate](#NavNavigatorDelegate)|NavNavigatorからイベントを発行して、Delegateで処理するようにしたかった<br>Eventのパラメーターが複雑になっているので、整理したい
[NavNavigator](#NavNavigator) |ナビゲーションのコアロジック
[ナビ 状態遷移](#NavigationState)|ナビゲーション中の状態遷移
[NavLinkInfo](#NavLinkInfo)|ナビゲーションを処理する単位（リンク）を管理する
[NavNavigatorConstants](#NavNavigatorConstants)|ナビゲーション用の定数
[NavPOI](#NavPOI)|ナビゲーションで利用するPOI形式、MapServiceで登録するPOI（HLPPOI）とは別
[ローカル通知](#notification)|NSNotificationを使った通知


LI = [NavLinkInfo](#NavLinkInfo), C = [NavNavigatorConstants](#NavNavigatorConstants), D = [NavNavigatorDelegate](#NavNavigatorDelegate), HL = [HLPLocation](navcog-data#HLPLocation)


## <a name="NavNavigatorDelegate">ナビDelegate（NavNavigatorDelegate）</a> [▲](#index)
- NavNavigatorがルートと位置から状態を判断してメソッドを呼び出す。
- NavCogの実装ではBlindViewControllerがDelegateを実装し、NavCommander、NavPreviewerに伝搬させている。最初の4つの関数ではUIの処理をしたり、ルートのリクエストを再度出したりする。
- NavCommanderは呼び出しに対応したアナウンス・音を生成する
- NavPreviewerはプレビューモードの時に指示にしたがって、ダミーの現在位置を前に進めたり、向きを変えたり、フロアを変えたりする。
- NavCogToolの実装ではmain.mmがDelegateを実装し、NavCommander、NavPreviewerに伝搬させている。
- UIKitに依存しないようにNavCommanderはNavCommanderDelegateインタフェースでUIKit依存しているコード（話す、音を出すなど）を分離している。

メソッド|説明
---|---
`- (void)couldNotStartNavigation:(NSDictionary*)properties; `|ナビが開始できなかった
`- (void)didNavigationStarted:(NSDictionary*)properties; `|ナビが開始された
`- (void)didNavigationFinished:(NSDictionary*)properties; `|ナビが終了した
`- (void)reroute:(NSDictionary*)properties; `|リルート
`- (void)userNeedsToChangeHeading:(NSDictionary*)properties; `|向きを変える必要がある。ナビ開始時。歩きながら違う方向を向いてしまった
`- (void)userAdjustedHeading:(NSDictionary*)properties; `|向きを修正した
`- (void)remainingDistanceToTarget:(NSDictionary*)properties; `|案内しているリンクの終端までの距離
`- (void)userIsApproachingToTarget:(NSDictionary*)properties; `|案内しているリンクの終端に近づいた
`- (void)userNeedsToTakeAction:(NSDictionary*)properties; `|曲がる・エレベータ／エスカレータに乗るなどのアクションを取る必要がある
`- (void)userNeedsToWalk:(NSDictionary*)properties; `|歩く必要がある
`- (void)userGetsOnElevator:(NSDictionary*)properties; `|エレベーターに乗った
`- (void)userMaybeGoingBackward:(NSDictionary*)properties; `|反対向きに歩いている
`- (void)userMaybeOffRoute:(NSDictionary*)properties; `|使われていない（道からそれた）
`- (void)userMayGetBackOnRoute:(NSDictionary*)properties; `|使われていない
`- (void)userShouldAdjustBearing:(NSDictionary*)properties; `|使われていない、userNeedsToChangeHeadingが使われて居る
`- (void)userIsApproachingToPOI:(NSDictionary*)properties; `|POIに近づいた
`- (void)userIsLeavingFromPOI:(NSDictionary*)properties; `|POIから離れた
`- (NSString*)summaryString:(NSDictionary*)properties; `|今後の案内分のリストを返す
`- (void)currentStatus:(NSDictionary*)properties; `|現在位置・向きにおける状態を返す
`- (void)requiresHeadingCalibration:(NSDictionary*)properties; `|向きの補正が必要
`- (void)playHeadingAdjusted:(int)level; `|向きが補正された



## <a name="NavNavigator">NavNavigator L.821 </a> [▲](#index)
- init L.850
	- [通知](#notification)受け取り登録
	- navigationQueue: ナビゲーション用スレッドキュー
- ルート変更の[通知](#notification)（`ROUTE_CHANGED_NOTIFICATION`）を受けたら 
	- GeoJSONのルート情報（HLPLink/HLPNode/HLPPOI/HLPEntrance）をNavLinkInfo/NavPOIに変換する
		- GeoJSONには[開始ノード、リンク、リンク、...、終了ノード]というリストになっている。
		- linkInfosに格納
- `- (void)routeChanged:(NSNotification*)note` L.902
	1. ルートがない、ルートの長さが0の場合は[D](#NavNavigatorDelegate).couldNotStartNavigation L.908
	- waitingStartUntilを設定（ナビ開始を1秒遅らせる） L.921
	- collectLinks L.927
		- ルートから1-hopで行けるリンクを取り出す。ルートからはずれた時にリルートせずに戻れるようにするための仕組み。1-hopのリンクが短い場合に動作しないので、直線のリンクは繋げるとかしたい。リルートすれば良いと考えれば、無くしても良い
	- combineLinks L.969
		- 最初のリンクが[C](#NavNavigatorConstants).`IGNORE_FIRST_LINK_LENGTH_THRESHOLD`より短い場合は結合しない
		- 最後のリンクが[C](#NavNavigatorConstants).`IGNORE_LAST_LINK_LENGTH_THRESHOLD`より短い場合は結合しない
		- 隣合うリンクをひとつにまとめるか判断
			- 基本的にはまっすぐで階が同じなら結合
			- エレベータノードに5m以上直進して進入する場合は、エレベータノードが区切れ
			- エレベータノードが直進した後、左右にある場合（5m以内）はエレベータノードの手前が区切れ
			- 参照
				- `+ (BOOL)link:(HLPLink *)link1 shouldBeCombinedWithLink:(HLPLink *)link2`
				- `+ (BOOL)link:(HLPLink *)link1 canBeCombinedWithLink:(HLPLink *)link2`
	- removeCrank L.1014
		- 少しだけ曲がって、またまっすぐ進むような場合は、まっすぐにしてしまう
		- 少し＝前後のリンクの幅の和/2*[C](#NavNavigatorConstants).`CRANK_REMOVE_SAFE_RATE`より短い
	- shortenLinkBeforeElevator L.1060
		- エレベーターに直進して進入する場合はリンクを少し短くする（カゴ分）
			- ひとつ手前を区切れにすれば良いのだが、まっすぐを結合する方が先に適用されるので…
	- 最初のリンクが[C](#NavNavigatorConstants).`IGNORE_FIRST_LINK_LENGTH_THRESHOLD`より短くて、階段・エスカレーター・エレベーターでなければ最初のリンクは2、そうでなければ1。L.1108
	- リンクに対応する[HLPPOI](hlpgeojson#HLPPOI)を集める L.1123
		- combineLinksで複数のLinkが一つにまとまっている（[HLPCombinedLink](hlpgeojson#HLPCombinedLink))
	- [D](#NavNavigatorDelegate).didActiveStatusChanged　を呼び出し L.1144
	- 例外処理：最初のリンクまでの距離が[C](#NavNavigatorConstants).`OFF_ROUTE_THRESHOLD`より長い場合は、最初のリンクまでのダミーリンクを生成する。 L.1152
- `- (void) setTimeout` : utility関数 L.1166
- `- (void) routeCleared` L.1178
	- `ROUTE_CLEARED_NOTIFICATION`[通知](#notification)
	- ナビを止める
- 位置の変更（`NAV_LOCATION_CHANGED_NOTIFICATION`）が[通知](#notification)されたら
- `- (void)_locationChanged:(NSNotification*)note` L.1183
	- 開発者モードの場合は、地図の中心位置を手動で変更した場合にもナビに反映する
- `- (void)locationChanged:(NSNotification*)note` L.1194
	1. 本来のナビゲーションは**15**からはじまる。それまでは前処理、例外処理、エレベータ処理など
	2. 前処理
		- ポーズ状態（_isPaused）の時は何もしない
		- アクティブ状態でない場合（!_isActive）の時で、alertForHeadingAccuracyがTrueの時は方向の特定の状態をアナウンスし、22.5度より小さい状態になったらalertForHeadingAccuracyをFalseに
		- alertForHeadingAccuracyはナビがアクティブでない時に画面をタップして、方向が特定されていない（22.5度より大きい）場合にはalertForHeadingAccuracyをTrueにする
		- 方向が特定されていない：位置推定エンジンの方向の精度がある一定よりも大きい場合。方向の精度は初期状態で180度（全方位ランダム）もしくは、コンパスの方位・精度を使って初期化モードの2つがある。（デモ用パラメーターを参照）
		- timeoutTimerは使われていない（記憶が曖昧）。L.1232
		- `NAV_ROUTE_INDEX_CHANGED_NOTIFICATION`を[通知](#notification)（利用されていない）  L.1239
			- 現在のリンクに関する情報を表示するために作りかけた機能と思われる
		- nextTargetRemainingDistanceは次に読み上げる「残り距離」の距離の値を返す L.1246
		- 現在位置が不定（NaN）の場合は何もしない L.1253
		- ナビがアクティブでなければ何もしない L.1257
		- waitingStartUntil （ルート設定から1秒待つためのコード） L .1261（L.921で設定
		- 歩行速度の計算　L.1265
		- 現在位置から一番近いリンクを探す L.1290-1320
			- 基本的な状態遷移はリンク活性化（hasBeenActivated）、リンク終端に近づいた（hasBeenApproaching）、ターン待ち（hasBeenWaitingAction）の3つだが、途中を飛ばして次のリンクに移動してしまうようなことが起こるので、一番近いリンクを探しておき、必要に応じてターン待ち等の状態を飛ばす。
	3. isFirst: ナビ開始直後の場合 L.1326
		- 目的地までの距離をアナウンス
		- lengthOfRoute L.1330　ルート全長
		- [NavNavigatorDelegate](#NavNavigatorDelegate).didNavigationStartedを呼び出し L.1346
		- ナビ状態遷移S01　L.1356
		- ナビ状態遷移S02　L.1374
	4. 例外処理（スキップ）：リンクの状態をスキップしたかの判定。L.1389
		- 曲がりが甘いまま（状態遷移S04のまま）進むと何もアナウンスされない問題を回避
		- 現在のリンクまでの距離　÷ 　Max（一番近いリンクまでの距離、1メートル）が3以上
			- 折り返しのルートなどで、勝手にナビが次のリンクに移行するのを防ぐため
			- ナビ状態遷移S05
	5. Array index確認　L.1401
		- TODO: すぐreturnして、中身を字下げした方が良い
	6. Array null確認 L.1402-1405
		- TODO: Nullになる原因をチェック
	7. approachingDistance: Approaching、そろそろです。を言う距離 L.1408
		- 基本は[C](#NavNavigatorConstants).`APPROACHING_DISTANCE_THRESHOLD`（6）
			- 歩く速度が1m/sより早い場合は追加
		- リンクが短い時は短くする。[C](#NavNavigatorConstants).`PREVENT_REMAINING_DISTANCE_EVENT_FOR_FIRST_N_METERS`（7）よりリンクが短い場合はそもそも読まれない。
		- エスカレーター、階段の時は遅らせる。（3固定)、TODO: 定数化
	8. approachedDistance: turn left、左に曲がるなどを言う距離 L.1416
		- 基本は[C](#NavNavigatorConstants).`APPROACHED_DISTANCE_THRESHOLD`（2）
			- 歩く速度で調整
			- リンクが短い時は短くする
			- 最低0.6　（ゆっくり歩くと問題が起きるかもしれない。TODO:定数化）
	9. 例外処理（オフルート）　L.1427-1607
		- エレベーターではない場合のみ
		- [C](#NavNavigatorConstants).`OFF_ROUTE_THRESHOLD` (6)よりもリンクから離れている
			- oneHopLinkに迷い込んだ？（使っていない） L.14310-1479
				- [LI](#NavLinkInfo).mayBeOffRouteをYESにする
				- リルートを計算せずに間違いを正せる場合は正すことを目的にしていた
				- 複雑なのでやめた方が良い。
		- [C](#NavNavigatorConstants).`REROUTE_DISTANCE_THRESHOLD`（6)よりもリンクから離れている場合はリルート L.1487-1498
			- 離れた状態が10秒継続したらリルート
				- TODO 定数化（もう少し早くした方がよさそう）
				- リルートすると`ROUTE_CHANGED_NOTIFICATION`が[通知](#notification)される。
			- [LI](#NavLinkInfo).mayBeOffRoute == YESの場合のみなので使われていない L.1501-1560
	10. 例外処理（反対方向）L.1567 - 1607
		- TODO:条件が複雑すぎる…
		- 一番近いリンク上で反対を向いている （[LI](#NavLinkInfo).diffBearingAtSnappedLocationOnLink > [C](#NavNavigatorConstants).`BACK_DETECTION_HEADING_THRESHOLD`（120））
			- OR : 一番近いリンクが現在ナビをしているリンクである
			- OR : 現在ナビをしているリンクから[C](#NavNavigatorConstants).`BACK_DETECTION_THRESHOLD`（5）離れた（スタート地点から反対側に5m進んだことを想定している）
				- OR: 最初に反対向きを検出したところから[C](#NavNavigatorConstants).`BACK_DETECTION_THRESHOLD`以上離れている
				- OR: 一番近いリンクが今ナビしているリンクよりも手前で、リンクの最後から[C](#NavNavigatorConstants).`BACK_DETECTION_THRESHOLD`以上離れている
					- TODO: この条件は微妙か？短いリンクだと発動しない
					- 状態遷移S03
	11. アクション待ち　ナビ状態遷移S04 L.1610
		- return
	12. elevatorLocation L.1629
		- エレベーターの位置を返す
	13. エレベータに居る時 L.1644
		- エレベータの行き先階にいる L.1645
			- エレベーターが目的地 L.1646
				- [D](#NavNavigatorDelegate).didNavigationFinished
			- 状態遷移S06 L1657 - 1680
		- エレベータの行き先階にいない L.1682
			- エレベータの前に到着している状態
			- findElevatorPOI: L.1683
				- エレベータ関連のPOIを探す
			- elevatorPOIが読み上げられていなければ、読み上げ L.1694
				- ボタンの位置など
			- isnan([linkInfo](#NavLinkInfo).link.lastBearingForTarget)  エレベータの行き先が目的地　L.1707
				- equipmentPOIがあったら読み上げる
				- なかったら[D](#NavNavigatorDelegate).remainingDistanceToTargetを呼んでいるが何もされない
					- エレベータの行き先階が目的地ですとか？
					- エレベータの出口を目的地にできないようにするのが正しい気がする
					- TODO: [D](#NavNavigatorDelegate).userGetsOnElevatorの間違いだと思われる
			- エレベータの行き先階が目的地ではない L.1727
				- 状態遷移S07　エレベータに乗りこんだ時のアナウンス L.1730
				- 状態遷移S08　プレビュー用の特殊処理 L.1751
			- エレベータでスタートした場合
				- 状態遷移S09　エレベータに乗る指示 L.1786
			- [デモオプション](setting#demo)`Reset at elevator continuously` (`UD.reset_at_elevator_continuously`)=YES　かつ　lastElevatorResetTimeがNaNでない
				- エレベータ位置に現在地を固定
				- lastElevatorResetTimeはS07で設定し、S06で解除
		- return
	14. L.1813 リンクの長さが[C](#NavNavigatorConstants).`NO_APPROACHING_DISTANCE_THRESHOLD`（7）の場合は「そろそろです」を言わないように
		- [linkInfo](#NavLinkInfo).hasBeenApproaching=YESにしてしまう
	15. L.1817 状態遷移S10　Bearing調整
	16. L.1830 状態遷移S11　反対方向から向き直った
	17. L.1865 状態遷移S12　リンク案内開始
	18. L.1910 残り距離のアナウンス
		- [linkInfo](#NavLinkInfo).nextTargetRemainingDistanceに近づいたら
			- TODO: マージンに（+ [C](#NavNavigatorConstants).`APPROACHED_DISTANCE_THRESHOLD`）を使っているが別の定数にした方が良さそう
			- [D](#NavNavigatorDelegate).remainingDistanceToTarget　（読み上げる）
		- そうでない場合
			- [D](#NavNavigatorDelegate).remainingDistanceToTarget　（読み上げない）ー　プレビュー用（残り距離を更新するため
	19. L.1938 状態遷移S13　リンク終端に近づいた
	20. L. 1956 リンク終端に到達
		- 目的地でない　状態遷移S14
		- 目的地である　状態遷移S15
	21. POIの近くに来たら、POIを読み上げる　L.2015 - 2065
	22. L.2069-2204 状態遷移S16　Bearingが必要か確認

## <a name="NavigationState">ナビ状態遷移</a> [▲](#index)

ID|状態t　および　条件|<span style="white-space:nowrap">　　　　　説明　　　　</a>|状態t+1　および　通知
---|---|---|---
S01|isFirst = YES<BR>[LI](#NavLinkInfo).hasBeenBearing = NO（不要？）<BR>[LI](#NavLinkInfo).hasBeenActivated = NO（不要？）<BR>---<BR>[LI](#NavLinkInfo).diffBearingAtSnappedLocationOnLink > `C.CHANGE_HEADING_THRESHOLD`(<BR>30）|ナビ開始時に進行方向がずれている|[LI](#NavLinkInfo).hasBeenBearing = YES<BR>[LI](#NavLinkInfo).bearingTargetThreshold = `C.CHANGE_HEADING_THRESHOLD`<BR>---<BR>[D](#NavNavigatorDelegate).userNeedsToChangeHeading<BR><BR>
S02|isFirst = YES<BR>---<BR>HL.orientationAccuracy > 22.5<BR>|ナビ開始時に方向の精度が低い|[LI](#NavLinkInfo).hasBeenBearing = YES<BR>[LI](#NavLinkInfo).bearingTargetThreshold = `C.CHANGE_HEADING_THRESHOLD`<BR>---<BR>[D](#NavNavigatorDelegate).requiresHeadingCalibration
comment|TODO:S01とS02が同時に起こることがあるが大丈夫か？<BR>TODO: S02の22.5は定数化すべき|ナビ開始時に方向の精度が低い|0<BR>
S03|[LI](#NavLinkInfo).hasBeenFixBackward=NO<BR>もしくは前回のアナウンスから`C.BACK_ANNOUNCE_MIN_INTERVAL`（10）以上経過している<BR>---<BR>（例外処理：反対方向）<BR><BR><BR>|反対方向に進んでいる|navIndex = minIndex<BR>[LI](#NavLinkInfo).hasBeenFixBackward=YES<BR>[LI](#NavLinkInfo).hasBeenBearing=NO<BR>[LI](#NavLinkInfo).hasBeenActivated=NO<BR>[LI](#NavLinkInfo).hasBeenApproaching=NO<BR>---<BR>[D](#NavNavigatorDelegate).userMaybeGoingBackward
S04|[LI](#NavLinkInfo).hasBeenWaitingAction=YES<BR>---<BR>曲がる方向に向いたら<BR>fabs([LI](#NavLinkInfo).diffNextBearingAtSnappedLocationOnLink) < `C.ADJUST_HEADING_MARGIN`（20）|アクション待ち状態|navIndex++<BR>---<BR>[D](#NavNavigatorDelegate).userAdjustedHeading<BR>
S04EV|[LI](#NavLinkInfo).hasBeenWaitingAction=YES<BR>---<BR>次のリンクがエレベーターもしくは最初のリンクに居て最初のリンクがエレベーター|エレベータの時は待たない|navIndex++<BR>---<BR>`ENABLE_STABILIZE_LOCALIZE`を通知。
S05|状態関係なし<BR>---<BR>（例外処理：スキップ）|状態遷移をスキップして別のリンクに進んでしまった|navIndex = minIndex<BR><BR>
S06|[LI](#NavLinkInfo).link.linkType == `LINK_TYPE_ELEVATOR`<BR>---<BR>fabs([LI](#NavLinkInfo).link.targetHeight - location.floor) < `C.FLOOR_DIFF_THRESHOLD`<BR>到着した（目的地ではない）<BR><BR>|エレベータの目的階に到着した|[LI](#NavLinkInfo). hasBeenWaitingAction=YES<BR>---<BR>[D](#NavNavigatorDelegate).userNeedsToTakeAction<BR>`REQUEST_LOCATION_RESET`通知<BR>`DISABLE_STABILIZE_LOCALIZE`通知<BR>lastElevatorResetTime=NaN
S07|[LI](#NavLinkInfo).link.linkType == `LINK_TYPE_ELEVATOR`<BR>[LI](#NavLinkInfo).hasBeenApproaching=NO<BR>---<BR>fabs([LI](#NavLinkInfo).link.lastBearingForTarget-location.orientation) < 45 &&|エレベーターの出口の方向に向いたら|[LI](#NavLinkInfo).hasBeenApproaching=YES<BR>---<BR>[D](#NavNavigatorDelegate).userGetsOnElevator<BR>lastElevatorResetTime=now
S08|[LI](#NavLinkInfo).link.linkType == `LINK_TYPE_ELEVATOR`<BR>[LI](#NavLinkInfo).hasBeenActivated=NO<BR>---<BR>条件なし|プレビュー時に移動をシミュレーションするため|[LI](#NavLinkInfo).hasBeenActivated=YES<BR>---<BR>少し前に歩かせる（distance）<BR>歩く間待って、方向を変える
S09|[LI](#NavLinkInfo).link.linkType == `LINK_TYPE_ELEVATOR`<BR>navIndex == 1<BR>---<BR>条件なし<BR><BR>TODO: 明らかにバグ（テストされてないケース）エレベータから始まると、いきなりエレベータが目的階に到着した状態になる<BR>|エレベーターから始まったとき。|[LI](#NavLinkInfo). hasBeenWaitingAction=YES<BR>---<BR>[D](#NavNavigatorDelegate).userNeedsToTakeAction<BR><BR><BR><BR>
S10|[LI](#NavLinkInfo).hasBeenBearing=YES<BR>---<BR>向きが合ったら（デモ用オプションbearing_for_demoによって条件が違う）|向きが合っていない|[LI](#NavLinkInfo).hasBeenBearing = NO<BR><BR>
S11|[LI](#NavLinkInfo).hasBeenFixBackward=YES<BR>---<BR>fabs([LI](#NavLinkInfo).diffBearingAtSnappedLocationOnLink) < `C.ADJUST_HEADING_MARGIN`<BR><BR>|反対向きの状態から、元の方向に向き直った|[LI](#NavLinkInfo).hasBeenFixBackward = NO;<BR>[LI](#NavLinkInfo).backDetectedLocation = nil;<BR>---<BR>[D](#NavNavigatorDelegate).userAdjustedHeading<BR>[D](#NavNavigatorDelegate).userNeedsToWalk
S12|[LI](#NavLinkInfo).hasBeenBearing=NO<BR>[LI](#NavLinkInfo).hasBeenActivated=NO<BR>[LI](#NavLinkInfo).distanceToUserLocationFromLink < `C.OFF_ROUTE_THRESHOLD`|リンクの始点にいる想定、歩く指示|[LI](#NavLinkInfo).hasBeenActivated = YES<BR>---<BR>[D](#NavNavigatorDelegate).userNeedsToWalk
S13|[LI](#NavLinkInfo).hasBeenApproaching=NO<BR>---<BR>[LI](#NavLinkInfo).distanceToTargetFromSnappedLocationOnLink < approachingDistance() <BR>fabs([LI](#NavLinkInfo).diffBearingAtSnappedLocationOnLink) < 45|リンクの終端に近づいた|[LI](#NavLinkInfo).hasBeenApproaching = YES<BR>---<BR>[D](#NavNavigatorDelegate).userIsApproachingToTarget<BR>POI読み上げ
S14|[LI](#NavLinkInfo).distanceToTargetFromSnappedLocationOnLink < approachedDistance(linkInfo)<BR>[LI](#NavLinkInfo).isNextDestination == NO<BR>目的地でない|リンクの終端に到達|[LI](#NavLinkInfo).hasBeenWaitingAction = YES<BR>---<BR>[D](#NavNavigatorDelegate).userNeedsToTakeAction
S15|[LI](#NavLinkInfo).distanceToTargetFromSnappedLocationOnLink < approachedDistance(linkInfo)<BR>[LI](#NavLinkInfo).isNextDestination == NO<BR>目的地である|ナビ終了|[D](#NavNavigatorDelegate).didNavigationFinished<BR>---<BR>navIndex = (int)[linkInfos count];
S16|[LI](#NavLinkInfo).hasBeenBearing=NO<BR>---<BR>Bearingが必要な角度になったら、（[デモ用オプション](setting#demo)`Bearing for Demo`によって条件が違う）|Bearingが必要|[LI](#NavLinkInfo).hasBeenBearing = YES<BR>DuserNeedsToChangeHeading<BR>

## <a name="NavNavigatorConstants">NavNavigatorConstants L.37</a> [▲](#index)
- ナビ用定数
- 名前をキーにしてNSUserDefaultsに保存
- 固定ではないキーの値は[詳細設定](setting#advanced)で調整可能

名前|<span style="white-space:nowrap">固定</span>|初期値|意味
---|---|---|---
`PREVENT_REMAINING_DISTANCE_EVENT_FOR_FIRST_N_METERS`|Y|7(m)|リンクの始点からこの距離の間は残り距離をアナウンスしない
`APPROACHING_DISTANCE_THRESHOLD`||6(m)|リンクの終端に近づいたと判断する距離
`APPROACHED_DISTANCE_THRESHOLD`||2(m)|リンクの終端に到達
`NO_APPROACHING_DISTANCE_THRESHOLD`||6(m)|これより短いリンクでは「そろそろです」を言わない
`REMAINING_DISTANCE_INTERVAL`||15(m)|残り距離をアナウンスする間隔
`NO_ANDTURN_DISTANCE_THRESHOLD`||4(m)|これより短いリンクでは「xメートル進んで、右に曲がる」ではなく「xメートル進む」しか言わない。すぐに右に曲がると言われるので。好みが別れる
`IGNORE_FIRST_LINK_LENGTH_THRESHOLD`||3(m)|ルートの最初のこれより短いリンクは無視
`IGNORE_LAST_LINK_LENGTH_THRESHOLD`|Y|3(m)|ルートの最後のこれより短いリンクは無視<br>（目的地の方向に使用、xxxは右ですのように）
`POI_ANNOUNCE_DISTANCE`||4(m)|これよりPOIに近づいたら読み上げる
`POI_START_INFO_DISTANCE_THRESHOLD`|Y|3(m)|リンクの始点からこの距離以内のPOIは、[アナウンス1](#basic)に取り込まれる
`POI_END_INFO_DISTANCE_THRESHOLD`|Y|3(m)|リンクの終点からこの距離以内のPOIは、[アナウンス4](#basic)に取り込まれる
`POI_DISTANCE_MIN_THRESHOLD`|Y|5(m)|リンクからこの距離以内のPOIを使う
`POI_FLOOR_DISTANCE_THRESHOLD`|Y|2(m)|リンクからこの距離以内のフロアPOIを使う
`POI_TARGET_DISTANCE_THRESHOLD`|Y|2(m)|リンク終端からこの距離以内のコーナーPOIを使う
`POI_ANNOUNCE_MIN_INTERVAL`|Y|20(s)|同じPOIを読む場合に、前回読んでからこの時間以上経った場合のみ読む。リンクを行ったり来たりすると起こる
`NAVIGATION_START_CAUTION_DISTANCE_LIMIT`||3(m)|不使用
`NAVIGATION_START_DISTANCE_LIMIT`|Y|10(m)|不使用
`REPEAT_ACTION_TIME_INTERVAL`|Y|15(s)|不使用
`OFF_ROUTE_THRESHOLD`||6(m)|リルートの判定距離
`OFF_ROUTE_EXT_LINK_THRETHOLD`|Y|3(m)|実質不使用 L.1459
`REROUTE_DISTANCE_THRESHOLD`|Y|6(m)|リルートの判定距離、`OFF_ROUTE_THRESHOLD`と同義
`OFF_ROUTE_ANNOUNCE_MIN_INTERVAL`|Y|10(s)|道からそれていることを言う間隔
`NUM_OF_LINKS_TO_CHECK`|Y|3|状態遷移をスキップした時にどれだけのリンクをチェックするか（前後）
`OFF_ROUTE_BEARING_THRESHOLD`|Y|2|不使用
`CHANGE_HEADING_THRESHOLD`||30(deg)|これ以上方向がずれていたら、方向の変更を指示
`ADJUST_HEADING_MARGIN`||20(deg)|方向のずれがこれ以下になったら合ったと判定する
`BACK_DETECTION_THRESHOLD`||5(m)|反対に向いてから、この距離以上進んだら、反対方向を指摘
`BACK_DETECTION_HEADING_THRESHOLD`|Y|120(deg)|反対方向を向いていると判断する角度の違い
`BACK_ANNOUNCE_MIN_INTERVAL`|Y|10(s)|反対向きですをアナウンスする間隔
`FLOOR_DIFF_THRESHOLD`||0.4|階層の違いの許容値。1階（=0）なら-0.4から0.4までは0と判断する
`CRANK_REMOVE_SAFE_RATE`|Y|0.75|同じ進む方向に進む2つのリンクの間に少しだけ横に進むリンクがある時に使う
`MINIMUM_OBSTACLES_POI`||5|障害物がこの個数以上のときに障害物を読み上げる

## <a name="NavLinkInfo">NavLinkInfo L.156 </a> [▲](#index)
- リンク情報のクラス
    - 現在位置とリンクの距離、リンク終端までの現在位置からの距離など
- `-(void) reset `
    - L.169 - 209　初期化
    - L.210 - 710 リンクに紐づいたPOI関連の処理 : NavPOIのところに記述
    	- リンクとPOIのマッピングはNavDataStoreで処理している
- `- (NSString*) description` L.712 デバッグ用
- `- (void) updateWithLocation` L.726
    - 現在位置に関連するプロパティを更新
- プロパティ一覧

プロパティ名|現在位置関連|説明
---|---|---
link||現在リンク
nextLink||次のリンク
options||不使用
allPOIs||現在リンクに関連するPOI（HLPPOI)
pois|Y|HLPPOI等から生成したNavPOI。スロープなどHLPPOIではないところから生成されるPOIもある
userLocation|Y|ユーザの位置
snappedLocatioOnLink|Y|ユーザの位置から最も近いリンク上の点
targetLocation||リンク終点の位置
sourceLocation||リンク始点の位置
distanceToUserLocationFromLink|Y|リンクからの距離<br>userLocation <-> snappedLocationOnLink
distanceToTargetFromUserLocation|Y|リンク終点までの距離<br>userLocation <-> targetLocation
distanceToTargetFromSnappedLocationOnLink|Y|リンク終点までの距離<br>snappedLocatioOnLink <-> targetLocation
distanceToSourceFromSnappedLocationOnLink|Y|リンク始点までの距離<br>snappedLocatioOnLink <-> sourceLocation
nextTurnAngle||linkの最後の角度からnextLinkの最初の角度の差分
diffBearingAtUserLocation|Y|userLocation. orientationから<br>userLocation->targetLocationの角度の差分
diffBearingAtSnappedLocationOnLink|Y|snappedLocatioOnLink. orientationから<br>snappedLocatioOnLink->targetLocationの角度の差分
diffNextBearingAtSnappedLocationOnLink|Y|snappedLocatioOnLink. orientationから<br>nextLinkの最初の角度
diffBearingAtUserLocationToSnappedLocationOnLink|Y|userLocation.orientationから<br>userLocation->snappedLocationの角度の差分
isComplex||HLPLinkを複数含んでいるか<br>
isFirst||最初のリンクか
isNextDestination||終端が目的地か
hasBeenBearing||ベアリングが必要
noBearing||YES=ベアリングしない
bearingTargetThreshold||ベアリングの閾値
hasBeenActivated||リンク案内が開始された
hasBeenApproaching||リンク終端に近づいた
hasBeenWaitingAction||リンク終端でアクション待ち
hasBeenFixBackward||後ろ向きだとアナウンスをした
hasBeenFixOffRoute||実質不使用 L.1474　道から逸れたとアナウンスした
nextTargetRemainingDistance||次の残り距離をアナウンスする距離
expirationTimeOfPreventRemainingDistanceEvent||不使用
backDetectedLocation||後ろ向きを検出した場所
distanceFromBackDetectedLocationToLocation|Y|backDetectedLocationからuserLocationの距離
lastBackNotified||後ろ向きだとアナウンスした時間
lastOffRouteNotified||実質不使用 道から逸れたとアナウンスした時間
lastBearingDetected||ベアリングが検出された時間
lastRerouteDetected||リルートが検出された時間
mayBeOffRoute||実質不使用
offRouteLinkInfo||実質不使用

## <a name="NavPOI">NavPOI L.774</a> [▲](#index)
- Navigation用のPOI、サーバー上のPOIとは別

- L.210- POIの処理
    - ドキュメント：https://github.com/hulop/NavCogIOSv3/wiki/POI-specs
    - 目的地のPOIがあったら[LI](#NavLinkInfo).isNextDestination=YESにする L.212
    	- `_nextLink`.length < 3　L.217　**TODO**: 3を定数に -> [C](#NavNavigatorConstants).`IGNORE_LAST_LINK_LENGTH_THRESHOLD`
	- エレベーター呼びボタン（HLPPOICategoryElevator）のPOIを集める L.228
	- エレベーター呼びボタンのPOIを処理 L.235
		- 方向があっているかを確認
	- その他のPOIを処理 L.266 -464
		- [HLPPOI](hlpgeojson#HLPPOI)形式 L.270
			- poi: POI情報
			- loc: POIの位置
			- nearest: リンク上の一番近い場所
			- POIの位置、向き、ユーザの位置、向き、リンクの向きなどを元にPOIの判定を行うため、必要な値を先にまとめて計算しておく
				- dLocToNearest : loc <-> nearest
				- hLocToNearest: loc -> nearest
				- inAngleAtNearest: diff(hLocToNearest, poi.heading) <= poi.angle
				- dLocToSource: loc <-> link.source
				- hLocToTarget: loc -> link.target
				- dLocToTarget: loc <-> link.target
				- inAngleAtTarget: diff(hLocToTarget, poi.heading) <= poi.angle
				- hInitial: linkの最初の向き（initialBearingFromSource）反対の向き※
				- inAngleInitial: diff(hInitial, poi.heading) <= poi.angle
				- hLast: linkの最初の向き（lastBearingForTarget）の反対の向き※
				- inAngleLast: diff(hLast, poi.heading) <= poi.angle
				- ※　linkは基本LineStringだが、複数の座標を持ったポリゴンとしても表現できる。
					- link.initialBearingFromSourceはポリゴンの最初のラインの方向
					- link.lastBearingForTargetはポリゴンの最後のラインの方向
			- HLPPOICategoryInfo（feature.sub_category = "`_nav_info_`"）の場合 L.302
				- リンクの始点付近に進行方向に設定されている
					- [アナウンス1](#basic)に取り込まれる
				- リンクの終点付近に設定されている
					- **TODO**: inAngleLastにしないといけないのではないか
					- [アナウンス4](#basic)に取り込まれる
				- リンクの途中に設定されている
					- **TODO**: inAngleInitialになっているが、曲がっているリンクの場合対応できない…
					- 通過する時に読まれる
				- リンクの途中に横向きに設定されている
					- 通過する時に読まれる
					- 左/右にxxxという風に読む
			- HLPPOICategoryElevatorの場合 L.346
				- **TODO**:先にエレベータの処理が入っているので、これは不要。最後に重複削除をしているが、これが原因？
			- HLPPOICategoryElevatorEquipmentsの場合 L.354
				- エレベータ内のボタン
			- HLPPOICategoryFloorの場合 L.362
				- リンク近くに設定されていることが条件、
				- **TODO**: inAngleInitialで良いのか？曲がっているリンクに対応できない
			- HLPPOICategoryCornerEndの場合 L.374
			- HLPPOICategoryCornerLandmarkの場合
			- HLPPOICategoryCornerWarningBlockの場合
				- POIがリンク終端方向を向いている、リンク最後の方向に合っている場合に設定
		- [HLPEntrance](hlpgeojson#HLPEntrance)形式 L.395
			- 目的地のEntranceで、リンク終端にある場合 L.401
			- 目的地のEntranceで、リンク終端にない場合 L.416
			- 近くを通過するEntrance L.426
				- 入り口など通過するノードがEntranceの場合、L.435
				- リンクの近くにあるEntranceの場合、L.440
	- ドアPOI（HLPPOICategoryDoor）を集める L.468
	- ドアPOIが1つ以上処理 L.475
		- 同じ種類のドアが5m以内に連続していたら、まとめる。自動ドアが2つのように。
			- **TODO**:定数化
	- 障害物POI（HLPPOICategoryObstacle）を集める L.512
	- 障害物POIの数が[C](#NavNavigatorConstants).`MINIMUM_OBSTACLES_POI`（5）より多かったら処理 L519
		- 左/右にある
	- リンク情報をPOIに変換 L.564
	- スロープをPOIに変換 L.586
	- 点字ブロックをPOIに変換 L.599 - 639
		- 点字ブロック（フロア） L.606
		- 点字ブロックが無くなる　L.616
		- この先点字ブロックがあります　L.631
	- NavCogの旧API形式を変換 L.642 - 696
	- 重複しているPOIを削除　L.698-707
- プロパティ一覧
	- **TODO**:統一感がない。とりあえず作ったプロパティが多すぎるので整理したい

プロパティ|詳細
---|---
origin|NavPOIを作成する根拠オブジェクト、HLPPOI、HLPEntrance、HLPLinkなど
text|テキスト
longDescription|ロングテキスト
poiLocation|POIの場所
needsToPlaySound|不使用
requiresUserAction|不使用
forWelcome|ナビの一番最初に入る。<br>例「ようこそ。目的地まで10メートル」
forBeforeStart|[アナウンス1](#basic)の前に入る<br>例「足元注意、段差あり。10メートル進み、」
forFloor|[アナウンス1](#basic)に統合される。<br>例「点字ブロックあり。10メートル進み、右に曲がる」
forCorner|コーナーPOIに設定される<br>例「10メートル進み、ポストのところで右に曲がる」
forCornerEnd|突き当たり<br>例「10メートル進み、突き当たりを右に曲がる」
forCornerWarningBlock|コーナーにある警告ブロック<br>例「10メートル進み、警告ブロックのところで右に曲がる」
forSign|看板：不使用
forDoor|自動ドア、ドア
forObstacle|障害物
forRamp|スロープ
forBrailleBlock|点字ブロック（警告ブロックでない）
forBeforeEnd|[アナウンス4](#basic)の前に入る<br>不使用
forAfterEnd|[アナウンス4](#basic)の後に入る<br>例「右に曲がる。ここから先注意」
flagCaution|flagFloorと一緒だと「足元注意」<br>その他の場合は「注意」
flagPlural|複数形かどうか（日本語は関係ない<br>a POI is xxx<br>POI are xxx
flagOnomastic|POIのテキストが固有名詞の場合<br>POI is xxx
flagEnd|点字ブロック終了の時のみ使われる
flagAuto|ドアが自動ドアかどうか
count|ドア、障害物のカウント
isDestination|目的地かどうか
angleFromLocation|左右どちらにあるかを計算するため
leftSide|左にある（排他的でない場合）<br>今のところ障害物のみ
rightSide|右にある（排他的でない場合）<br>今のところ障害物のみ
	

## <a name="notification">ローカル通知 / LocationEvent.h</a> [▲](#index)
TODO: なるべく減らさないといけないのだが…。つい便利なので使ってしまう。
	
通知マクロ、発信元、受信先|詳細
---|---
`MANUAL_LOCATION_CHANGED_NOTIFICATION`<br><br>MapServicewebpage<br>->(web-nativebridge)HLPWebView<br>->(delegate)BlindViewController<br>->(NSNotification)NavDataStore|開発者モードで地図を動かした時に、地図の中心を現在地としてナビのテストをするのに使う
`LOCATION_CHANGED_NOTIFICATION`<br><br>HLPLocationManager<br>->(delegate)AppDelegate<br>->(NSNotification)NavDataStore|BLElocからの位置の変化を通知するのに使う
`ORIENTATION_CHANGED_NOTIFICATION`<br><br>HLPLocationManager<br>->(delegate)AppDelegate<br>->(NSNotification)NavDataStore|BLElocからの方向の変化を通知するのに使う
`NAV_LOCATION_CHANGED_NOTIFICATION`<br><br>NavDataStore<br>->(NSN) NavNavigator<br>->(NSN) AppDelegate（不使用）<br>->(NSN) NavDebugHelper (P2デバッグ）<br>->(NSN) ViewController（地図表示など）<br>->(NSN) BlindViewController（地図表示など）<br>->(NSN) SearchViewController（現在位置緯度・経度更新）<br>->(NSN) main.mm[NavCogTool]（位置ログ出力）|`MANUAL_LOCATION_CHANGED_NOTIFICATION`と`LOCATION_CHANGED_NOTIFICATION`を統合した通知。<br><br>UIは基本的にこちらを見て動くようにすることで、デバッグと両立する。<br>プレビューの時には`MANUAL_LOCATION`経由でこれが通知される。
`NAV_ROUTE_CHANGED_NOTIFICATION`|不使用
`NAV_ROUTE_INDEX_CHANGED_NOTIFICATION`|不使用
`NAV_LOCATION_STATUS_CHANGE`<br><br>HLPLocationManager<br>->(delegate)AppDelegate<br>->(NSNotification)ViewController, BlindViewController|BLElocの位置推定の状態を通知する。<br>HLPLocationStatusStable, 安定<br>HLPLocationStatusLocating, 初期位置推定中（表示切り替え）<br>HLPLocationStatusLost, 位置ロスト<br>HLPLocationStatusBackground, バックグラウンドで動作中<br>HLPLocationStatusUnknown, ステータス不明
`REQUEST_NAVIGATION_STATUS`<br><br>NavCoverView（main.mm[NavCogTool]）<br>->(NSN) NavNavigator|ナビに現在の状態を聞くための通知（VOでの画面タップ）<br>NavCoverViewはVoiceOverのイベント、リモートコントールのイベントを処理している。<br>NavCogToolはテスト用。位置が更新されるたびに発行する
`REQUEST_DIALOG_START`<br>NavCoverView, BlindViewController(HLPDialog delegate)<br>->(NSN) BlindViewController|対話開始、リモートコントロールから呼べるようにするため
`DESTINATIONS_CHANGED_NOTIFICATION`<br>SearchViewController<br>->NavDataStore<br>->(NSN) NavDataSouce（目的地リスト更新）<br>->(NSN) BlindViewController（$hulop.map.initTarget）<br>->(NSN) SearchViewController（目的地リスト更新）<br>->(NSN) main.mm[NavCogTool]（次の処理に進む）|ルート検索画面を開いた時に目的地のリストをロードする。<br>ロードされた時にこの通知が発行される、<br>一般モードではJS側で処理されるが、initTargetを読んでおかないとルート表示ができないとか制約があった気がする（曖昧）
`ROUTE_CHANGED_NOTIFICATION`<br><br>SearchViewController<br>->NavDataStore<br>->(NSN) NavDataSouce（目的地リスト更新）|ルートを検索してルートが変わった時に通知される。<br>エキササイズモードを選択した時も通知される。
`ROUTE_CLEARED_NOTIFICATION`<br><br>BlindViewController, NavNavigator<br>-> NavDataStore.clearRoute<br>->(NSN)NavCoverView（リセット）<br>->(NSN)NavNavigator（ナビストップ）<br>->(NSN)NavDebugHelper（[P2Pデバッグ](setting#p2p)）<br>->(NSN)BlindViewController（ルート表示削除）|ナビ中止、ナビ完了、リルートなどにより、前のルートが消された
`CALIBRATION_BEACON_FOUND`|不使用（実験的機能だった<br>HLPLocationManagerに分離した時に無効化
`REQUEST_RSSI_BIAS`|不使用（実験的機能だった<br>HLPLocationManagerに分離した時に無効化
`REQUEST_LOCATION_HEADING_RESET`<br><br>BlindViewController（ナビの開始地点、方向、開発者モード）<br>->(NSN)AppDelegate->HLPLocationManager<br>->(NSN)NavDebugHelper（[P2Pデバッグ](setting#p2p)）|位置推定エンジンの位置・方向を任意の値にリセットする<br>[デモオプション](setting#demo)、`Reset as start heading`がオンの時<br>[開発者モード](setting#developer)の`Reset`ボタン
`REQUEST_LOCATION_RESET`<br><br>BlindViewController（ナビの開始地点）<br>NavNavigator（エレベータ）<br>->(NSN)AppDelegate -> HLPLocationManager|位置推定エンジンの位置を任意の値にリセットする<br>[デモオプション](setting#demo)`Reset as start location`がオンの時
`REQUEST_LOCATION_RESTART`<br><br>BlineViewController（開発者モード）<br>AppDelegate（アプリ復帰時）<br>-> (NSN)AppDelegate ->HLPLocationManager|位置推定エンジンの再起動、開発者モード、もしくは30秒以上アプリがバックグラウンドになって復帰した時
`REQUEST_LOCATION_STOP`<br><br>BlindViewController<br>->(NSN)AppDelegate->HLPLocationManager|位置推定エンジンを止める<br>BlindViewControllerが閉じた時。<br>TODO:VewController（一般モード）を閉じた時も必要かも
`REQUEST_LOCATION_UNKNOWN`<br><br>SettingViewController（位置再推定）<br>BlindViewController（シェイク、リモコン）<br>->(NSN)AppDelegate->HLPLocationManager|位置推定をやり直す。再起動はしない。<br>メニュー、iPhoneのシェイクでリセットできる。<br>リモコンからの位置再推定
`REQUEST_HANDLE_LOCATION_UNKNOWN`<br><br>NavCoverView<br>->BlindViewController->`REQUEST_LOCATION_UNKNOWN`|リモコンの入力に対応して`REQUEST_LOCATION_UNKNOWN`を呼ぶプロキシ
`REQUEST_LOCATION_SAVE`<br><br>AppDelegate<br>-> ???|現在表示している場所を覚える（はずだが、現在不使用）<br><br>TODO: HLPWebView分離の時に消えたか。現在位置保存機能が機能していない？時々クラッシュするためコメントアウトしていた。
`REQUEST_LOG_REPLAY`<br><br>SettingViewController<br>->(NSN) BlindViewController（プログレス表示）<br>->(NSN) AppDelegate->HLPLocationManager|デバッグ用、ログ再生開始
`REQUEST_LOG_REPLAY_STOP`<br><br>SettingViewController<br>->(NSN) AppDelegate->HLPLocationManager|デバッグ用、ログ再生停止
`REQUEST_BACKGROUND_LOCATION`<br><br>BlindViewController<br>->(NSN) AppDelegate->HLPLocationManager|ナビが開始・終了に合わせて、バックグラウンドでの位置推定をオン・オフ。<br>TODO: iOS11になってバックグラウンドでBLEのrangingができなかった。要調査。
`REQUEST_START_NAVIGATION`<br><br>(ExternalApp)->AppDelegate<br>->(NSN) BlindViewController<br>->(NSN) ViewController|対話アプリが分離していた時に作ったもの。URLでナビ開始する。<br>NavCog起動、モード選択（Blind / General）、対話アプリ起動、対話終了でnavcog://起動の順でないと動作しない。TODO: NavCogが起動していない状態では、この通知をListenしているところがないので、外部アプリ（BlindSquare等）との連携をするには、別途検討が必要。
`REQUEST_PROCESS_INIT_TARGET_LOG`<br><br>HLPLocationManager(delegate)->AppDelegate<br>->(NSN) NavDataStore|ログ再生がHLPLocationManagerに分離されたが、`init_target`と`shouw_route`はナビ側の機能なので、これ経由で呼び出す。ログ再生の項を参照
`REQUEST_PROCESS_SHOW_ROUTE_LOG`<br><br>HLPLocationManager(delegate)->AppDelegate<br>->(NSN) NavDataStore|ログ再生がHLPLocationManagerに分離されたが、`init_target`と`shouw_route`はナビ側の機能なので、これ経由で呼び出す。ログ再生の項を参照
`REQUEST_PROCESS_SHOW_ROUTE`<br><br>BlindViewController<br>->(NSN)NavDebugHelper->(P2P)BlindViewController|[P2Pデバッグ](setting#p2p)用<br>親端末で表示されたルートを子端末でルート表示
`SPEAK_TEXT_QUEUEING`<br><br>NavCoverView（VoiceOver対応）<br>NavDeviceTTS<br>->(NSN)NavDebugHelper->(P2P)NavDeviceTTS|[P2Pデバッグ](setting#p2p)用<br>親端末で喋ったテキストを子端末でもしゃべる。NavCoverViewはVoiceOverが喋った音声を拾う（VoiceOverが何をしゃべったかはセキュリティ的に直接取れないので、ある要素が選択されたことをトリガに通知する）。NavDeviceTTSはNavDebugHelperからの通知のみ受け取るようにして、NavDeviceTTS内で通知が無限ループしないようにしている
`SPEAK_TEXT_HISTORY`<br><br>NavDeviceTTS<br>->(NSN)NavCoverView|TTSでしゃべったテキストのうち一部を後から確認できるようにする。VoiceOver用の仕組み
`MANUAL_LOCATION`<br><br>NavPreviewer<br>NavDataStore<br>->(NSN)BlindViewController|プレビューで現在位置を動かす用<br>NavDataStoreはプレビューモードに入る前の最後の位置を記録しておいて、プレビューモードが終わった時に元に戻している<br>TODO:名前がややこしい
`BUILDING_CHANGED_NOTIFICATION`<br><br>MapService<br>->BlindViewController, ViewController<br>->(NSN)NavDataStore<br>->(NSN)AppDelegate（不使用）|TODO: HLPDialogと分離した時に動かなくなっている<br>`NAV_LOCATION_CHANGED_NOTIFICATION`も
`WCUI_STATE_CHANGED_NOTIFICATION`<br><br>HLPWebView<br>->(JSBridge)ViewController<br>    (JSBridge)BlindViewController （不使用）<br>->(NSN)ViewController|MapService/mobile.jspの状態が変わったときに通知される
`ENABLE_ACCELEARATION`<br><br>BlindViewController<br>->(NSN)AppDelegate -> HLPLocationManager|地図ビューを戻したら、加速度の入力を通常に戻す<br>`DISABLE_ACCELEARATION`とセット<br>
`DISABLE_ACCELEARATION`<br><br>BlindViewController<br>->(NSN)AppDelegate -> HLPLocationManager|地図以外のビューを表示したら、加速度の入力を0にする（HLPLocationManager）<br>検索画面や対話画面にしている時に端末を振って移動してしまう問題を回避<br><br>逆に検索画面や対話画面にしたまま歩くとおかしくなる。<br>
`ENABLE_STABILIZE_LOCALIZE`<br><br>NavNavigator<br>->(NSN)AppDelegate -> HLPLocationManager|[デモオプション](setting#demo)（`Stabilize localize on elevator`）がオンで、エレベータに乗った時に<br>HLPLocationManagerの推定のオプションを変更、エレベーターでビーコンが中途半端に見える時に再推定が働かないようにする。
`DISABLE_STABILIZE_LOCALIZE`<br><br>NavNavigator<br>->(NSN)AppDelegate -> HLPLocationManager|[デモオプション](setting#demo)（`Stabilize localize on elevator`）がオンで、エレベータから降りた時、ナビを完了した時に<br>HLPLocationManagerの推定のオプションを変更
`REQUEST_SERIALIZE`<br><br>SettingViewController<br>->(NSN)???|HLPLocationManagerに分離した時に消えた？<br>TODO: モデルのパラメーターをシリアライズするのに使っているはず…
`SERVER_CONFIG_CHANGED_NOTIFICATION`<br><br>WelcomViewController<br>->(NSN)AppDelegate -> DialogManager|DialogManagerにサーバーの設定の変更を通知<br>TODO: 通知である必要がない
`DEBUG_PEER_STATE_CHANGE`<br><br>NavDebugHelper<br>->(NSN)BlindViewController|[P2Pデバッグ](setting#p2p)用<br>接続された場合にナビゲーションバーの色を変える
`REMOTE_CONTROL_EVENT`<br><br>AppDelegate<br>->(NSN)NavCoverView|リモコンの入力を処理する
`PLAY_SYSTEM_SOUND`<br><br>NavSound<br>->(NSN)NavDebugHelper->(P2P)NavSound|[P2Pデバッグ](setting#p2p)用<br>親端末でなった音を子端末でも鳴らす
`REQUEST_OPEN_URL`<br><br>BlindViewController->(NSN)BlindViewController<br>ViewController->(NSN)ViewController|URLを開く<br>TODO：冗長な処理
`NO_ALTIMETER_ALERT`|不使用<br><br>iPhoneSEはサポートしているが気圧計が入っていないため、アラートを出す。通知は出さずにBlindViewController, ViewControllerで直接処理している
`LOCATION_NOT_ALLOWED_ALERT`|不使用<br><br>位置情報が許可されていない時にアラートを出す。通知を出さずにAppDelegateで直接処理されている。
`REQUEST_RATING`<br><br>NavCommander->(NSN)BlindViewController<br>mobile.jsp->(JSBridge)ViewController->(NSN)ViewController|評価ビューを表示<br>TODO: 一般モードでは通知が冗長。BlindViewControllerはJSBridge経由の処理はなくて良いはず
`REQUEST_UNLOAD_BLIND`<br><br>SettingViewController<br>–>(NSN)BlindViewController|BlindViewControllerをGCするために、BlindViewControllerからモード選択ビューに移動するときに使う
