# Catch-all for the remaining components

## Pillar bringup
`roslaunch poli_launch pillar.launch`

## Note about the pillar
The pillar does not have an persistent-state encoder. This means that whatever position the pillar is started at will the the ZERO position in the driver. Left unchecked, this would cause an offset in the model. Therefore the pillar must be manually reset. This can be done by publishing a negative value command to the driver topic.

## Pillar Code development
Further changes to arduino based (.ino) code should be done through the version now hosted in the repository in `scripts/ardunio/pillar_driver`.