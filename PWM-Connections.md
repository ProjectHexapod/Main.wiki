| Joint      | Solenoid  |  Motor Controller Pin | Beaglebone Pin | Beaglebone PWM | PWM path                 | Sym link name |
|------------|-----------|-----------------------|----------------|----------------|--------------------------|---------------|
| Thigh out? | Thigh S2  |  M1 Out 2             | P9.22          | ehrpwm0A       | pwmchip0/pwm0/duty_cycle | pwm_thigh_out |
| Thigh in?  | Thigh S1  |  M1 Out 1             | P9.21          | ehrpwm0B       | pwmchip0/pwm1/duty_cycle | pwm_thigh_in  |
| Knee out?  | Knee S2   |  M2 Out 2             | P8.19          | ehrpwm2A       | pwmchip2/pwm0/duty_cycle | pwm_knee_out  |
| Knee in?   | Knee S1   |  M2 Out 1             | P8.13          | ehrpwm2B       | pwmchip2/pwm1/duty_cycle | pwm_knee_in   |