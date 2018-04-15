As the name suggests indicators are the view that indicates the digits in the `PINView`.

## States of the indicator:
Indicators have three states. 
1. **Empty:** Whenever the number of pin digits typed is less than the position of that particular indicator, the indicator will show the empty state.
2. **Filled:** Whenever the number of pin digits typed is greater than the position of that particular indicator, the indicator will show the filled state.
3. **Error:** Whenever the user authentication fails, the indicator will have this state.

## Static vs Dynamic PIN length:
- Starting from version 2.0, PasscodeView supports the dynamic length of the PIN. 
- If the length is dynamic, there won't be any *empty* indicator in the view. As the user enters the PIN, new *filled* indicators will be added to the view.
 - If the PIN length is set, `PINView` will display the *empty* indicators. As the user enters the PIN digit, these empty indicators will be converted to *filled* state.


### Built-in indicator shapes:
* Dots Indicator
* Circle Indicator