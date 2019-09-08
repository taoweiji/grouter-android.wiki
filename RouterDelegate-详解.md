如果使用@RouterDelegate，默认是使用不带参的构造方法，如果需要指定构造方法，可以使用@RouterDelegateConstructor注解。

1. 无需下沉接口到BaseModule。
2. 被代理方法的参数类型必须是BaseModule存在的。

在Module中创建服务类，然后点击顶部菜单 `Build` 的 `Make Module XXX` 就在GDelegateCenter中生成获取代理类方法。

```kotlin
@RouterDelegate
class AccountService {
  	constructor() {}
    @RouterDelegateConstructor
    constructor(context: Context) {}
    @RouterDelegateMethod
    fun login(username: String, password: String): User? {
      	// do something
        return null
    }
}
```

在其它无依赖的Module或者BaseModule都可用直接使用生成的代理类调用

```kotlin
val accountServiceDelegate = GDelegateCenter.AccountService(context)
val user = accountServiceDelegate.login("taoweiji","123456")
```

