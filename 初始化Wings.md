## 初始化配置类`WingsInitOptions`
初始化Wings前创建该类对象，可以快捷设置部分配置，然后在Application中进行初始化即可，如下：
```
public class DemoApplication extends Application
{
    @Override
    public void onCreate()
    {
        super.onCreate();
        AppConfig.WX_APP_ID = BuildConfig.WX_APP_ID;
        AppConfig.WX_APP_SECRET = BuildConfig.WX_APP_SECRET;
        ApiURL.HOST = BuildConfig.HOST;

        WingsInitOptions options = new WingsInitOptions();
        options.setApplicationContext(this);
        options.setApiBaseUrl(ApiURL.HOST);
        options.setDebugMode(BuildConfig.DEBUG);
        options.setCrashFilePath(xxxx);
        options.setCrashListener(new CrashUtils.OnCrashListener());

        //网络请求全局配置参数
        ApiGlobalOptions apiOptions=options.getRxHttpGlobalOptions();

        //图片加载全局配置餐宿
        ImageGlobalOptions imgOptions=options.getImageLoaderGloablOptions();
        
        Wings.init(options);
    }
}
```
<br />
