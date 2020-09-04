这个库主要是用来快速搭建Dialog和toast
Toast
SnackBar
Alert （Dialog）
Selectors
Progress dialogs
1. Toast的实现
```
toast("Hi there!")
toast(R.string.message)
longToast("Wow, such duration")
```
2. SnackBars
SnackBar是 Android Support Library 22.2.0 里面新增提供的一个控件,我们可以简单的把它理解成一个加强版的Toast，或者是一个轻量级的Dialog。
我们可以用下面代码快速创建snackbar。
```
view.snackbar("Hi there!")
view.snackbar(R.string.message)
view.longSnackbar("Wow, such duration")
view.snackbar("Action, reaction", "Click me!") { doStuff() }
```
这里需要传入view对象，这个可以是布局中的任意一个view对象。

3.Alert
默认实现如下功能
Android 默认dialog
Android Appcompat 中AlertDialog
自定义Dialog
> 1.Android 默认dialog 通过以下代码就可以构建一个可以交互的Android 默认dialog。（是否表示。我可以通过这个做一个存储功能的）
 ```
 alert("Hi, I'm Roy", "Have you tried turning it off and on again?") {
    yesButton { toast("Oh…") }
    noButton {}
}.show()
 ```
> 3.自定义Dialog 什么，不能自定义dialog吗？怎么会，自定义dialog也是非常的简单
  ```
alert {
    customView {
        editText()
    }
}.show()
```
Layout 布局
```
verticalLayout {
    val name = editText()
    button("Say Hello") {
        onClick { toast("Hello, ${name.text}!") }
    }
}
```

