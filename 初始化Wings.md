## 初始化操作类`WingsInitOpeartor`
该类是一个抽象类，定义了初始化Wings各种工具配置的过程，子类可以继承`WingsInitOpeartor`并重写某些初始化过程。实现如下：
```
public abstract class WingsInitOpeartor implements Application.ActivityLifecycleCallbacks
{
    private Context context;

    public WingsInitOpeartor(Context appContext)
    {
        this.context = appContext.getApplicationContext();
    }

    public Context getContext()
    {
        return context;
    }

    public void setContext(Context context)
    {
        this.context = context;
    }

    public void init()
    {
        initCommonUtils();
        initKLog();
        initCrashUtils();
        initRxHttp();
        //Debug环境下额外操作
        if (DebugTools.DEBUG)
        {
            DebugTools.init(getContext());
            RxHttp.getGlobalOptions().addInterceptor(ApiConstants.TAG_LOG_INTERCEPTOR, new ApiLogInterceptor());
            if (getContext() != null && getContext() instanceof Application)
                ((Application) getContext()).registerActivityLifecycleCallbacks(this);
        }
    }

    /*初始化公共工具*/
    protected void initCommonUtils()
    {
        Utils.init(getContext());
    }

    /*初始化日志KLog*/
    protected void initKLog()
    {
        KLog.init(DebugTools.DEBUG, AppUtils.getAppName());
    }

    /*初始化崩溃工具*/
    protected void initCrashUtils()
    {
        CrashUtils.init();
    }

    /*初始化RxHttp*/
    protected void initRxHttp()
    {
        RxHttp.init(getContext(), getApiBaseUrl());
    }

    @Override
    public void onActivityCreated(Activity activity, Bundle savedInstanceState)
    {
        KLog.d("onActivityCreated: " + activity.getClass().getSimpleName());
        ActivityStack.get().add(activity);
    }

    @Override
    public void onActivityStarted(Activity activity)
    {
        KLog.d("onActivityStarted: " + activity.getClass().getSimpleName());
    }

    @Override
    public void onActivityResumed(Activity activity)
    {
        KLog.d("onActivityResumed: " + activity.getClass().getSimpleName());
    }

    @Override
    public void onActivityPaused(Activity activity)
    {
        KLog.d("onActivityPaused: " + activity.getClass().getSimpleName());
    }

    @Override
    public void onActivityStopped(Activity activity)
    {
        KLog.d("onActivityStopped: " + activity.getClass().getSimpleName());
    }

    @Override
    public void onActivitySaveInstanceState(Activity activity, Bundle outState)
    {
        KLog.d("onActivitySaveInstanceState: " + activity.getClass().getSimpleName());
    }

    @Override
    public void onActivityDestroyed(Activity activity)
    {
        KLog.d("onActivityDestroyed: " + activity.getClass().getSimpleName());
        ActivityStack.get().remove(activity);
    }

    /**
     * 设置网络请求BaseUrl
     */
    protected abstract String getApiBaseUrl();
```
<br />
具体调用初始化Wings的方式有两种：

## 【推荐】直接继承`WingsApplication`
这种模式下，需要关注的就三个方法的实现：
```
public class DemoApplication extends WingsApplication
{
    @Override
    protected void initBuildConfig()
    {
       //这里可以将BuildConfig中的参数提取出来
    }

    @Override
    protected WingsInitOpeartor getWingsInitOptions()
    {
        //这里返回Wings具体的各种配置参数
        return new AppInitOptions(this);
    }

    @Override
    protected void initExtraLibraries()
    {
       //这里初始化其他第三方库/sdk
    }
}
```

## 在自己的`Application`中调用`Wings.init()`
这种模式适应于无法直接继承`WingsApplication`，只能在自己的`Application`中找合适地方进行初始化，示例如下：
```
public class AppApplication extends Application
{
    @Override
    public void onCreate()
    {
        super.onCreate();
        Wings.init(new AppInitOptions(this));
    }

    @Override
    public void onTerminate()
    {
        Wings.onDestory();
        super.onTerminate();
    }
}
```