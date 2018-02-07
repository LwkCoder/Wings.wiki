Wings是我封装的一个轻量级Android开发集成工具包，包含了开发中使用频率很高的一些工具，目前已有的功能如下：

- Debug环境下安装会自动添加[LeakCanary](https://github.com/square/leakcanary)和[Stetho](https://github.com/facebook/stetho)
- 提供MVP结构的Activity/Fragment基类，包含RxJava配合的Presenter
- 网络请求（基于Retrofit2+RxJava2）
- 图片加载（基于Glide）
- 上传/下载过程监听管理（用于监听以OkHttp为网络请求框架的上传和下载过程，copy了[ProgressManager](https://github.com/JessYanCoding/ProgressManager)）
- 日志管理（使用开源项目[KLog](https://github.com/ZhaoKaiQiang/KLog)）
- 图片选择（使用开源项目[ImagePicker](https://github.com/Vanish136/ImagePicker)）
- 6.0权限申请（使用开源项目[RTPermission](https://github.com/Vanish136/RTPermission)）
- RecyclerView适配器（使用开源项目[RecyclerViewAdapter](https://github.com/Vanish136/RecyclerViewAdapter)）
- 轻量级自定义ActionBar（使用开源项目[ComActionBar](https://github.com/Vanish136/ComActionBar)）
- 二维码相关功能（封装基于[BGAQRCode-Android](https://github.com/bingoogolapple/BGAQRCode-Android)）
- 很多很多工具类（大多来自[AndroidUtilCode](https://github.com/Blankj/AndroidUtilCode)）
- 一些自定义控件（多数是参考别人修改的）

**本Wiki内不包含引用到的第三方开源项目的使用文档，如有需要可点击上面的链接去找对应文档**
