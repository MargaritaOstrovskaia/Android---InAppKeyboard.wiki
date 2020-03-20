Add in `onCreate` method:
```java
        EditText editTextSystem = (EditText) findViewById(R.id.editTextSystem);
        editTextSystem.setOnFocusChangeListener(new View.OnFocusChangeListener() {
            @Override
            public void onFocusChange(View v, boolean hasFocus) {
                if(hasFocus)
                    showSystemKeyboard(v);
                else
                    hideSystemKeyboard(v);
            }
        });
```
Add 2 methods:
```java
    public void showSystemKeyboard(View view){
        if(view.requestFocus()){
            InputMethodManager imm =(InputMethodManager) getSystemService(Context.INPUT_METHOD_SERVICE);
            imm.showSoftInput(view,InputMethodManager.SHOW_IMPLICIT);
        }
    }
```
```java
    public void hideSystemKeyboard(View view){
        InputMethodManager imm =(InputMethodManager)getSystemService(Context.INPUT_METHOD_SERVICE);
        imm.hideSoftInputFromWindow(view.getWindowToken(), 0);
    }
```