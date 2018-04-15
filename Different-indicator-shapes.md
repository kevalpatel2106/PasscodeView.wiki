## How to set different indicator shapes?

- PasscodeView provides two different shapes of the indicators.
  * Dot
  * Circle ⭕️ 

***

- ## Dot indicator:
  - Prepare the indicator builder.
  ```java
     CircleIndicator.Builder builder =  new DotIndicator.Builder(/* PIN view */)
                    .setIndicatorRadius(/* Radius of the dot */)
                    .setIndicatorFilledColor(/* Color while indicator is filled. */)
                    .setIndicatorEmptyColor(/* Color while indicator is empty. */);
  ```
  - Set the indicator to the `PinView`.
  ```java
      mPinView.setIndicator(builder);
  ```
  - #### Screenshots:
|Authentication Success|Authentication Fail|
|:---:|:---:|
|![Success](/images/indicator_dot_success.gif)|![Fail](/images/indicator_dot_fail.gif)|
|![Success](/images/indicator_dot_success-1.gif)|![Fail](/images/indicator_dot_fail-1.gif)|

- ## Circle indicator:
  - Prepare the indicator builder.
  ```java
     CircleIndicator.Builder builder = new CircleIndicator.Builder(/* PIN view */)
                    .setIndicatorRadius(/* Radius of the cicle */)
                    .setIndicatorFilledColor(/* Color when indicator is filled. */)
                    .setIndicatorStrokeColor(/* Color when indicator is empty. */)
                    .setIndicatorStrokeWidth(/* Thickness of the ring. */);
  ```
  - Set the indicator to the `PinView`.
  ```java
      mPinView.setIndicator(builder);
  ```
  - #### Screenshots:
|Authentication Success|Authentication Fail|
|:---:|:---:|
|![Success](/images/circle_indicator_success.gif)|![Fail](/images/circle_indicator_fail.gif)|

***

#### If you want to make custom indicator visit this guide. 👉 [Create custom indicator wiki](https://github.com/kevalpatel2106/PasscodeView/wiki/Custom-indicator)