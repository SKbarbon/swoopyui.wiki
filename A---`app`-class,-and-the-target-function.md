## `app` class
To start, you need to understand how the app works.

To make swiftUI app start, you need to create a target function and import the `app` class.

The `app` class is the class that will manage all the app, both back-end and front-end. Its starts the host and the client app.

when you call the `app` class, you need to give it a function, we call it the `target` function. The `target` function is called to give you as a developer user the control over the main view and the main view sub-views. Using the `target` function you will tell the `host` what to do with the swiftUI client app.

## usage

This is an example usage:

```python
import swoopyui # step1: import the package.

def main (view:swoopyui.View): # step2: set the target function.
    pass

swoopyui.app(main) # step3: call the app class and give it your target function.
```