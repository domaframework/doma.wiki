In this page, we show you how to migrate from Doma 2.29.0 to Doma 2.30.0.

## Change artifact names

Now we provide two artifacts, doma-core and doma-processor.  
Change the dependencies configuration in your Gradle script.

### Using Doma 2.29.0
```groovy
dependencies {
    annotationProcessor "org.seasar.doma:doma:2.29.0"
    implementation "org.seasar.doma:doma:2.29.0"
}
```

### Using Doma 2.30.0
```groovy
dependencies {
    annotationProcessor "org.seasar.doma:doma-processor:2.30.0"
    implementation "org.seasar.doma:doma-core:2.30.0"
}
```