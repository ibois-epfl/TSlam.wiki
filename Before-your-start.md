To start using TSlam you will need to clone the repo and build the project as described in the main `README.md`.

Additionally, you will require the two following things before starting:
* **A** - A `camera` and its `calibration file`: TSlam is designed for *monocular* RGB cameras (3D cameras will not work as is). *Monocular* are just simple cameras like a normal webcam. We recommend using a fish-eye since it gives you a wider detection range. To calibrate the camera you can refer to our [repository to calibrate a camera](https://github.com/ibois-epfl/rgb-camera-calibration). You will obtain/need a `.yml` file in opencv format to use it in TSlam, like this one:

https://github.com/ibois-epfl/TSlam/blob/a1a0d1d9744485a13f33b8d5dcf6b8c6420fd65a/assets/calibrationf/calibration_orange_A_1280_720_r.yml#L1-L17

* **B** - Printed tags: follow the `README.md` [link](https://zenodo.org/record/7738721/files/stag_stickers_ready.zip?download=1) for downloading it. Print them as paper stickers if you can.

Now we can start!