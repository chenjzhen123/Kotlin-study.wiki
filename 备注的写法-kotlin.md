1. 在xml的里面备注是
   `<!-- 下面的是关于存储在哪里，的文字展示-->`
   ####  这里要注意了。不能再例如textview里面进行备注，否则会报错。应该在一段textview的结束后，即两者之间不会报错。
```
  </LinearLayout>
                <!-- 下面的是关于存储在哪里，的文字展示-->
                <TextView
                        android:id="@+id/tv_data"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:layout_margin="5dp"
                        android:layout_weight="3"
                        android:gravity="left"
                        android:textColor="#000000"
                        android:textSize="17sp" />
```
在例如mainactivity里面的是则是//是一行后没了
如果要在之间做备注，就是如下
`mpath = getExternalFilesDir(Environment.DIRECTORY_DOWNLOADS).toString()/*调用获得字符串*/ + "/"   //初始化获得路径`
