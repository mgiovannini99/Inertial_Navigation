# Inertial Navigation and Sensor Fusion

**MATLAB · Simulink · INS · MEKF · EKF · QUEST · Multi-rate Sensor Fusion**

An academic project developed during my Master's degree in Robotics and Automation Engineering at the University of Pisa. The objective was to estimate attitude, position and velocity by integrating inertial and non-inertial measurements in a simulated navigation scenario.

## Scenario and Inertial Navigation

- Generation of a 3D waypoint-based reference trajectory and simulated sensor measurements.
- Strapdown inertial mechanization using unit quaternions, the North-East-Down (NED) frame and the WGS84 ellipsoidal Earth model.
- Compensation for gravity, Earth rotation and navigation-frame transport rate in the inertial model.

![Reference trajectory and motion profiles](images/reference-trajectory.png)

## Navigation Filter Architecture

Two separate filters estimate attitude and translational motion:

- **MEKF (Multiplicative Error-State Extended Kalman Filter):** quaternion-based attitude estimation and gyroscope bias estimation.
- **QUEST:** attitude determination from accelerometer and magnetometer measurements, with adaptive weighting of the accelerometer contribution.
- **EKF (Extended Kalman Filter):** geodetic position and NED velocity estimation using inertial propagation and GPS position updates, without direct velocity measurements.
- **Multi-rate fusion:** inertial measurements at 100 Hz and GPS/QUEST corrections at 10 Hz. Symbolic Jacobians and Joseph-form covariance updates are used in the position/velocity EKF.

![Simulink navigation filter architecture](images/navigation-architecture.png)

## Simulation Results

### Attitude estimation

The MEKF reduces attitude estimation error compared with standalone QUEST and estimates the gyroscope bias.

![Attitude error comparison between QUEST and MEKF](images/attitude-error.png)

![Gyroscope bias estimation](images/gyro-bias-estimation.png)

### Position and velocity estimation

The EKF improves GPS position estimates and reconstructs velocity without a dedicated velocity sensor.

![Position and velocity estimates](images/position-velocity-estimation.png)

![GPS and EKF position errors](images/position-error-comparison.png)

| RMSE metric | Baseline | Filtered estimate | Reduction |
| --- | ---: | ---: | ---: |
| Attitude (QUEST baseline) | 0.6267° | 0.2987° | 52.34% |
| North position (GPS) | 0.952 m | 0.498 m | 47.71% |
| East position (GPS) | 0.680 m | 0.257 m | 62.21% |
| Down position (GPS) | 0.928 m | 0.582 m | 37.31% |

Velocity RMSE (North, East, Down): **0.099, 0.116, 0.026 m/s**, respectively.

Filter validation also includes innovation statistics and autocorrelation analysis. Results refer to the documented simulation scenario, not experimental measurements. Accelerometer bias was not modeled, in accordance with the project specifications.

## Tools and Skills

MATLAB, Simulink, quaternion kinematics, inertial navigation, geodetic coordinate transformations, sensor modeling, Kalman filtering, multi-rate sensor fusion, symbolic linearization and statistical validation.
