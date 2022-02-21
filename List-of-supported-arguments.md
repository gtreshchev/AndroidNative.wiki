Here are the supported Java and C++ types that are automatically converted.

**Java type**|**JNI type**|**C++ type**
:-----:|:-----:|:-----:
boolean|jboolean|bool
boolean[]|jbooleanArray|TArray&lt;bool>
byte|jbyte|uint8
byte[]|jbyteArray|TArray&lt;uint8>
char|jchar|UTF16CHAR
char[]|jcharArray|TArray&lt;UTF16CHAR>
short|jshort|short
short[]|jshortArray|TArray&lt;short>
int|jint|int32
int[]|jintArray|TArray&lt;int32>
long|jlong|long
long[]|jlongArray|TArray&lt;long>
float|jfloat|float
float[]|jfloatArray|TArray&lt;float>
double|jdouble|double
double[]|jdoubleArray|TArray&lt;double>
java.lang.String|jstring|FString
java.lang.String[]|jobjectArray|TArray&lt;FString>
android.app.Activity|jobject|FAndroidGameActivity
java.lang.object|jobject|FCustomJavaArgument