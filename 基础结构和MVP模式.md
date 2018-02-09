Wings内部定义了很多基类，使用者能更方便的理清Activity和Fragment内方法的执行流程。<br />
该部分涉及到的包：`com.lwkandroid.wings.app`、`com.lwkandroid.wings.mvp`、`com.lwkandroid.wings.rx`<br />
推荐module在使用过程中继承`BaseApplication`（必须的）、`RxMvpBaseActivity`、`RxMvpBaseFragment`。

## BaseApplication
`BaseApplication`是各种功能或者参数初始化的地方，并对Activity生命周期关键点进行日志跟踪。内部主要执行顺序为：
```
    initCommonUtils(); //保存Appkication实例给内部库调用
    initKLog(); //初始化日志
    initCrashUtils(); //初始化崩收集工具
    initBuildConfig(); //初始化gradle配置参数
    initDebugTools(); //初始化Debug环境下的辅助工具
    initRxHttp(); //初始化网络请求工具
    initExtraLibraries(); //初始化其他库
    registerActivityLifecycleCallbacks(this); //添加Activity生命周期记录
```
而继承该类后需要实现的方法如下：
```
    @Override
    protected void getBuildConfigOptions(Class buildConfig)
    {
        //这里可以获取配置在gradle内的参数，例如网络请求的域名、各种第三方平台的参数等
        AppConfig.WX_APP_ID = getBuildConfigField(buildConfig, "WX_APP_ID");
        ApiURL.HOST = getBuildConfigField(buildConfig, "BaseUrl");
    }

    @Override
    protected Map<String, Interceptor> getCustomInterceptors()
    {
        //这里添加配置给RxHttp额外的拦截器
        Map<String, Interceptor> map = new HashMap<>();
        map.put("sign", new TestSignInterceptor());
        return map;
    }

    @Override
    protected String getBaseUrl()
    {
        //这里返回给RxHttp的请求域名
        return ApiURL.HOST;
    }

    @Override
    protected void initExtraLibraries()
    {
       //这里初始化其他库
    }
```


## RxMvpBaseActivity、RxMvpBaseFragment
RxJava和MVP模式的好处不多说，两者配合起来可以帮助开发者大大降低数据和View的耦合度，业务逻辑再复杂也能做到行云流水。
<br />
### 继承关系
`RxMvpBaseActivity`/`RxMvpBaseFragment`-->`MvpBaseActivity`/`MvpBaseFragment`-->`BaseActivity`/`BaseFragment`<br />

- `BaseActivity`/`BaseFragment`：大部分作用就是简单划分下初始化界面的流程，提供一些便捷方法，以Activity为例：
   ```
    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState)
    {
        beforeOnCreate(savedInstanceState); //子类重写，执行预操作，例如子类可以在这里设置状态栏变色
        super.onCreate(savedInstanceState);
        getIntentData(getIntent(), false); //子类重写，用来接收Intent数据，
        //设置ContentView
        if (mContentView == null)
            mContentView = getLayoutInflater().inflate(getContentViewId(), null); //子类实现，获取布局id
        setContentView(mContentView);
        mFinder = new ViewFinder(mContentView);
        initUI(mContentView); //子类实现，初始化UI
        initData(savedInstanceState); //子类实现，初始化数据
    }
   ```

-`MvpBaseActivity`/`MvpBaseFragment`：增加MVP模式，子类继承后需要实现`IBaseView`接口，并创建`BasePresenter`的子类实现

- `RxMvpBaseActivity`/`RxMvpBaseFragment`：增加RxJava的配合，子类继承后需要`IRxBaseView`接口（继承自`IBaseView`），并创建`RxBasePresenter`（继承自`BasePresenter`）。相比较父类，主要增加的功能就是利用RxJava帮助Presenter层可以监听到View层的生命周期。

**这上面的介绍比较简单，具体还是配合Demo一起看比较好**
   




