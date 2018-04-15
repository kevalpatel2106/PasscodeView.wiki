As the name suggests indicators are the view that indicates the digits in the `PINView`.

## States of the indicator:
Indicators have three states. 
1. **Empty:** Whenever the number of pin digits typed is less than the position of that particular indicator, the indicator will show the empty state.
2. **Filled:** Whenever the number of pin digits typed is greater than the position of that particular indicator, the indicator will show the filled state.
3. **Error:** Whenever the user authentication fails, the indicator will have this state.

## Screenshots:

|Static PIN length|Dynamic PIN length|
|:---:|:---:|
|![Static PIN length](/images/indicator-with-static-pin.gif)|![Dynamic PIN length](/images/indicator-with-dynamic-pin.gif)|

# Next:
- [Static vs Dynamic PIN indicator](https://github.com/kevalpatel2106/PasscodeView/wiki/Static-vs-Dynamic-PIN-indicators)
- [Different indicator shapes](https://github.com/kevalpatel2106/PasscodeView/wiki/Different-indicator-shapes)
- [Create custom indicator](https://github.com/kevalpatel2106/PasscodeView/wiki/Custom-indicator)
