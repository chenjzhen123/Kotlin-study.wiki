检查是否存在与给定条件匹配的集合元素。
find和findLast函数返回与给定条件匹配的第一个或最后一个集合元素。如果没有这样的元素，函数返回null。
返回集合个数，或者满足一定条件的元素个数
等等功能
网站：https://www.jianshu.com/p/341d4212fefe

map 是有序号的
```
val readWriteMap = mutableMapOf("foo" to 1, "bar" to 2)
```
mutablelist<Item>中的Item来源于clipdata
里面的。ClipData.Item ，即 data item，它包含了文本、 Uri 或者 Intent 数据，一个 clip 对象可以包含一个或多个 Item 对象。通过 addItem(ClipData.Item item) 可以实现往 clip 对象中添加 Item。
Item 目前看来，是表示，一个数据行，有点类似Python里面的{未验证}
MutableCollection<E>继承于Iterable<E>,Collection<E>接口,封装了添加或移除集合中元素的方法。
```fun add(E): Boolean - 向集合中添加元素。添加成功，返回ture，否则返回false。
fun addAll(Collection): Boolean - 向集合中添加一个集合。添加成功，返回ture，否则返回false。
fun remove(E): Boolean - 移除集合中的元素。移除成功，返回ture，否则返回false。
fun removeAll(Collection): Boolean - 移除集合中的一个集合。移除成功，返回ture，否则返回false。
fun retainAll(Collection): Boolean - 判断集合中是否包含一个集合。如果包含，返回ture，否则返回false。
fun clear(): Unit - 将集合中的元素清空
```
