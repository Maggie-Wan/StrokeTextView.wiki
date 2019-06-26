##Preview

## Gradle：

Add it in your root build.gradle at the end of repositories:

	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}


 Add the dependency

	dependencies {
	        implementation 'com.github.Maggie-Wan:StrokTextView:v1.0'
	}

## Usage：
`<com.maggie.stroketextviewlibrary.StrokeTextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello Android!"
        android:textSize="40sp"
        android:textColor="#00BCD4"
**        app:stroke="20.0"**
        **app:strokeColor="#F44336"**
        android:paddingBottom="20dp"/>`