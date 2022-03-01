A small internal documentation about cheat codes, how to create a cheat code, activate it and check whether it has been activated.

Everything resides in the `cheat_codes.rs` file.

## Data structure 

### Cheat Code structure

A cheat code has the following structure:

```rust
pub struct CheatCode {
    kind: CheatCodeKind,
    rarity: CheatCodeRarity,
    text: String,
    dependencies: Vec<CheatCodeKind>,
}
```

- kind (`CheatCodeKind`): unique identifier to identify a cheat code (useful for dependencies)
- rarity (`CheatCodeRarity`): weight for the random distribution (Mandatory, Common, Rare, Legendary)
- text: Random code generated at the game's start, this is the code the player will type
- dependencies (`Vec<CheatCodeKind>`): a list of (optional) dependencies needed to be able to show the cheat code to the player

### CheatCodeResource

In order to access those cheat codes and interact with their state, a resource is loaded in the main App: `CheatCodeResource`.

To access the content and fonctionality it is a matter of putting the right parameter inside a system:

```rust
fn my_system(cheat_codes_res: Res<CheatCodeResource>) {
    // do something
}
```

This resource gives you some helper functions:

- `get_next_code()`: returns the next code shown to the player (see below)
- `activate_code(text: String)`: tries to active any code from a text, the result is an enum (`CheatCodeActivationResult`) with 3 states:
    - `NotFound`: the code supplied by the user doesn't activate anything
    - `Activated(CheatCodeKind)`: the code identified by CheatCodeKind has been successfully activated
    - `AlreadyActivated(CheatCodeKind)`: the code has already been activated
- `is_code_activated(kind: CheatCodeKind)`: has the code been activated?
- `new()`: build a new resource (useless here) 

## Use cases

### How to create a cheat code

1. Add the new kind in the enum `CheatCodeKind`
2. Insert a new instance of `CheatCode` in the constructor `CheatCodeResource::new` following this template:

```rust
codes.insert(
    CheatCodeKind::DoubleJump,
    CheatCode::new(
        CheatCodeKind::DoubleJump,
        CheatCodeRarity::Common,
        &generate_random_code(CheatCodeRarity::Common),
        vec![CheatCodeKind::Jump],
    ),
);
```

And you are done, the cheat code is available in the registry ready to be used.

### How to pick the next cheat code for the player

As I said before, cheat codes have a rarity ranging from `Mandatory` to `Legendary`.

In order to pick the next cheat code using the rarity as the parameter you just need to call the helper function:

```rust
fn my_system(cheat_codes_res: Res<CheatCodeResource>) {
    let next_code: CheatCodeKind = cheat_codes_res.get_next_code();
}
```

And this is how it works:

1. If there is still cheat codes in the `Mandatory` category, pick one from this category
2. Else grab every cheat code that hasn't been activated
3. Make a random distribution based on the weight of the codes
4. Picks a random kind of code and returns it.

Everything is done under the hood, you just have to call `get_next_code()`.

### How to activate a code

This is done in the terminal, it is just a matter of taking the user input and sending it inside the resource to try to activate a new code:

```rust
fn my_system(user_input: Res<String>, cheat_codes_res: Res<CheatCodeResource>) {
    let result: CheatCodeActivationResult = cheat_codes_res.activate_code(user_input);
}
```

### How to verify whether a code is activated

Let's take the example of the jump. When you press the spacebar you check if the player enabled the right code, if so, jump.

```rust
fn jump_system(
  keyboard: Res<Input<KeyCode>>,
  cheat_codes_res: Res<CheatCodeResource>,
) {
  if keyboard.just_pressend(KeyCode::SpaceBar) {
    // here we check for the cheat code
    if cheat_codes_res.is_code_activated(CheatCodeKind::Jump) {
        // then jump
    }
  }
}
```

## Wrap-up

This is evrything there is to know about creating and using cheat codes inside the game. The `cheat_codes.rs` file [can be found here](https://github.com/TheRealTeamFReSh/Bevy-Jam-1/blob/master/src/cheat_codes.rs), to dig through the source code.