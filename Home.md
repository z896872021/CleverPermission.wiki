# 第一步-- 添加AOP plugin
## 在 build.gradle(app)中添加
 `apply plugin: 'android-aspectjx'`
## 在build.gradle(project)中添加
`classpath 'com.hujiang.aspectjx:gradle-android-plugin-aspectjx:2.0.0'`
# 第二步--添加依赖
## 在build.gradle(project)中添加
```
allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
```
## 在build.gradle(app)中添加
```
dependencies {
	        implementation 'com.github.z896872021:CleverPermission:Tag'
	}
```
# 第三步 --正式使用
## 申请权限
```
@Permission(permissions = {Manifest.permission.ACCESS_FINE_LOCATION, Manifest.permission.CAMERA})
    private void initView() {
        Toast.makeText(this, "OK,权限请求成功", Toast.LENGTH_LONG).show();
    }
```
## 接收回调(选填)
### 注解接收回调
 继承BasePermissionCallBack类，然后，在权限申请页面"@PermissionCallBackModel
    private NormalPermissionCallBack permissionCallBack;"
### set 接收
```
RxPermissionUtils.setPermissionCallback(new PermissionCallback() {
            @Override
            public void onRequestPermissionFailure(@NotNull List<String> permissions) {
                Toast.makeText(Main2Activity.this, "你拒绝了这个权限请求", Toast.LENGTH_LONG).show();
            }

            @Override
            public void onRequestPermissionFailureWithAskNeverAgain(@NotNull List<String> permissions) {

            }
        });```
# 完成
# 后注:如果没有设置callBack，框架自动执行默认回调，则，拒绝授权->activity.finish()，而点击不再提醒拒绝则->执行弹窗，可以跳转设置页面
# eg
 ``` public class Main2Activity extends AppCompatActivity {
    @PermissionCallBackModel
    private NormalPermissionCallBack permissionCallBack;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main2);
        RxPermissionUtils.setPermissionCallback(new PermissionCallback() {
            @Override
            public void onRequestPermissionFailure(@NotNull List<String> permissions) {
                Toast.makeText(Main2Activity.this, "你拒绝了这个权限请求", Toast.LENGTH_LONG).show();
            }

            @Override
            public void onRequestPermissionFailureWithAskNeverAgain(@NotNull List<String> permissions) {

            }
        });
        initView();
    }

    @Permission(permissions = {Manifest.permission.ACCESS_FINE_LOCATION, Manifest.permission.CAMERA})
    private void initView() {
        Toast.makeText(this, "OK,权限请求成功", Toast.LENGTH_LONG).show();
    }
}
```


