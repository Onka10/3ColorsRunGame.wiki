プレイヤーのモデル
変更方法
マテリアルを変更する事によって色を変える
・変更するモデル
Assets/Player/Player
・変更するマテリアル
ピンク色：Assets/Player/PlayerR
黄色　　：Assets/Player/PlayerG
水色　　：Assets/Player/PlayerB

ダッシュエフェクト
変更方法
それぞれ３色のプレファブの中からプレイヤーと同じ色を表示し、それ以外は非表示にする
備考
particleはコードで書かなくとも自動で再生される

死亡エフェクト
変更方法
それぞれ３色のプレファブの中からプレイヤーと同じ色を表示し、それ以外は非表示にする
備考
particleはコードで書かなくとも自動で再生される

//ScriptableObjectはオブジェクトにデータを注入する必要がある物のみを取り扱います
マテリアルはmesh = material という処理を行いますが、エフェクトは最初からある状態から、表示・非表示なのでScriptableObjectは使いません