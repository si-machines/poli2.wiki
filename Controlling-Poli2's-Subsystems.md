Most subsystems on Poli2 can be commanded through `rostopic pub` and `rosservice call`. Here we list the topics used to command the different components.

## Pillar
Units are in meters. Range: 0 to 0.4

Topic: `/pillar/command`

## Pan motor
Units are in radians, approximate range is -1.7 to 1.7.

Topic: `/pan_motor/position_controller/command` 

## Tilt motor
Units are in radians, approximate range is 0 to 1.2.

Topic: `/tilt_motor/position_controller/command`

## Ear LEDs
Ear LEDs are commanded by a lightweight service using enumerated bytes. Check the [message definition](https://github.com/si-machines/poli2/blob/master/poli_msgs/srv/LedEar.srv) command meanings.

    rosservice call /led_ear poli_msgs/LedEar DATA

## Eye LEDs
Similarly to the LedEar service, LedEye has a custom [message generation](https://github.com/si-machines/poli2/blob/master/poli_msgs/srv/LedEye.srv) that is useful to review.

    rosservice call /led_eye poli_msgs/LedEye DATA