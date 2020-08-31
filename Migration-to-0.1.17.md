In 0.1.17 I modified internal structure of framework. 

I made it for new cool features. One great thing will be added in a nearest future ;)

So, what you will need to do to upgrade a version.

## 1. Imports

**ViewActionConfig**

0.1.16 `import com.atiurin.espressopageobject.core.action.ViewActionConfig` 

0.1.17 `import com.atiurin.espressopageobject.core.espresso.action.ViewActionConfig`

**ViewAssertionConfig**

0.1.16 `import com.atiurin.espressopageobject.core.assertion.ViewAssertionConfig`

0.1.17 `import com.atiurin.espressopageobject.core.espresso.assertion.ViewAssertionConfig`

**ViewAssertionLifecycle**

0.1.16 `import com.atiurin.espressopageobject.core.assertion.ViewAssertionLifecycle`

0.1.17 `import com.atiurin.espressopageobject.core.espresso.assertion.ViewAssertionLifecycle`

**ViewActionLifecycle**

0.1.16 `import com.atiurin.espressopageobject.core.action.ViewActionLifecycle`

0.1.17 `import com.atiurin.espressopageobject.core.espresso.action.ViewActionLifecycle`

## 2. LifecycleListener

**LifecycleListener** interface was upgraded.  So all implementations of **AbstractLifecycleListener** class should be changed.

Now it provides much more information then earlier. it's a small payment for a great possibility :)