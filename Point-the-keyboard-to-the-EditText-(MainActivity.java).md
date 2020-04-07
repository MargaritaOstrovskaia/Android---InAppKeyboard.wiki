Previous: [Add the Keyboard Java file](https://github.com/MargaritaOstrovskaia/Android---InAppKeyboard/wiki/Add-the-Keyboard-Java-file-(MyKeyboard.java))

For system keyboards, Android uses an `InputMethodManager` to point the keyboard to the focused `EditText`. In this example, the activity will take its place by providing the link from the `EditText` to our custom keyboard to.

Since we aren't using the system keyboard, we need to disable it to keep it from popping up when we touch the `EditText`. Second, we need to get the `InputConnection` from the `EditText` and give it to our keyboard.

Declare global variable:
```java
   MyKeyboard keyboard;
```
Add in `onCreate` method:
```java
        EditText editTextSoft = (EditText) findViewById(R.id.editTextSoft);
        // prevent system keyboard from appearing when EditText is tapped
        editTextSoft.setRawInputType(InputType.TYPE_CLASS_TEXT);
        editTextSoft.setTextIsSelectable(true);

        keyboard = (MyKeyboard) findViewById(R.id.keyboard);
        // pass the InputConnection from the EditText to the keyboard
        InputConnection ic = editTextSoft.onCreateInputConnection(new EditorInfo());
        keyboard.setInputConnection(ic);
        keyboard.setVisibility(View.INVISIBLE);

        editTextSoft.setOnFocusChangeListener(new View.OnFocusChangeListener() {
            @Override
            public void onFocusChange(View v, boolean hasFocus) {
                if(hasFocus)
                    keyboard.setVisibility(View.VISIBLE);
                else
                    keyboard.setVisibility(View.INVISIBLE);
            }
        });
        editTextSoft.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                keyboard.setVisibility(View.VISIBLE);
            }
        });
```
[How hide/show system keyboard](https://github.com/MargaritaOstrovskaia/Android---InAppKeyboard/wiki/Hide-Show-system-Keyboard)

[Hide keyboard when you click on empty activity area](https://github.com/MargaritaOstrovskaia/Android---InAppKeyboard/wiki/Click-event-on-empty-activity-area)

Full `MainActivity.java` file [here](https://github.com/MargaritaOstrovskaia/Android---InAppKeyboard/wiki/MainActivity.java)

