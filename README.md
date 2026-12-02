# Inertial Navigation and Sensor Fusion

**MATLAB · Simulink · State Estimation · Sensor Fusion · EKF / MEKF**

An academic engineering project focused on estimating the attitude, position and velocity of a moving body by combining simulated inertial and external sensor measurements.

## Project overview

Inertial navigation provides high-rate state estimates, but integration errors accumulate over time. This project investigates how external measurements can correct inertial drift through a multi-rate navigation filter.

The system combines a gyroscope, accelerometer, magnetometer and a position-only GPS sensor. The attitude estimator is separated from the position and velocity estimator, with the estimated orientation used to transform inertial measurements into the navigation frame.

## Methodology

- **Reference scenario:** waypoint-based motion generation and simulated sensor measurements, including measurement noise and gyroscope bias.
- **Inertial navigation:** quaternion-based attitude propagation, geodetic coordinates and North-East-Down (NED) velocity, with an ellipsoidal Earth model.
- **Attitude estimation:** QUEST (Quaternion Estimator) combines accelerometer and magnetometer observations. A multiplicative error-state extended Kalman filter (MEKF) estimates orientation and gyroscope bias.
- **Position and velocity estimation:** a nonlinear EKF combines inertial propagation with GPS position updates, without direct velocity measurements. Model Jacobians are derived symbolically in MATLAB.
- **Multi-rate filtering:** prediction at 100 Hz and measurement correction at 10 Hz.

## System architecture

The following conceptual diagram summarizes the estimation workflow.

```mermaid
flowchart TD
    G[Gyroscope] --> A[Attitude MEKF]
    AC[Accelerometer] --> Q[QUEST attitude estimation]
    M[Magnetometer] --> Q
    Q --> A
    A --> O[Estimated attitude and gyro bias]
    O --> T[Specific force in NED frame]
    AC --> T
    T --> P[Position and velocity EKF]
    GPS[Position-only GPS] --> P
    P --> V[Estimated position and velocity]
```

## Simulation results

The results below are reported for the simulated reference scenario; they are not hardware measurements or a statistical guarantee across multiple scenarios.

| Metric | Baseline RMSE | Filtered RMSE | RMSE reduction |
| --- | ---: | ---: | ---: |
| Attitude (QUEST vs MEKF) | 0.6267° | 0.2987° | 52.34% |
| North position (GPS vs EKF) | 0.952 m | 0.498 m | 47.71% |
| East position (GPS vs EKF) | 0.680 m | 0.257 m | 62.21% |
| Down position (GPS vs EKF) | 0.928 m | 0.582 m | 37.31% |

![Position and attitude RMSE comparisons](images/rmse-comparison.png)

Despite the absence of a direct velocity sensor, the estimated NED velocity RMSE was **0.099, 0.116 and 0.026 m/s**, respectively. The MEKF also estimated the simulated gyroscope bias.

Validation included error metrics, covariance analysis and innovation statistics, including Gaussianity and temporal correlation checks.

## Scope and limitations

- Simulation-based validation only.
- The accelerometer bias was not modeled or estimated.
- QUEST uses an approximation of the gravity direction from accelerometer measurements, which becomes less reliable during dynamic motion.
- The implementation used constant reference gravity and magnetic field vectors for QUEST; QUEST observations were generated offline for the simulation.

## Technologies and skills

MATLAB, Simulink, symbolic differentiation, nonlinear state estimation, quaternion kinematics, inertial navigation, sensor modeling, multi-rate sensor fusion, statistical validation.

## Academic context

- **Author:** Mattia Giovannini
- **Course:** Sistemi di Guida e Navigazione (Guidance and Navigation Systems)
- **Degree programme:** MSc in Robotics and Automation Engineering
- **Institution:** University of Pisa
- **Academic year:** 2025/2026

This repository is a descriptive portfolio entry. The original academic report, MATLAB source files, Simulink models and course materials are not distributed here.
