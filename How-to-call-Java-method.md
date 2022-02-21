This is how the syntax for calling a Java method looks like:
``` cpp
AndroidNativeUtils::CallJavaStaticMethod<RETURN_TYPE>(CLASS_NAME, METHOD_NAME, ARGUMENTS);
```
Where
* **RETURN_TYPE** – return type
* **CLASS_NAME** – Java class name
* **METHOD_NAME** – Java method name
* **ARGUMENTS** – arguments to pass ([list of supported arguments](https://github.com/gtreshchev/AndroidNative/wiki/List-of-supported-arguments))

## Specific example

Let's say we have a simple method in Java to concatenate two strings (in StringOperations.java file):
``` java
@Keep
public class StringOperations {
    @Keep
    public static String ConcatenateStrings(String Str1, String Str2)
    {
        String ReturnString = Str1 + Str2;
        return ReturnString;
    }
}
```

To call this method, use the following C++ code:
``` cpp
FString Str1 = TEXT("String 1");
FString Str2 = TEXT("String 2");
FString ConcatenatedString = AndroidNativeUtils::CallJavaStaticMethod<FString>("com/Plugins/AndroidNative/StringOperations", "ConcatenateStrings", Str1, Str2);
```