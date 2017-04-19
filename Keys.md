# What is key?
- Key is the small button in the `PinView`. Those keys togeather as a numeric keyboard to enter the PIN code in the `PinView`.
- The shape and theme of the key are customizable. You can use a different shape of the key provided in SDK or you can create your own shape for the key.

# How to set up?
- You have to set the key before initializing the `PinView`. The best place to set key is the `onCreate()` of your activity or `onCreateView()` of your fragment.
- Here is the simplest to set the key.
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    //...
    //...

    //Build the desired key shape and pass the theme parameters.
    //REQUIRED
    mPinView.setKey(...)
}
```

# Next:
- [How to set different key shapes?](https://github.com/kevalpatel2106/PasscodeView/wiki/Diffrent-Key-Shapes)
- [How to set different names of key based on locale?](https://github.com/kevalpatel2106/PasscodeView/wiki/Add-localized-key-names)