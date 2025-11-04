# 2D-3D-Rotation-Matrices-Explained-Visually

# 3D Rotation Matrices Visualisation

This notebook provides a clear and intuitive explanation of **3D rotation matrices** — showing how rotations around the **X**, **Y**, and **Z** axes affect a coordinate system in space.

The goal is to help you **visualise and understand** how rotation matrices transform the orientation of vectors for any given input angle θ.

---

### Objective

To demonstrate the geometric meaning of rotation matrices by:
- Defining the rotation matrices for each axis (**X**, **Y**, **Z**)
- Applying them to the standard unit vectors
- Visualising both the original and rotated coordinate systems in 3D

---

### Mathematical Background

A **rotation matrix** is an orthogonal matrix that rotates a vector in 3D space while preserving its length and orthogonality.

For a rotation of an angle θ around the three principal axes:

\[
R_x(\theta) =
\begin{bmatrix}
1 & 0 & 0 \\
0 & \cos\theta & -\sin\theta \\
0 & \sin\theta & \cos\theta
\end{bmatrix},
\quad
R_y(\theta) =
\begin{bmatrix}
\cos\theta & 0 & \sin\theta \\
0 & 1 & 0 \\
-\sin\theta & 0 & \cos\theta
\end{bmatrix},
\quad
R_z(\theta) =
\begin{bmatrix}
\cos\theta & -\sin\theta & 0 \\
\sin\theta & \cos\theta & 0 \\
0 & 0 & 1
\end{bmatrix}

Each matrix rotates points or axes around its corresponding axis by θ radians.

---

### Visual Explanation

In each 3D plot:
- **Blue dashed lines** represent the **original coordinate axes**.
- **Red solid lines** represent the **rotated axes** after applying the transformation.
- The input angle θ determines how far the system rotates.

For example, a 45° rotation around the Y-axis would yield:

