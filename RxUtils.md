[![](https://jitpack.io/v/jakepurple13/HelpfulTools.svg)](https://jitpack.io/#jakepurple13/HelpfulTools)
```gradle
implementation 'com.github.jakepurple13.HelpfulTools:rxutils:{version}'
```

# [RxUtils](https://github.com/jakepurple13/HelpfulTools/blob/master/rxutils/src/main/java/com/programmersbox/rxutils/RxUtils.kt)

To use:
```kotlin
val publish = PublishSubject.create<String>()
publish
    .ioMain()
    .doOnError { println(it) }
    .doOnComplete { println("Done") }
    .subscribe { println(it) }
publish("Hello")
publish.onNext("World")
publish()
publish(Throwable("Error!"))
```