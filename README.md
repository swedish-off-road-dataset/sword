# SWORD

The Swedish off-road (SWORD) dataset for studying terrain-vehicle interaction was collected using a Clearpath Husky A200, driving over ten different terrain classes listed in the table below, including different types of snow and ice. With around 5 minutes of driving per terrain class, the dataset is 58 minutes long. Data was collected in Linköping, Sweden during autumn and winter.

| Terrain class | IMU | Wheel speeds | Motor currents | Environmental conditions     | Comments                                                          |
| :------------ | :-: | :----------: | :------------: | :--------------------------- | :---------------------------------------------------------------- |
| grass         | ✅  |      ✅      |       ❌       | Clear autumn day.            | Mowed lawn.                                                       |
| asphalt       | ✅  |      ✅      |       ❌       | Clear autumn day.            |                                                                   |
| gravel        | ✅  |      ✅      |       ❌       | Clear autumn day.            | Gravel road.                                                      |
| tall grass    | ✅  |      ✅      |       ❌       | Clear autumn day.            | Unkept grass with weeds.                                          |
| soil          | ✅  |      ✅      |       ❌       | Clear autumn day.            | Clay-like soil filling the tread grooves of the tires completely. |
| powder snow   | ✅  |      ✅      |       ✅       | Clear -3 °C winter day.      | 10 cm deep fresh powder snow on a lawn.                           |
| shallow snow  | ✅  |      ✅      |       ✅       | Clear -3 °C winter day.      | 2 cm deep fresh powder snow on an asphalt surface.                |
| wet snow      | ✅  |      ✅      |       ✅       | Clear +4 °C winter day.      | 10 cm deep heavy, wet snow (a single consitent layer) on a lawn.  |
| smooth ice    | ✅  |      ✅      |       ✅       | Artificially cooled surface. | Artificial resurfaced ice on an outdoors ice skating rink.        |
| rough ice     | ✅  |      ✅      |       ✅       | Clear +4 °C winter day.      | Slick but bumpy ice formed from compacted snow on a parking lot.  |

## Data format

The dataset format has been selected for compatibility with two other datasets:

- [Vulpi](https://github.com/vulpi-f/T_DEEP/tree/main/datasets) from the [2021 paper](https://doi.org/10.1016/j.jterra.2020.12.002) by Vulpi et al., and
- [BorealTC](https://github.com/norlab-ulaval/BorealTC/tree/python/data/borealtc) from the [2024 paper](https://doi.org/10.1109/IROS58592.2024.10801407) by LaRocque et al.

Files prefixed `imu_` contain accelerometer (`ax`, `ay`, `az`) and gyroscope (`wx`, `wy`, `wz`) data in a robot local coordinate frame with x forwards, y to the left, and z up. Data was collected with a Microstrain CV5 IMU, and is given in units of m/s² and rad/s respectively.

Files prefixed `pro_` contain wheel velocities in m/s for the left and right sides (`velL`, `velR`) measured with optical encoders on the motors, and, where available, motor currents in Amperes as provided by the Husky motor driver.

## License and citation

The SWORD dataset is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

You are free to share and adapt the dataset, provided that appropriate attribution is given.

If you use the SWORD dataset, please cite:

```tex
@INPROCEEDINGS{ErikssonWiman2026SWORD,
  author    = {Eriksson, Ossian and Wiman, David},
  title     = {Online Class-Aware Bayesian Terrain Parameter Estimation for Off-Road Vehicles},
  booktitle = {2026 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)},
  year      = {2026},
  pages     = {14115-14122},
  doi       = {10.1109/IROS61738.2026.11776847},
}
```
