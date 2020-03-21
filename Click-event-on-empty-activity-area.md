1. In activity_main.xml, give some id to the root layout.
```xml
<RelativeLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/layout_main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

</RelativeLayout>
```
Then in onCreate() of MainActivity, you will have to do the following:
```java
   RelativeLayout layout = findViewById(R.id.layout_main);
   layout.setOnClickListener(new View.OnClickListener() {
      @Override
      public void onClick(View v) {
         hideSystemKeyboard(v);
      }
   });
```
```java
public void hideSystemKeyboard(View view){
        InputMethodManager imm =(InputMethodManager)getSystemService(Context.INPUT_METHOD_SERVICE);
        imm.hideSoftInputFromWindow(view.getWindowToken(), 0);
    }
```