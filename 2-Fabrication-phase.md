Now that you have a map and a model with extra widgets for the fabrication (e.g. where to cut or drill), you can track your camera during fabrication.

![](https://github.com/ibois-epfl/TSlam/blob/main/assets/img/track_scheme.png)

TSlam will work even if you cut the piece or lose/obstruct some tags, try it!
To start tracking you can run the `previous `tslam_monocular` executable but with the following flags

```bash
.build/util/tslam_moncular live:0 \ 
camera_calibration.yml \
-map <path-to-previously-created-map> \
-localizeOnly \
-drawMesh <path-to-the-reconstructed-ply>
```
> ⚠️: there are also other utility flags you can use, for e.g. output the pose `-outCamPose`, check out [our main GitHub README](https://github.com/ibois-epfl/TSlam/tree/main)

And there you go, you got your own robust, stable and accurate tag-based tracking:

![](https://github.com/ibois-epfl/TSlam/blob/main/assets/img/overview_interface.jpg)