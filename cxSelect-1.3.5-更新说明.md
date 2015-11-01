## 支持原始需求
cxSelect 推荐将数据整合到一个文件，使浏览器减少请求，选择更快速。而最初做联动选框的时候，都是后端给几个接口，每个接口对应一个选框。当后端并未做好整合数据的时候，或者数据量太大不适合整合的时候，不得不还是自己写个联动，一个 2 联动还是比较简单的，3 联动、4 联动之后，重复的代码不断增加。

在 1.3.5 版本中，通过给`<select>`增加`data-url`属性，即可支持每个选框对应一个接口，再也不用写重复的代码。

详见 [DEMO](http://code.ciaoca.com/jquery/cxselect/demo/oneself.html)

## 更自由的自定义数据
本次更新之前，自定义数据的格式限制比较大，属性名只能使用"n"、"v"、"s"，在 1.3.5 版本中，自定义数据只要是 JSON 格式即可，属性名可以使用任意名称，只要通过参数`jsonName`、`jsonValue `、`jsonSub`，或者属性`data-json-name`、`data-json-value`、`data-json-sub`进行配置即可。

详见 [DEMO](http://code.ciaoca.com/jquery/cxselect/demo/custom.html)

而且当返回的内容并不是直接作为数据使用时，还可以通过参数`jsonSpace`或属性`json-space `进行配置数据所在的位置。

详见 [DEMO](http://code.ciaoca.com/jquery/cxselect/demo/oneself.html)