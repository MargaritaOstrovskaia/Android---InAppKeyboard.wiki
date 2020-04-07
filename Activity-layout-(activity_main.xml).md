Previous: [putting all of our keyboard code into a single view](https://github.com/MargaritaOstrovskaia/Android---InAppKeyboard/wiki/Keyboard-layout-(keyboard.xml))

It take custom keyboard code from `keyboard.xml`
```xml
    <com.ostrov.inappkeyboard.MyKeyboard
        android:id="@+id/keyboard"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:layout_alignParentBottom="true"/>
```
Add custom keyboard to activity_main.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/layout_main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    //-------------skipped extra code-------------//

    <EditText
        android:id="@+id/editTextSoft"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:background="#EBC9F1"
        android:layout_margin="10dp"
        android:padding="5dp"
        android:hint="in-app keyboard"
        android:layout_below="@id/editTextTemp"/>

    <com.ostrov.inappkeyboard.MyKeyboard
        android:id="@+id/keyboard"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:layout_alignParentBottom="true"/>

</RelativeLayout>
```
Next: [Add the Keyboard Java file](https://github.com/MargaritaOstrovskaia/Android---InAppKeyboard/wiki/Add-the-Keyboard-Java-file-(MyKeyboard.java))