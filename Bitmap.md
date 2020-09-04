像素信息：每个像素的信息，无非就是ARGB四个通道的值。其中，A代表透明度，RGB代表红绿蓝三种颜色通道值。每个通道的值范围在0~255之间，即有256个值，刚好可以通过一个字节（8bit）进行表示。所以，每个通道值由一个字节表示，四个字节表示一个像素信息，这似乎是最好的像素信息表示方案。
  1. 在实际需求中我们可以采用少于8bit的表示方式，尽管这会缺失一部分颜色值，但是只要颜色够用即可，并且这还可以节省内存空间。
  2. 透明度这个通道值是否有必要表示也是根据需求自由变化的。
 
Android就是将所有的图片资源（无论是何种来源）的内容以Bitmap对象的形式加载到内存中，再通过ImageView的setImageBitmap(Bitmap b)方法即可展示该Bitmap对象所表示的图片内容。

1、Bitmap.Config

Config是Bitmap的一个枚举内部类，它表示的就是每个像素点对ARGB通道值的存储方案。取值有以下四种：

ARGB_8888：这种方案就是上面所说的每个通道值采8bit来表示，每个像素点需要4字节的内存空间来存储数据。该方案图片质量是最高的，但是占用的内存也是最大的

ARGB_4444：这种方案每个通道都是4位，每个像素占用2个字节，图片的失真比较严重。一般不用这种方案。

RGB_565：这种方案RGB通道值分别占5、6、5位，但是没有存储A通道值，所以不支持透明度。每个像素点占用2字节，是ARGB_8888方案的一半。

ALPHA_8：这种方案不支持颜色值，只存储透明度A通道值，使用场景特殊，比如设置遮盖效果等。

比较分析：一般我们在ARGB_8888方式和RGB_565方式中进行选取：不需要设置透明度时，比如拍摄的照片等，RGB_565是个节省内存空间的不错的选择；既要设置透明度，对图片质量要求又高，就用ARGB_8888。

2、Bitmap的压缩存储

如果想要将Bitmap对象进行**持久化存储**为一张本地图片，需要对Bitmap对象表示的内容进行压缩存储。根据不同的压缩算法可以得到不同的图片压缩格式（简称为图片格式），比如GIF、JPEG、BMP、PNG和WebP等。这些图片的（压缩）格式可以通过图片文件的后缀名看出

这么做依据的思想是：当图片持久化保存在磁盘上时，我们应该尽可能以最小的体积来保存同一张图片的内容，这样有利于节省磁盘空间；而当图片加载到内存中以显示的时候，应该将磁盘上压缩存储的图片内容完整地展开。前者即为压缩过程，目的是节省磁盘空间；后者即为解压缩过程，目的是在内存中展示图片的完整内容。

有损压缩的具体实现方法就是删除图像中景物边缘的某些颜色部分。当在屏幕上看这幅图时，大脑会利用在景物上看到的颜色填补所丢失的颜色部分。利用有损压缩技术，某些数据被有意地删除了，并且在图片重新加载至内存中时这些数据也不会还原，因此被称为是“有损”的。有损压缩技术可以灵活地设置压缩率。

首先会确定图像中哪些区域是相同的，哪些是不同的。包括了重复数据的区域就可以被压缩，只需要记录该区域的起始点即可。

5、常见的压缩格式
Bitmap的压缩格式就是最终持久化存储得到的图片格式，一般由后缀名即可看出该图片采用了何种压缩方式。不同的压缩方式的压缩算法不一样。常见的主要有：
①Gif 
Gif是一种基于LZW算法的无损压缩格式，其压缩率一般在50％左右。Gif可插入多帧，从而实现动画效果。因此Gif图片分为静态GIF和动画GIF两种GIF格式。
由于Gif以8位颜色压缩存储单个位图，所以它最多只能用256种颜色来表现物体，对于色彩复杂的物体它就力不从心了。因此Gif不适合用于色彩非常丰富的图片的压缩存储，比如拍摄的真彩图片等。
 
②BMP
BMP是标准图形格式，它是包括Windows在内多种操作系统图像展现的终极形式。其本质就是Bitmap对象直接持久化保存的位图文件格式，由于没有进行压缩存储，因此体积非常大，故而不适合在网络上传输。同时也是因为这种格式是对Bitmap对象的直接存储而没有进行压缩，因此我们在讨论压缩格式时往往忽略这一种。
 
③PNG
PNG格式本身的设计目的是替代GIF格式，所以它与GIF 有更多相似的地方。PNG格式也属于无损压缩，其位深为32位，也就是说它支持所有的颜色类型。
同样是无损压缩，PNG的压缩率高于Gif格式，而且PNG支持的颜色数量也远高于Gif，因此：如果是对静态图片进行无损压缩，优先使用PNG取代Gif，因为PNG压缩率高、色彩好；但是PNG不支持动画效果。所以Gif仍然有用武之地。
PNG缺点是：由于是无损压缩，因此PNG文件的体积往往比较大。如果在项目中多处使用PNG图片文件，那么在APP瘦身时需要对PNG文件进行优化以减少APP体积大小。具体做法后面会详细介绍。
 
④JPEG
JPEG是一种有损压缩格式，JPEG图片以24位颜色压缩存储单个位图。也就是说，JPEG不支持透明通道。JPEG也不支持多帧动画。
因为是有损压缩，所以需要注意控制压缩率以免图片质量太差。
JPG和JPEG没有区别，全名、正式扩展名是JPEG。但因DOS、Windows95等早期系统采用的8.3命名规则只支持最长3字符的扩展名，为了兼容采用了.jpg。也因历史习惯和兼容性的考虑，.jpg目前更流行。
JPEG2000作为JPEG的升级版，其压缩率比JPEG高约30％左右，同时支持有损和无损压缩。JPEG2000格式有一个极其重要的特征在于它能实现渐进传输，即先传输图像的轮廓，然后逐步传输数据，不断提高图像质量，让图像由朦胧到清晰显示。此外，JPEG2000还支持所谓的“感兴趣区域”特性，也就是可以任意指定影像上感兴趣区域的压缩质量；另外，JPEG2000还可以选择指定的部分先解压缩来加载到内存中。JPEG2000和JPEG相比优势明显，且向下兼容，因此可取代传统的JPEG格式。
 
 ⑤WebP
WebP 是 Google 在 2010 年发布的图片格式，希望以更高的压缩率替代 JPEG。它用 VP8 视频帧内编码作为其算法基础，取得了不错的压缩效果。WebP支持有损和无损压缩、支持完整的透明通道、也支持多帧动画，并且没有版权问题，是一种非常理想的图片格式。WebP支持动图，基本取代gif。
WebP不仅集成了PNG、JPEG和Gif的所有功能，而且相同质量的无损压缩WebP图片体积比PNG小大约26%；如果是有损压缩，相同质量的WebP图片体积比JPEG小25%-34%。
很多人会认为，既然WebP功能完善、压缩率更高，那直接用WebP取代上述所有的图片压缩格式不就行了吗？其实不然，WebP也有其缺点：我们知道JPEG是有损压缩而PNG是无损压缩，所以JPEG的压缩率高于PNG；但是有损压缩的算法决定了其压缩时间一定是高于无损压缩的，也就是说JPEG的压缩时间高于PNG。而WebP无论是无损还是有损压缩，压缩率都分别高于PNG和JPEG；与其相对应的是其压缩时间也比它们长的多。经测试，WebP图片的编码时间比JPEG长8倍。可以看出，时间和空间是一对矛盾；如果想要节省更多的空间，必然要付出额外的时间；如果想要节省时间，那么必然要付出空间的代价。这取决于我们在实际中对于时空不同的需求程度来做出选择。
不管怎么说，WebP还是一种强大的、理想的图片压缩格式，并且借由 Google 在网络世界的影响力，WebP 在几年的时间内已经得到了广泛的应用。看看你手机里的 App：微博、微信、QQ、淘宝等等，每个 App 里都有 WebP 的身影。
另外，WebP是Android4.0才引入的一种图片压缩格式，如果想要在Android4.0以前的版本支持WebP格式的图片，那么需要借助于第三方库来支持WebP格式图片，例如：webp-android-backport函数库，该开源项目在GitHub地址为：https://github.com/alexey-pelykh/webp-android-backport  当然考虑到一般的Android开发中只需要向下兼容到Android4.0即可，所以也可以忽略这个问题。
 
目前来说，以上所述的五种压缩格式，Android操作系统都提供了原生支持；但是在上层能直接调用的编码方式只有 JPEG、PNG、WebP 这三种。具体的，可以查看Bitmap类的枚举内部类CompressFormat类的枚举值来获取上层能调用的图片编码方式。你会发现枚举值也是JPEG、PNG和WEBP三种。
如果我们想要在应用层使用Gif格式图片，需要自行引入第三方函数库来提供对Gif格式图片的支持。不过一般我们用WebP取代Gif。
因此，我们只需要比较分析PNG、JPEG、WebP这三种压缩格式即可。

1、Bitmap的加载方法

Bitmap的工厂类BitmapFactory提供了四类静态方法用于加载Bitmap对象：decodeFile、decodeResource、decodeStream、decodeByteArray。
分别代表从本地图片文件、项目资源文件、流对象（可以是网络输入流对象或本地文件输入流对象）、字节序列中加载一个Bitmap对象。
之前讲的图片的三个来源，都可以找到对应的decodeXXXX方法来获取该图片对应的Bitmap对象。
举个例子，假设需要通过网络请求一张图片资源并展示：先处理该网络请求并得到返回结果的输入流对象；依据该流对象调用decodeStream方法得到一个Bitmap对象，该对象即表示这张图片的内容；最后通过ImageView的setImageBitmap()方法显示该图片即可。

2、Bitmap的压缩存储方法
Bitmap的压缩存储与Bitmap的加载是相反的过程，通过compress()方法来实现，该方法原型为：
```
compress(Bitmap.CompressFormat format, int quality, OutputStream stream)
```
format参数表示压缩存储的格式，可选为PNG、JPEG和WEBP；quality表示压缩率，取值在0~100之间，100表示未压缩，30表示压缩为原大小的30%，但是该参数在format值为PNG时无效，因为PNG属于无损压缩无法设置压缩率；stream就是希望输出到某个位置的输出流对象，比如某个文件的输出流对象。
通过compress()方法可以将Bitmap按照指定的格式和压缩率（非PNG格式时）压缩存储到指定的位置。

可以通过以下方法获取到当前应用所分配的内存阈值大小，单位为字节： Runtime.getRuntime().maxMemory()； 以检测是否会出现OOM错误

了Bitmap的加载是一个很耗内存的操作，特别是在大位图的情况下。这很容易引发OOM错误，
**切记：官方对于inSample值的要求是，必须为2的幂，比如2、4、8...等整数值。**

1、高效地加载大位图

上面刚说了大位图加载时的OOM问题，解决方式是通过inSample属性创建一个原位图的子采样版本以减低内存。那么这里的采样率inSample值如何选取最好呢？这里我们利用官方推荐的采样率最佳计算方式：基本步骤就是：①获取位图原尺寸 ②获取ImageView即最终图片显示的尺寸  ③依据两种尺寸计算采样率（或缩放比例）。

```public static int calculateInSampleSize(
           BitmapFactory.Options options, int reqWidth, int reqHeight) {
    // 位图的原宽高通过options对象获取
    final int height = options.outHeight;
    final int width = options.outWidth;
  int inSampleSize = 1;

   if (height > reqHeight || width > reqWidth) {

      final int halfHeight = height / 2;
       final int halfWidth = width / 2;
     //当要显示的目标大小和图像的实际大小比较接近时，会产生没必要的采样，先除以2再判断以防止过度采样```
        while ((halfHeight / inSampleSize) >= reqHeight
               && (halfWidth / inSampleSize) >= reqWidth) {
            inSampleSize *= 2;
       }
   }

    return inSampleSize;
}
```
```
public static Bitmap decodeSampledBitmapFromResource(Resources res, int resId,
        int reqWidth, int reqHeight) {

    final BitmapFactory.Options options = new BitmapFactory.Options();
    options.inJustDecodeBounds = true;
   //因为inJustDecodeBounds为true，所以不会创建Bitmap对象只会扫描轮廓从而给options对象的宽高属性赋值
    BitmapFactory.decodeResource(res, resId, options);

    // 计算最佳采样率
    options.inSampleSize = calculateInSampleSize(options, reqWidth, reqHeight);

    // 记得将inJustDecodeBounds属性设置回false值
    options.inJustDecodeBounds = false;
    return BitmapFactory.decodeResource(res, resId, options);
}
```




