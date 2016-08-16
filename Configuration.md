# GTAlertBar configuration

GTAlerBar is designed to be highly configurable.

Each bar has it's own set of options. Meaning you can have two bars on screen
with different options.

## General Options `GTAlerBarOptions`

### Bar Image `image`

Required: **No**  
Type: **UIImage**  
Default: **Nil**

An optional image to inclue in the alert bar. You can provide your own image or
use one of the four FontAwesome icons included with the manager.

#### Using your own image

```swift
let options = GTAlertBarOptions()
options.image = UIImage(named: "myImage.png")
```

#### Using a present image

```swift
let options = GTAlertBarOptions()
// Chose from one of the following four
options.image = GTAlertBarImage.exclamation
options.image = GTAlertBarImage.info
options.image = GTAlertBarImage.caution
options.image = GTAlertBarImage.check
```

### Dismiss After `dismissAfter`

Required: **Yes**  
Type: **NSTimeInterval**  
Default: **2.0**

Automatically dismiss the bar after the specified amount of seconds. Use `0.0`
to never dismiss the bar automatically.

### Tap to Dismiss `tapToDismiss`

Required: **Yes**  
Type: **Bool**  
Default: **true**

Dismiss the bar if the user taps on it.

## Color Options `GTAlertBarColors`

### Background color `background`

Required: **Yes**  
Type: **UIColor**  
Default: **blackColor**

The background color of the bar itself.

### Image tint `image`

Required: **Yes**  
Type: **UIColor**  
Default: **whiteColor**

The tint color of the image.

### Title label color `title`

Required: **Yes**  
Type: **UIColor**  
Default: **whiteColor**

The text color for the title label.

### Body label color `body`

Required: **Yes**  
Type: **UIColor**  
Default: **whiteColor**

The text color for the body label.

## Callbacks `GTAlertBarCallbacks`

### User tapped on bar `userTappedOnBar`

Required: **No**  
Type: **`(bar: GTAlertBar) -> (Void)`**  
Default: **Nil**

Called when the user tapped on the bar. The "tapToDismiss" setting has no affect on this callback.

```swift
let options = GTAlertBarOptions()
options.callbacks.userTappedOnBar = { (bar: GTAlertBar) in return
    print("User tapped on bar")
}
```

### Bar fully presented `barPresented`

Required: **No**  
Type: **`(bar: GTAlertBar) -> (Void)`**  
Default: **Nil**

Called when the bar was presented, after any animations have completed

```swift
let options = GTAlertBarOptions()
options.callbacks.barPresented = { (bar: GTAlertBar) in return
    print("Bar was presented")
}
```

### Bar fully dismissed `barDismissed`

Required: **No**  
Type: **`(bar: GTAlertBar, userDismissed: Bool) -> (Void)`**  
Default: **Nil**

Called when the bar was dismissed, after any animations have completed

```swift
let options = GTAlertBarOptions()
options.callbacks.userTappedOnBar = { (bar: GTAlertBar, userDismissed: Bool) in return
    print("Bar was dismissed")
}
```

## Animation Options `GTAlerBarAnimations`

### Slide animations `enabled`

Required: **Yes**  
Type: **Bool**  
Default: **true**

Should the view slide down & up

### Fade animations `fade`

Required: **Yes**  
Type: **Bool**  
Default: **false**

Should the view fade in & out

### Animation duration `duration`

Required: **Yes**  
Type: **NSTimeInterval**  
Default: **0.2**

The duration of the animation

## Size Options `GTAlerBarSize`

### Bar base height `baseHeight`

Required: **Yes**  
Type: **CGFloat**  
Default: **50.0**

The base height of the bar. Will increase based off of the value `padding`.

### Bar width `width`

Required: **No**  
Type: **CGFloat**  
Default: **Nil**

Optional width of the bar. Will use the full screen width if not specified.

### Element padding `padding`

Required: **Yes**  
Type: **CGFloat**  
Default: **5**

Padding between elements of the bar. Will affect bar height.