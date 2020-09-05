和Java一样，你可以使用try-catch-finally去捕获和处理异常
```
fun readNumber(reader: BufferedReader): Int? {//你不需要像Java那样声明这个函数会抛出什么异常
  **  try **{
        val line = reader.**readLine()**
        return Integer.parseInt(line)
    }** catch** (e: NumberFormatException) {
        return null
    }
    finally {//和Java的finally一样
        reader.close()
    }
}
```
readLine()是读取bai流读数据的时候用的du，当读到换行标记'\n'、'\r'（回车）时，会跟着换行，zhi同时会以字符串dao形式返回这一行的数据，当读取完所有的数据时会返回null

readline 模块提供了一个接口，用于一次一行地读取可读流（例如 process.stdin）中的数据
，**重要的是readLine()返回的读取内容中并不包含换行符或者回车符；**

　　catch(…)能够捕获多种数据类型的异常对象，所以它提供给程序员一种对异常对象更好的控制手段，使开发的软件系统有很好的可靠性。因此一个比较有经验的程序员通常会这样组织编写它的代码模块，如下：


```
因
 为catch(…)能捕获系统出现的异常，而系统异常往往令程序员头痛了，现
 在系统一般都比较复杂，而且由很多人共同开发，一不小心就会导致一个
 指针变量指向了其它非法区域，结果意外灾难不幸发生了。catch(…)为这种
 潜在的隐患提供了一种有效的补救措施。
```
```
fun coum(s:int){
   val status=try{
   if （s in0..19）true else throw IllegalArgumentException("参数错误")
}catch(e:Exception){//就是对出错的一种预处理。
 null}
println("fun end : " + status)

}
```
