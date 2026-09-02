
# 循环数据模块

![循环示例](https://raw.githubusercontent.com/wiki/qmhdl1027/automa-JJC/images/blocks/loop_bd2por.gif)

当您想要通过数据进行循环时，您可以使用这个模块。

## 循环遍历
选择你想要循环的数据，你可以在[表](/qmhdl1027/automa-JJC/wiki/workflow-table)、数字、[Google Sheets](/qmhdl1027/automa-JJC/wiki/blocks-google-sheets)、元素、[变量](/qmhdl1027/automa-JJC/wiki/workflow-variables)或自定义之间选择。

使用自定义数据选项时，请确保你用[JSON](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON)语法书写[array](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps/Arrays)数据类型。

**例子**
```json
["one", "two", 3, 4, { "key": "value" }]
```

当你选择`elements`选项时，Automa将返回一个选择器数组，这些选择器匹配你输入的`selector`。你可以像下面这样使用循环数据模块。

![循环元素](https://raw.githubusercontent.com/wiki/qmhdl1027/automa-JJC/images/blocks/Loop_elements_a4btqz.png)

## 循环ID
标识循环的ID。当您想在[表达式](/qmhdl1027/automa-JJC/wiki/workflow-expressions)中访问循环数据或使用[循环断点](/qmhdl1027/automa-JJC/wiki/blocks-loop-breakpoint)模块时，使用此ID。

## 最大数据
设置循环数据的限制。

<hr />

另请参见：[循环](/qmhdl1027/automa-JJC/wiki/workflow-looping#using-the-loop-data-or-loop-elements-block)