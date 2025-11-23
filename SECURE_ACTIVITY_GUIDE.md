# BaseSecureActivity Overlay & Screenshot Protection Guide

This guide shows how to add a global overlay/tapjacking defense and screenshot blocking to your Android app and how to validate it on a Samsung S24 Ultra without rooting the device.

## Implementation: BaseSecureActivity
1. Create a `BaseSecureActivity` (Java) that all sensitive screens extend.
2. Add the following code:

```java
import android.os.Bundle;
import android.view.MotionEvent;
import androidx.appcompat.app.AppCompatActivity;

public class BaseSecureActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        // Prevent screenshots and screen recording
        getWindow().setFlags(
            android.view.WindowManager.LayoutParams.FLAG_SECURE,
            android.view.WindowManager.LayoutParams.FLAG_SECURE
        );
    }

    @Override
    public boolean dispatchTouchEvent(MotionEvent event) {
        // Ignore touches if an overlay is obscuring the window
        if ((event.getFlags() & MotionEvent.FLAG_WINDOW_IS_OBSCURED) != 0) {
            System.out.println("Blocked touch event due to active overlay!");
            return false;
        }
        // Android 12+ partial overlay detection
        if (android.os.Build.VERSION.SDK_INT >= android.os.Build.VERSION_CODES.S) {
            if ((event.getFlags() & MotionEvent.FLAG_WINDOW_IS_PARTIALLY_OBSCURED) != 0) {
                 System.out.println("Blocked touch event due to partial overlay!");
                 return false;
            }
        }
        return super.dispatchTouchEvent(event);
    }
}
```

3. Update your Activities (e.g., Login, Transfer, Settings) to extend `BaseSecureActivity` instead of `AppCompatActivity`.

## Functional Testing on Samsung S24 Ultra
You can validate the defense using only Play Store apps—no Frida or rooting required.

### 1) Set up the overlay (attacker) simulation
- Install a "Screen Dimmer" or "Blue Light Filter" app from the Google Play Store.
- Enable the filter so an overlay is drawn across the screen (uses `SYSTEM_ALERT_WINDOW`).

### 2) Verify anti-tapjacking behavior
- With the filter active, open a default app (e.g., Calculator) to see normal taps still work.
- Open your app (with `BaseSecureActivity` enabled) and try tapping sensitive buttons.
- **Pass criterion:** Taps are ignored while the overlay is active, indicating overlay flags were detected.

### 3) Verify anti-spying behavior (FLAG_SECURE)
- Open a sensitive screen in your app.
- Attempt a screenshot (Power + Volume Down) or open the Recent Apps view.
- **Pass criterion:** Screenshot is blocked and the app preview appears blank in Recents.

## Checklist
- [ ] `dispatchTouchEvent` override added to `BaseSecureActivity`.
- [ ] `FLAG_SECURE` set in `onCreate`.
- [ ] Overlay app prevents clicking sensitive buttons.
- [ ] Screenshot shortcut blocked inside the app.
