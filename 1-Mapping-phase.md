Find a timber piece and stick your tags to the piece. We advise one stripe for each face.

## Mapping

Once you have done run the following set of flags to start mapping in TSlam executable:

```bash
.build/util/tslam_moncular live:0 \ 
camera_calibration.yml \
-voc ./assets/voc/orb.fbow \
-out <output-path>
```
Follow the GUI to start/stop recording, you will need a keyboard to input key strokes.

> ⚠️: for better results try to follow the ridge of the piece to manufacture with your camera

![](https://github.com/ibois-epfl/TSlam/blob/main/assets/img/map_scheme.png)

Once you have done stop the recording. An optimization will start. You can inspect your map with `./build/utils/TSlam_map_viewer`, you should see something similar to this:

![](https://github.com/ibois-epfl/TSlam/blob/main/assets/img/mapensemble.png)


# Geometry reconstruction

