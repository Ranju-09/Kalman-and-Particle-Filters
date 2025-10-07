# Kalman and Particle Filters

Implementation of Kalman Filter and Particle Filter algorithms for tracking and state estimation.

## Filters

**Kalman Filter**
- Tracks projectile motion with gravity effects.
- Handles noisy observations with measurement uncertainty.
- Generates trajectory predictions and estimates.

**Particle Filter**
- Monte Carlo-based state estimation approach.
- Resampling for improved particle distribution.
- Visualization of particle clouds and estimated paths.

## Technologies

- Python 3.9
- NumPy
- Matplotlib

## Installation

```bash
pip install numpy matplotlib
```

## Usage

**Kalman Filter:**
```python
configuration = {
    'dt': 0.01,
    'total_time': 6,
    'start_position': [0, 0],
    'speed': 30,
    'angle': 60
}
run_simulation(configuration)
```

**Particle Filter:**
```python
# Run the notebook cells sequentially
# Adjust particle count and noise parameters as needed
```

## Project Structure

```
├── Kalman_Filter-1.ipynb      # Kalman filter implementation
└── Particle_Filter-1.ipynb    # Particle filter implementation
```

## Features

- Trajectory simulation with gravity.
- Observation generation with configurable noise.
- State prediction and correction.
- Visualization of true path, observations, and estimates.

## License

MIT License

[1](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/95587544/32256eda-c899-4b22-a67a-d398e63b03ea/Particle_Filter-1.ipynb)
[2](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/95587544/2c1950cb-1406-49ac-bc84-2274ab0e6f83/Kalman_Filter-1.ipynb)
