| Joint        | Solenoid  | Wire Color |  Motor Controller Pin | Beaglebone Pin | Beaglebone PWM | PWM path                 | Sym link name     |
|--------------|-----------|------------|-----------------------|----------------|----------------|--------------------------|-------------------|
| Thigh down   | Thigh S2  | Green      |  M1 Out 2             | P9.22          | ehrpwm0A       | pwmchip0/pwm1/duty_cycle | pwm_thigh_down    |
| Thigh up     | Thigh S1  | Black      |  M1 Out 1             | P9.21          | ehrpwm0B       | pwmchip0/pwm0/duty_cycle | pwm_thigh_up      |
| Knee retract | Knee S2   | Green      |  M2 Out 2             | P8.19          | ehrpwm2A       | pwmchip2/pwm0/duty_cycle | pwm_knee_retract  |
| Knee extend  | Knee S1   | Black      |  M2 Out 1             | P8.13          | ehrpwm2B       | pwmchip2/pwm1/duty_cycle | pwm_knee_extend   |