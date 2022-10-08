ブロック

Assets/Stage/Block
プレイヤーの色によって状態が変わる

仕様

・プレイヤーとブロックが同じ色の時
上に乗ることが出来る。横からぶつかってはいけない。
・プレイヤーとブロックが違う色の時
当たり判定なし

・状態の変更方法
マテリアルを変える

・変更するモデル
利用しているMeshはUnityのデフォルトのモデルです。
（3DObjectのCube）

・変更するマテリアル
ピンク色
プレイヤーと同一色：Assets/Stage/Block/BlockChoiceR　プレイヤーと違う色：Assets/Stage/Block/BlockBaseR
黄色
プレイヤーと同一色：Assets/Stage/Block/BlockChoiceG　プレイヤーと違う色：Assets/Stage/Block/BlockBaseG
水色
プレイヤーと同一色：Assets/Stage/Block/BlockChoiceB　プレイヤーと違う色：Assets/Stage/Block/BlockBaseB


ーーーー


コイン
プレイヤーが当たるとスコアが上昇する
Assets/Stage/Coin/Coin
・備考
コインのプレファブはモデルではなくパーティクルです。
当たり判定は、空のobjectをコインの親オブジェクトにしてコライダーをつけてください。
Transformはモデルと同様にコードから変更可能です。
スケールのみC＃のコードから変更できないので変更が必要な場合は連絡ください。
（必要があればパーティクルのScaleを親オブジェクトから継承させるように修正することも可能です）
実装に問題があったら教えてください。

コイン入手エフェクト
プレイヤーがコインobjectに当たった時に、コインobjectを消してコイン入手エフェクトを表示する。
Assets/Stage/GetCoinEffect/GetCoinEffect
備考
particleはコードで書かなくとも自動で再生される
