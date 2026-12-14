# Projectile Shooting Unit (PSU)

![The finished rover next to its controller](images/card.jpg)

A rover that finds a person's face on camera, keeps its turret pointed at it, and fires foam darts. It never fires by itself: a person presses the trigger.

Built by **Chiranthan G**, an Electronics and Communication student at BMSIT, Bengaluru. It was registered as a college project for a team of four. Photos, videos and the full story: **[chiranthan.tech/psu](https://chiranthan.tech/psu)**

| The finished rover | The controller |
|---|---|
| ![Rover, turret, arm and controller](images/finished.jpg) | ![Controller with a small arm and two joysticks](images/controller.jpg) |
| **The first turret, with darts loaded** | **Both arms being built** |
| ![Turret with two spinning wheels](images/first-turret.jpg) | ![Controller arm on the left, rover arm on the right](images/both-arms.jpg) |

## How it works

1. **Controller (ESP32):** reads two joysticks, two buttons and three potentiometers in a small copy of the arm, and sends them to a laptop over USB.
2. **Laptop (Python):** finds faces with MediaPipe, checks with `face_recognition` that it is the enrolled face, and works out where the turret should point.
3. **One message, 40 times a second:** drive, arm, buttons and turret angles go to the rover in a single UDP packet over Wi-Fi.
4. **Rover (ESP32):** drives the motors through an L298N, and moves the arm and turret servos through a PCA9685.

The packet looks like this:

```
R,<drive>,A,<arm1>,<arm2>,<arm3>,<wheels>,<trigger>,T,<pan>,<tilt>
```

In manual mode, a joystick points the turret instead of the camera.

## What's in this repository

| File | What it does |
|---|---|
| `Arduino/Transmitter/Transmitter.ino` | The controller |
| `Arduino/Receiver/Receiver.ino` | The rover: motors, arm, turret and trigger |
| `Python/TrainFace.py` | Enrols one face and saves it as `my_face.pkl` |
| `Python/main.py` | Camera, tracking, and the messages to the rover |

## Running it

1. In `Receiver.ino`, put in your own Wi-Fi name and password, then upload it to the rover's ESP32. It needs the Adafruit PWM Servo Driver library.
2. Upload `Transmitter.ino` to the controller's ESP32.
3. On the laptop: `pip install opencv-python mediapipe face_recognition customtkinter pillow pyserial`
4. Run `python Python/TrainFace.py` once to enrol your face.
5. In `main.py`, set `RX_IP` to the rover's address and `SERIAL_PORT` to the controller's port, then run it.

Use foam darts only, never point it at anyone's face when the wheels are spinning, and enrol only people who have agreed to it.

## Parts

Two ESP32s, a camera, PCA9685 servo driver, L298N motor driver, four geared motors, pan and tilt servos, arm servos, joysticks, potentiometers, two small motors with wheels for the launcher.

## About the builder

Chiranthan G (Chiru) builds robots and drones, and founded [HoverParcel](https://hoverparcel.in), a parcel-delivery drone. Website: [chiranthan.tech](https://chiranthan.tech). LinkedIn: [chiru2005](https://www.linkedin.com/in/chiru2005/).
