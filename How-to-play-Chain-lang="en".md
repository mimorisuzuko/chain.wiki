You can play Chain [here](http://mimorisuzuko.github.io/chain/play/).

There are three buttons[Chain, HTML and Window] at the bottom.

* **Chain:** Write JavaScript by linking Block.
* **HTML:** Write HTML on which Chain is executed. On Chain, you can use function and variable defined in `<script>`.
* **Window:** Show HTML that you write.

## Add Block

Open the menu by right click and add Block by selecting from it. If necessary, enter name of function.

![00](00.gif)

## Link/Unlink Pin

Link two Pins by dragging mouse. You can link multi output Pin per one input Pin. 

Unlink a pin by releasing mouse in the middle.

![01](01.gif)

## Block & Pin

This section says about Block and Pin. If Pin which Block has is linked, Chain executes its Block.

When you would like to rename function, right-click on the Block.

![09](09.gif)

### Pin

There are **input Pin** and **output Pin**. You can enter arguments to input Pin and recieve a result of function.

### Function Block

Set a name of function. At the top buttons[+/-], you can change a number of arguments.

#### Left Pin

* Self Pin: **Input** `this`.
* Param Pin: **Input** arguments.

### Right Pin

* Result Pin: **Output** the result of function.
	* `${Self Pin}[${Function Name}](${Parama Pin}, ${Parama Pin}, ...)`

![02](02.png)

### Value Block

Set a value．

### Right Pin

* Result Pin: **Output** the value.
	* `${Value}`

![03](03.png)

### Property Block

Set a name of property.

### Left Pin

* Self Pin: **Input** `this`.

### Right Pin

* Result Pin: **Output** `property`.
	* `${Self Pin}[${Propery}]`

![04](04.png)

### Operator Block

Set a operator.

#### Left Pin

* Param Pin: **Input** an expression or value.

### Right Pin

* Result Pin: **Output** the calculation result.
	* `${Param Pin}${Operator}${Param Pin}`

![05](05.png)
 
### If Block

If statement.

#### Left Pin

* Condition Pin: **Input** a condition.
* Param Pin: **Input** an expression or value in true.
* Param Pin: **Input** an expression or value in false.

#### Right Pin

* Result Pin: **Output** the result of If.
	* ``${Condition Pin} ? ${True Expression Pin}: ${False Expression Pin}`

#### Right Pin

![06](06.png)

### Repeat Block

Repeat input an expression or value.

#### Left Pin

* Times Pin: **Input** a repeat count.
* Param Pin: **Input** an expression or value.
* Counter Pin: **Output** index of repeat.

#### Right Pin

* Result Pin: **Output** the result of Repeat.
	* `for(let counter = 0; counter < ${Times Pin}; i += 1) ${Expression Pin}`

![07](07.png)

### View Block

Show a value executed on HTML.

#### Left Pin

* Param Pin: **Input** an expression or value.

![08](08.png)