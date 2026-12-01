# GuanTrain

GuanTrain is a differential-drive library for VEX V5. It provides driver control, point and pose moves, timed trajectory followers, and optional EKF localization.

## Install in a PROS project

Use PROS kernel 4.2.1 or later in the 4.x series and a C++20 or newer toolchain. In the folder containing your project's `project.pros`, register the depot once and install the template.

```sh
pros conduct add-depot GuanTrain https://raw.githubusercontent.com/RandomPerson5571/guantrain/depot/stable.json
pros conduct apply GuanTrain@0.1.0
pros make
```

Include `guantrain/api.hpp` in your robot code. [GuanTrain beginner guide](https://randomperson5571.github.io/VexRobotics/tutorials/guantrain/)
