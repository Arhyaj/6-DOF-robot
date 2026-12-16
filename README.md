# Robot Kinematics in MATLAB — 3-DOF and 6-DOF Manipulators

A robotics modelling and simulation project exploring forward and inverse kinematics, rigid-body transformations, dual quaternions and Jacobians for anthropomorphic robot arms.

## Mathematical approach

The repository includes a Denavit–Hartenberg (DH) forward kinematics implementation. For a serial chain, the end-effector transformation is obtained from the ordered product of link transformations:

```text
H = A1 A2 ... An
Ai = Rz(theta_i) Tz(d_i) Tx(a_i) Rx(alpha_i)
```

A separate implementation represents the chain using dual quaternions, which combine rotation and translation in an eight-component representation.

The inverse kinematics scripts explore joint configurations for target positions and orientations. The repository also contains a geometric Jacobian implementation that uses joint-axis vectors and cross products to relate joint velocities to end-effector linear and angular velocity.

## Main files

| File | Purpose |
| --- | --- |
| [main.m](main.m) | Six-joint arm model and circular trajectory visualization |
| [forwardKinematicsDH.m](forwardKinematicsDH.m) | Forward kinematics via homogeneous transformations |
| [forwardKinematicsDQ.m](forwardKinematicsDQ.m) | Dual-quaternion forward kinematics |
| [CIantropomorfico3GDL2.m](CIantropomorfico3GDL2.m) | Three-DOF inverse kinematics |
| [CIantropomorfico6GDL.m](CIantropomorfico6GDL.m) and [CIantropomorfico6GDL2.m](CIantropomorfico6GDL2.m) | Six-DOF inverse kinematics routines |
| [jacobianMatrix.m](jacobianMatrix.m) | Geometric Jacobian calculation |
| `Rx.m`, `Ry.m`, `Rz.m`, `Tx.m`, `Ty.m`, `Tz.m` | Elementary rigid-body transformations |

## Running the simulation

1. Install MATLAB and a compatible version of Peter Corke's Robotics Toolbox for MATLAB (the main script uses `Link`, `SerialLink` and plotting utilities).
2. Add the project folder and required toolbox to the MATLAB path.
3. Open and run `main.m` to explore the six-axis simulation.
4. Review the link geometry, joint offsets and rotation conventions before modifying target poses.

The current documentation revision has not been executed in MATLAB. Toolbox compatibility and numerical correctness still require verification.

## Validation and future work

- Compare DH and dual-quaternion forward kinematics for identical joint configurations.
- Validate inverse kinematics with forward-kinematics residuals.
- Compare the analytical Jacobian against numerical finite differences.
- Detect singularities and unreachable targets.
- Quantify position and orientation errors along the trajectory.

This is a kinematics simulation project; it does not claim physical robot control, dynamic modelling or experimental accuracy.

## Original simulation

![Robot arm simulation](https://github.com/Arhyaj/6-DOF-robot/assets/99740232/00dc378d-c8d1-49dd-8021-aad2c6d922c9)
