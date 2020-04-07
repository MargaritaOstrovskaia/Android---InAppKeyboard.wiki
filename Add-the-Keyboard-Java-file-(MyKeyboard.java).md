Previous: [Create Activity layout](https://github.com/MargaritaOstrovskaia/Android---InAppKeyboard/wiki/Activity-layout-(activity_main.xml))

Add a new Java file called `MyKeyboard.java`.
<br>This custom keyboard view uses an `InputConnection`, which mimics the way a system keyboard communicates with an `EditText`.</br>

`MyKeyboard.java`
```java
public class MyKeyboard extends LinearLayout implements View.OnClickListener {

    // constructors
    public MyKeyboard(Context context) {
        this(context, null, 0);
    }

    public MyKeyboard(Context context, AttributeSet attrs) {
        this(context, attrs, 0);
    }

    public MyKeyboard(Context context, AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);
        init(context, attrs);
    }

    // keyboard keys (buttons)
    private Button mButton1;
    private Button mButton2;
    //-------------skipped extra code-------------//
    private Button mButtonDelete;
    private Button mButtonEnter;
    private Button mButtonClear;

    // This will map the button resource id to the String value that we want to
    // input when that button is clicked.
    SparseArray<String> keyValues = new SparseArray<>();

    // Our communication link to the EditText
    InputConnection inputConnection;

    private void init(Context context, AttributeSet attrs) {

        // initialize buttons
        LayoutInflater.from(context).inflate(R.layout.keyboard, this, true);
        mButton1 = (Button) findViewById(R.id.button_1);
        mButton2 = (Button) findViewById(R.id.button_2);
        //-------------skipped extra code-------------//
        mButtonDelete = (Button) findViewById(R.id.button_delete);
        mButtonEnter = (Button) findViewById(R.id.button_enter);
        mButtonClear = (Button) findViewById(R.id.button_clear);

        // set button click listeners
        mButton1.setOnClickListener(this);
        mButton2.setOnClickListener(this);
        //-------------skipped extra code-------------//
        mButtonDelete.setOnClickListener(this);
        mButtonEnter.setOnClickListener(this);
        mButtonClear.setOnClickListener(this);

        // map buttons IDs to input strings
        keyValues.put(R.id.button_1, "1");
        keyValues.put(R.id.button_2, "2");
        //-------------skipped extra code-------------//
        keyValues.put(R.id.button_enter, "\n");
    }

    @Override
    public void onClick(View v) {
        // do nothing if the InputConnection has not been set yet
        if (inputConnection == null)
            return;

        // Delete text or input key value
        // All communication goes through the InputConnection
        if (v.getId() == R.id.button_delete) {
            CharSequence selectedText = inputConnection.getSelectedText(0);
            if (TextUtils.isEmpty(selectedText)) {
                // delete previous character
                inputConnection.deleteSurroundingText(1, 0);
            } else {
                // delete the selection
                inputConnection.commitText("", 1);
            }
        } else if (v.getId() == R.id.button_clear)
            clear();
        else {
            // add new characters in text
            String value = keyValues.get(v.getId());
            inputConnection.commitText(value, 1);
        }
        // close keyboard
        //this.setVisibility(INVISIBLE);
    }

    // Delete all characters
    private void clear() {
        CharSequence currentText = inputConnection
                .getExtractedText(new ExtractedTextRequest(), 0).text;
        CharSequence beforeCursorText = inputConnection
                .getTextBeforeCursor(currentText.length(), 0);
        CharSequence afterCursorText = inputConnection
                .getTextAfterCursor(currentText.length(), 0);
        inputConnection.deleteSurroundingText(beforeCursorText.length(), afterCursorText.length());
    }

    // The activity (or some parent or controller) must give us
    // a reference to the current EditText's InputConnection
    public void setInputConnection(InputConnection ic) {
        this.inputConnection = ic;
    }
}
```
Next: [Point the keyboard to the EditText](https://github.com/MargaritaOstrovskaia/Android---InAppKeyboard/wiki/Point-the-keyboard-to-the-EditText-(MainActivity.java))