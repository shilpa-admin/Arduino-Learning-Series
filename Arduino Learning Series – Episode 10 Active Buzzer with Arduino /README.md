
# Arduino Learning Series – Episode 10
## Active Buzzer with Arduino
### Part 1: ON/OFF Control | Part 2: Pushbutton Control using INPUT_PULLUP

**Aariv Technologies – Build your Tech Skills**

## 1. Objective

In this episode, we learn how to interface an Active Buzzer with Arduino Uno through two experiments:

1. Controlling an active buzzer using digital ON/OFF signals from Arduino.
2. Controlling an active buzzer using a pushbutton with the internal pull-up resistor.

## 2. Components Required

- Arduino Uno
- Active Buzzer
- Pushbutton
- Breadboard
- Jumper Wires
- USB Cable

---

## 3. Experiment 1 – Active Buzzer ON/OFF Control

### Circuit Connections

| Active Buzzer | Arduino Uno |
|---|---|
| Positive (+) | Digital Pin 8 |
| Negative (-) | GND |

### Program File

`Active_Buzzer_ON_OFF.ino`

### Working Principle

An active buzzer consists of an internal oscillator that generates sound when a suitable DC voltage is applied.

In this experiment, Arduino sends HIGH and LOW digital signals to control the buzzer.

- HIGH signal – Buzzer ON
- LOW signal – Buzzer OFF

### Expected Output

1. The buzzer turns ON for one second.
2. The buzzer turns OFF for one second.
3. The ON/OFF operation repeats continuously.

---

## 4. Experiment 2 – Active Buzzer Control Using Pushbutton

In this experiment, we control the active buzzer using a pushbutton connected to Arduino Uno.

We use the `INPUT_PULLUP` configuration to enable the Arduino's internal pull-up resistor.

### Circuit Connections

| Component | Arduino Uno |
|---|---|
| Buzzer Positive (+) | Digital Pin 8 |
| Buzzer Negative (-) | GND |
| Pushbutton Terminal 1 | Digital Pin 2 |
| Pushbutton Terminal 2 | GND |

**Note:** No external pull-up resistor is required because we are using the Arduino's internal pull-up resistor.

### Program File

`Active_Buzzer_Pushbutton.ino`

### Understanding INPUT_PULLUP

When `INPUT_PULLUP` is enabled, the digital input normally remains HIGH.

When the pushbutton is pressed, the input gets connected to GND and reads LOW.

| Pushbutton Condition | Digital Input | Buzzer |
|---|---|---|
| Released | HIGH | OFF |
| Pressed | LOW | ON |

### Working Principle

1. Arduino continuously reads the pushbutton state using `digitalRead()`.
2. When the pushbutton is pressed, the input reads LOW.
3. Arduino sends a HIGH signal to the buzzer, turning it ON.
4. When the pushbutton is released, the input reads HIGH.
5. Arduino sends a LOW signal to the buzzer, turning it OFF.

### Expected Output

- Press and hold the pushbutton – Buzzer turns ON.
- Release the pushbutton – Buzzer turns OFF.

---

## 5. Active Buzzer – Working Principle

An active buzzer contains an internal oscillator and produces sound when supplied with its specified DC operating voltage.

Unlike a passive buzzer, an active buzzer does not require an external frequency signal for basic sound generation.

In this experiment, we use digital output signals from Arduino to control the buzzer.

## 6. Learning Outcomes

After completing this experiment, students will understand:

1. Working principle of an active buzzer.
2. Interfacing an active buzzer with Arduino Uno.
3. Digital output control using HIGH and LOW signals.
4. Pushbutton interfacing with Arduino.
5. Working of the `INPUT_PULLUP` configuration.
6. Digital input reading using `digitalRead()`.

## 7. Hardware Precautions

- Check the buzzer's operating voltage before connecting it.
- Observe the positive and negative terminals.
- Ensure proper GND connections.
- Check the current requirement before powering the buzzer directly from an Arduino digital pin. Use a suitable transistor driver if required.

---

**Aariv Technologies**

*Build your Tech Skills*

Arduino Learning Series – Episode 10
