- PinView provides application ability to authenticate it using PIN or fingerprint.

- ### Add `PinView` in your layout file.
  ```java
  <com.kevalpatel.passcodeview.PinView
          android:id="@+id/pin_view"
          android:layout_width="match_parent"
          android:layout_height="match_parent"
          android:layout_below="@id/imageView"
          app:dividerColor="@color/colorPrimaryDark"
          app:fingerprintDefaultText="Scan your finger to unlock application"
          app:fingerprintEnable="true"
          app:fingerprintTextColor="@color/colorAccent"
          app:fingerprintTextSize="@dimen/finger_print_text_size"
          app:titleTextColor="@android:color/white"/>
  ```
  
- ### Set the correct pin code to authenticate the user in your activity/fragment.
  ```java
  @Override
  protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    //....
    //...
          
    PinView pinView = (PinView) findViewById(R.id.pin_view);
    pinView.setCorrectPin(new int[]{1, 2, 3, 4});
    //...
  }
  ```

- ### Set the shape of the key you want to use. 
  - There are three built in key shapes. You can also generate your own key by extending [`Key`](https://github.com/kevalpatel2106/PasscodeView/blob/master/passcodeview/src/main/java/com/kevalpatel/passcodeview/keys/Key.java) class.
    * Round key
    * Rectangle key
    * Square key
  - Here is the example for the round keys.
  ```java
    @Override
    protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);
      //....
      //...
            
      PinView pinView = (PinView) findViewById(R.id.pin_view);
      pinView.setCorrectPin(new int[]{1, 2, 3, 4});
    
      //Build the desired key shape and pass the theme parameters.
      //REQUIRED
      pinView.setKey(new RoundKey.Builder(pinView)
              .setKeyPadding(R.dimen.key_padding)
              .setKeyStrokeColorResource(R.color.colorAccent)
              .setKeyStrokeWidth(R.dimen.key_stroke_width)
              .setKeyTextColorResource(R.color.colorAccent)
              .setKeyTextSize(R.dimen.key_text_size)
              .build());
      
      //...
    }
    ```

- ### Set the shape of the pin indicators you want to use. 
  - There are two built in key shapes. 
    * Round indicator
    * Dot indicator
  - Here is the example for the round indicator. You can learn more about other indicators from [here](https://github.com/kevalpatel2106/PasscodeView/wiki/Indicators).
  ```java
    @Override
    protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);
      //....
      //...
            
      PinView pinView = (PinView) findViewById(R.id.pin_view);
      pinView.setCorrectPin(new int[]{1, 2, 3, 4});
      pinView.setKey(...);
            
      //Build the desired indicator shape and pass the theme attributes.
      //REQUIRED
      pinView.setIndicator(new CircleIndicator.Builder(pinView)
              .setIndicatorRadius(R.dimen.indicator_radius)
              .setIndicatorFilledColorResource(R.color.colorAccent)
              .setIndicatorStrokeColorResource(R.color.colorAccent)
              .setIndicatorStrokeWidth(R.dimen.indicator_stroke_width)
              .build());
      
      //...
    }
    ```

- ### Set key names.
  - Set the texts to display on different keys. This is optional step. If you don't set the key names, by default `PINView` will display English locale digits.
  - If you want to learn more about key name localization visit [here](https://github.com/kevalpatel2106/PasscodeView/wiki/Add-localized-key-names).
  ```java
    @Override
    protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);
      //....
      //...
            
      PinView pinView = (PinView) findViewById(R.id.pin_view);
      pinView.setCorrectPin(new int[]{1, 2, 3, 4});
      pinView.setKey(...);
      pinView.setIndicator(...);
      
      //Set the name of the keys based on your locale.
      //OPTIONAL. If not passed key names will be displayed based on english locale.
      pinView.setKeyNames(new KeyNamesBuilder()
            .setKeyOne(this, R.string.key_1)
            .setKeyTwo(this, R.string.key_2)
            .setKeyThree(this, R.string.key_3)
            .setKeyFour(this, R.string.key_4)
            .setKeyFive(this, R.string.key_5)
            .setKeySix(this, R.string.key_6)
            .setKeySeven(this, R.string.key_7)
            .setKeyEight(this, R.string.key_8)
            .setKeyNine(this, R.string.key_9)
            .setKeyZero(this, R.string.key_0));

      //...
    }
    ```
  
- ### Set callback listener to get callbacks when user is authenticated or authentication fails.
  ```java
    @Override
    protected void onCreate(Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);
      //....
      //...
            
      PinView pinView = (PinView) findViewById(R.id.pin_view);
      pinView.setCorrectPin(new int[]{1, 2, 3, 4});
      pinView.setKey(...);            //REQUIRED
      pinView.setIndicator(...);      //REQUIRED
      pinView.setKeyNames(...)        //OPTIONAL

      pinView.setAuthenticationListener(new AuthenticationListener() {
                 @Override
                 public void onAuthenticationSuccessful() {
                     //User authenticated successfully.
                     //Navigate to next screens.
                 }
     
                 @Override
                 public void onAuthenticationFailed() {
                     //Calls whenever authentication is failed or user is unauthorized.
                     //Do something if you want to handle unauthorized user.
                 }
             });
             
      //...
    }
  ```