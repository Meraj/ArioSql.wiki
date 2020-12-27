Step one :
Add it in your root build.gradle at the end of repositories:
```gradle
allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
```
Step Two : 
```gradle
dependencies {
	        implementation 'com.github.MerajV:AndroidQueryBuilder:v0.3.22'
             }
```