# Overview

**BMapper** provides a structured and extensible way to bind controller buttons (and button combinations) to actions. It supports:

* Single-button keybinds
* Modifier (action-key) combinations (e.g. `L1 + A`)
* `onPress`, `onHold`, and `onRelease` callbacks
* Optional task-based execution
* Categorized keybind IDs for debugging and introspection

The system is composed of two primary components:

* `ButtonHandler` – runtime manager and polling loop
* `KeybindBuilder` – fluent API for defining keybinds

---

# Core Concepts

## Keybind Lifecycle

Each keybind progresses through three states, evaluated every polling cycle (`ButtonHandler::delay`):

* **onPress** – fired once when the button transitions from not pressed to pressed
* **onHold** – fired repeatedly while the button remains held across consecutive polling cycles
* **onRelease** – fired once when the button transitions from pressed to not pressed

Internally, the lifecycle works as follows:

1. On the first poll where the button is detected as pressed:
   * `onPress` is executed

2. On subsequent polls where the button is still pressed:
   * `onHold` is executed every cycle

3. On the first poll where the button is no longer pressed:
   * `onRelease` is executed

This means `onHold` is **not delayed by a timer** beyond the polling interval. Its repeat rate is directly controlled by `ButtonHandler::setDelay()`.

State tracking is handled internally using:

```cpp
struct keybind_state {
    bool isPressed;
    bool wasPressed;
    bool isHeld;
};
```

---

# Keybind Actions

Each keybind can define up to three callbacks:

```cpp
struct keybind_actions_s {
    keybind_method_t onPress;
    keybind_method_t onHold;
    keybind_method_t onRelease;

    bool onPressTask;
    bool onHoldTask;
    bool onReleaseTask;
};
```

* Callbacks are `std::function<void()>`
* Each callback may optionally be executed inside a `pros::Task`

> If a callback is `nullptr`, it is skipped.

---

# ButtonHandler

## Purpose

`ButtonHandler` owns all registered keybinds and runs a polling task that:

1. Reads controller state
2. Updates keybind state machines
3. Executes appropriate callbacks

## Construction

```cpp
pros::Controller master(pros::E_CONTROLLER_MASTER);
BMapper::ButtonHandler handler(master);
```

---

## Starting and Stopping

```cpp
handler.start();
handler.stop();
```

* `start()` launches a background task
* `stop()` cleanly exits the loop

---

## Polling Delay

```cpp
handler.setDelay(10);   // milliseconds
int delay = handler.getDelay();
```

This controls how often button states are sampled.

---

## Resetting State

```cpp
handler.reset();
```

Clears all registered keybinds and internal tracking data.

---

# KeybindBuilder

## Purpose

`KeybindBuilder` provides a fluent API for defining keybinds. Keybinds are **automatically applied** when the builder is destroyed unless `apply()` is called explicitly.

## Basic Usage

```cpp
handler.bind(pros::E_CONTROLLER_DIGITAL_L1)
    .onPress([]() {
        // action
    })
    .onHold([]() {
        // action
    })
    .onRelease([]() {
        // action
    });
```

---

## Modifier (Action-Key) Binds

```cpp
handler.bind(pros::E_CONTROLLER_DIGITAL_L1, pros::E_CONTROLLER_DIGITAL_A)
    .onPress([]() {
        // L1 + A pressed
    });
```

* Modifier must be held **simultaneously** with the main key
* Normal keybinds are suppressed while the modifier is active

---

## Categories

Keybinds can be grouped using categories:

```cpp
handler.bind(pros::E_CONTROLLER_DIGITAL_X)
    .setCategory("Drive")
    .onPress([]() {
        // drive action
    });
```

Categories are reflected in generated keybind IDs.

---

## Explicit Apply

```cpp
handler.bind(pros::E_CONTROLLER_DIGITAL_B)
    .onPress([]() {
        // action
    })
    .apply();
```

If `apply()` is not called, the keybind is registered in the destructor.

---

# Keybind IDs

Each keybind is assigned a unique ID at registration time:

* **Single key:**

  ```
  Category/L1
  ```
* **Modifier key:**

  ```
  Category/L1-A
  ```

These IDs are used for logging and introspection.

You can retrieve all registered IDs:

```cpp
std::set<std::string> ids = handler.getKeybindIds();
```

---

# Execution Model

Callbacks are executed via:

```cpp
void executeAction(
    const std::string& name,
    const std::string& id,
    keybind_method_t action,
    bool runAsTask
);
```

* If `runAsTask` is `true`, the callback is wrapped in `pros::Task`
* Otherwise, it runs inline in the polling task

---

# Internal Behavior Notes

* Modifier keybinds take priority over normal keybinds
* Releasing a modifier can trigger a deferred `onPress` for the base key
* Button states are updated **before** execution each cycle

---

# Recommended Usage Pattern

```cpp
static pros::Controller master(pros::E_CONTROLLER_MASTER);
static BMapper::ButtonHandler buttons(master);

void initialize() {
    buttons.bind(pros::E_CONTROLLER_DIGITAL_L1)
        .setCategory("Intake")
        .onPress(startIntake)
        .onRelease(stopIntake);

    buttons.bind(pros::E_CONTROLLER_DIGITAL_L1, pros::E_CONTROLLER_DIGITAL_A)
        .setCategory("Intake")
        .onPress(reverseIntake);
}

void opcontrol() {
    buttons.start();
}
```

# Example
```cpp
static BMapper::ButtonHandler buttons(master);
static pros::Controller master(pros::E_CONTROLLER_MASTER);
static pros::Motor lift_motor(1);

namespace lift {
    void up() {
        lift_motor.move(127);
    }

    void down() {
        lift_motor.move(127);
    }

    void stop() {
        lift_motor.move(0);
    }
}

void initialize() {
    PROSLogger::Manager::setLevel(PROSLogger::LogLevel::DEBUG);

    // Lift up
    buttons.bind(pros::E_CONTROLLER_DIGITAL_R1)
        .setCategory("Lift")
        .onPress(lift::up)
        .onRelease(lift::stop);

    // Lift Toggle up
    buttons.bind(pros::E_CONTROLLER_DIGITAL_R1, pros::E_CONTROLLER_DIGITAL_A)
        .setCategory("Lift")
        .onPress(lift::up);

    // Lift down
    buttons.bind(pros::E_CONTROLLER_DIGITAL_R2)
        .setCategory("Lift")
        .onPress(lift::down)
        .onRelease(lift::stop);

    // Lift Toggle down
    buttons.bind(pros::E_CONTROLLER_DIGITAL_R2, pros::E_CONTROLLER_DIGITAL_A)
        .setCategory("Lift")
        .onPress(lift::down);
}

void opcontrol() {
    buttons.start();
}
```
