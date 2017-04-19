PasscodeView supports different key shapes to match your application theme. There are three different shapes available in the SDK itself. You can also build your own key shapes.

### Features:
- Easy to customize
- Supports different locale. ([*Guide*](https://github.com/kevalpatel2106/PasscodeView/wiki/Add-localized-key-names))
- An application can create its own key shape. 

## 1. How to use Round keys? 
```java
mPinView.setKey(new RoundKey.Builder(mPinView)
                .setKeyPadding(R.dimen.key_padding)               //Padding arround the key. More padding means small key size.
                .setKeyStrokeColorResource(R.color.colorAccent)   //Color of the stroke of round key
                .setKeyStrokeWidth(R.dimen.key_stroke_width)      //Width of the stroke
                .setKeyTextColorResource(R.color.colorAccent)     //Key text color.
                .setKeyTextSize(R.dimen.key_text_size)            //Siz of the numbers in key
                .build());
```

## 2. How to use Rectangle keys? 
```java
mPinView.setKey(new RectKey.Builder(mPinView)
                .setKeyPadding(R.dimen.key_padding)               //Padding arround the key. More padding means small key size.
                .setKeyStrokeColorResource(R.color.colorAccent)   //Color of the stroke of round key
                .setKeyStrokeWidth(R.dimen.key_stroke_width)      //Width of the stroke
                .setKeyTextColorResource(R.color.colorAccent)     //Key text color.
                .setKeyTextSize(R.dimen.key_text_size)            //Siz of the numbers in key
                .build());
```

## 3. How to use Square keys? 
```java
mPinView.setKey(new SquareKey.Builder(mPinView)
                .setKeyPadding(R.dimen.key_padding)               //Padding arround the key. More padding means small key size.
                .setKeyStrokeColorResource(R.color.colorAccent)   //Color of the stroke of round key
                .setKeyStrokeWidth(R.dimen.key_stroke_width)      //Width of the stroke
                .setKeyTextColorResource(R.color.colorAccent)     //Key text color.
                .setKeyTextSize(R.dimen.key_text_size)            //Siz of the numbers in key
                .build());
```

***

### Screenshots of imbuilt shapes: 
|Rectangle|Circle|Square|
|:---:|:---:|:---:|
|[[images/rect_key.png]]|[[images/circle_key.png]]|[[images/square_key.png]]|