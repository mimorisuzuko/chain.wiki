[こちら](http://mimorisuzuko.github.io/chain/play/)でChainを体験することができます．

下部に**Chain**，**HTML**，そして**Window**の3つのボタンが存在します．

* **Chain:** Block同士を繋ぎJavaScriptを記述できます．
* **HTML:** HTMLが記述できます．ChainはこのHTML上で実行されます．また，`<script>`で定義された関数や変数などはChainで使用することができます．
* **Window:** 記述されたHTMLが表示されます．

## Add Block

右クリックでメニューを開き，メニューからBlockを選択することでユーザはBlockを追加することができます．また，関数名などの設定が必要な場合には，入力後，Blockを追加できます．

![00](00.gif)

## Link/Unlink Pin

PinからPinにマウスドラッグすることでPin同士を繋ぐことができます．1つの入力Pinに対し，複数の出力Pinを繋ぐことができます．また，出力Pinからマウスドラッグし，途中でマウスアップすることでLinkを解除できます．

![01](01.gif)

## Block & Pin

それぞれの**Block**とそれに付随する**Pin**について説明します．Blockが持つPinが1つでもLinkされていなければ，そのBlockは実行されません．

また，関数名などを変更したい場合にはBlock内で右クリックすることで変更することができます．

![09](09.gif)

### Pin

**入力Pin**と**出力Pin**が存在します．**入力Pin**では引数など入力，**出力Pin**では関数の実行結果などを受け取ることができます．

### Function Block

使いたい関数名の設定が必要です．上部の+/-でParam Pinを増減させることができます．

#### Left Pin

* Self Pin: thisを**入力**
* Param Pin: 引数を**入力**

### Right Pin

* Result Pin: 実行結果を**出力**
	* `${Self Pin}[${Function Name}](${Parama Pin}, ${Parama Pin}, ...)`

![02](02.png)

### Value Block

使いたい値の設定が必要です．

### Right Pin

* Result Pin: 値を**出力**
	* `${Value}`

![03](03.png)

### Property Block

使いたいプロパティの設定が必要です．

### Left Pin

* Self Pin: thisを入力

### Right Pin

* Result Pin: プロパティを**出力**
	* `${Self Pin}[${Propery}]`

![04](04.png)

### Operator Block

使いたい演算子の設定が必要です．

#### Left Pin

* Param Pin: 演算したい値の**入力**

### Right Pin

* Result Pin: 演算結果を**出力**
	* `${Param Pin}${Operator}${Param Pin}`

![05](05.png)
 
### If Block

if文もしくは三項演算子として動きます．

#### Left Pin

* Condition Pin: ifの条件を**入力**
* True Expression Pin: trueの場合に実行する式/値を**入力**
* False Expression Pin: falseの場合に実行する式/値を**入力**

#### Right Pin

* Result Pin: if文の評価結果を**出力**
	* ``${Condition Pin} ? ${True Expression Pin}: ${False Expression Pin}`

#### Right Pin

![06](06.png)

### Repeat Block

指定した回数繰り返します．

#### Left Pin

* Times Pin: 繰り返す回数を**入力**
* Expression Pin: 実行する式/値を**入力**
* Counter Pin: 今の回数を**出力**

#### Right Pin

* Result Pin: Repeatの評価結果を**出力**
	* `for(let counter = 0; counter < ${Times Pin}; i += 1) ${Expression Pin}`

![07](07.png)

### View Block

HTML内で実行された値を表示できます．

#### Left Pin

* Param Pin: 表示したい式/値

![08](08.png)