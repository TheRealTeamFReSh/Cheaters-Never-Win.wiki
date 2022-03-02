# Result

Let's start with the result, I'm pressing Ctrl+T in this debug version to trigger the notification.

![toast animation](https://media.discordapp.net/attachments/879281766387572796/948512625606656060/ezgif.com-gif-maker7.gif?width=832&height=468)

# How does it work under the hood

The toast is hidden above the screen. When an toast event is read, the toast plugin creates a new animation with the correct showing duration. This animation is sent to the animator, which rewinds and thus we have a working toast animation!

Here is the `ShowToast` event structure:

```rust
struct ShowToast {
    value: String,
    duration: Duration,
}
```

It is straightforward, using `value` as the text to show and `duration` for the delay between the opening animation and the closing animation.

# How to show a toast from code

First thing is to import the event structure: 

```rust
use crate::toast::ShowToast;
```

Then in your system, just send an event using the `EventWriter` component:

```rust
fn say_hi(
  mut toast_writer: EventWriter<ShowToast>,
  keyboard: Res<Input<KeyCode>>,
) {
    if keyboard.just_pressed(KeyCode::Return) {
        toast_writer.send(ShowToast {
            value: "Hi, mom!".to_string(),
            duration: Duration::from_secs(2),
        });
    }
}
```

When pressing the Return key, a toast notification will show "Hi, mom!" for 2 seconds. That's it 😄 enjoy!