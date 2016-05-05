[こちら](http://mimorisuzuko.github.io/chain/play/)でChainを体験することができます．English page is [here](https://github.com/mimorisuzuko/chain/wiki/How-to-play-Chain-lang=%22en%22).

下部に**Chain**，**HTML**，そして**Window**の3つのボタンが存在します．

* **Chain:** Block同士を繋ぎJavaScriptを記述できます．
* **HTML:** HTMLが記述できます．ChainはこのHTML上で実行されます．また，`<script>`で定義された関数や変数などはChainで使用することができます．
* **Window:** 記述されたHTMLが表示されます．

## Add Block

右クリックで開いたメニューからBlockを追加することができます．関数名などの設定が必要な場合には，設定した後，Blockを追加できます．

![00](00.gif)

## Link/Unlink Pin

PinからPinにマウスドラッグすることでPin同士を繋ぐことができます（Link）．1つの入力Pinに対し，複数の出力Pinが繋げます．また，出力Pinからマウスドラッグし，途中でマウスアップすることでLinkを解除できます．

![01](01.gif)

## Block & Pin

それぞれの**Block**と**Pin**について説明します．Blockが持つPinが1つでもLinkされていなければ，そのBlockは実行されません．

関数名などを変更したい場合にはBlock内で右クリックすることで変更することができます．

![09](09.gif)

### Pin

**入力Pin**と**出力Pin**が存在します．**入力Pin**では引数など入力，**出力Pin**では関数の実行結果などを受け取ることができます．

### Function Block

設定した名前の関数を実行します．上部の+/-では引数の増減ができます．

#### Left Pin

* Self Pin: thisを**入力**
* Param Pin: 引数を**入力**

### Right Pin

* Result Pin: 実行結果を**出力**
	* `${Self Pin}[${Function Name}](${Parama Pin}, ${Parama Pin}, ...)`

![02](02.png)

### Value Block

設定した値を使うことができます．

### Right Pin

* Result Pin: 値を**出力**
	* `${Value}`

![03](03.png)

### Property Block

設定したプロパティを使うことができます．

### Left Pin

* Self Pin: thisを**入力**

### Right Pin

* Result Pin: プロパティを**出力**
	* `${Self Pin}[${Propery}]`

![04](04.png)

### Operator Block

設定した演算子を使うことができます．

#### Left Pin

* Param Pin: 演算したい値の**入力**

### Right Pin

* Result Pin: 演算結果を**出力**
	* `${Param Pin}${Operator}${Param Pin}`

![05](05.png)
 
### If Block

if文もしくは三項演算子として働きます．

#### Left Pin

* Condition Pin: ifの条件を**入力**
* Param Pin: trueの場合に実行する式/値を**入力**
* Param Pin: falseの場合に実行する式/値を**入力**

#### Right Pin

* Result Pin: 評価結果を**出力**
	* ``${Condition Pin} ? ${True Expression Pin}: ${False Expression Pin}`

#### Right Pin

![06](06.png)

### Repeat Block

指定した回数繰り返します．

#### Left Pin

* Times Pin: 繰り返す回数を**入力**
* Param Pin: 実行する式/値を**入力**
* Counter Pin: 今の回数を**出力**

#### Right Pin

* Result Pin: 評価結果を**出力**
	* `for(let counter = 0; counter < ${Times Pin}; i += 1) ${Expression Pin}`

![07](07.png)

### View Block

HTML内で実行された値を表示できます．

#### Left Pin

* Param Pin: 表示したい式/値を**入力**

![08](08.png)