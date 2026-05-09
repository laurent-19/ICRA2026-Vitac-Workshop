# 3D Deformable Surface Reconstruction from Visual and Tactile Input with Geometric Prior

**ICRA 2026 ViTac Workshop Paper**

## Project Page

**[https://laurent-19.github.io/ICRA2026-Vitac-Workshop/](https://laurent-19.github.io/ICRA2026-Vitac-Workshop/)**

## Authors

- Ioan Laurentiu Popa (Analog Devices International)
- Tudor Brezae, Paul Sucala, Robert Konievic, Levente Tamas (Technical University of Cluj-Napoca)

## Abstract

We study the problem of 3D deformable surface reconstruction with complementary visual and tactile information based on geometric priors. Using depth camera data, we recover rough geometric shapes (cylinder/sphere) via sampling consensus, then fuse with tactile input from an Inspire humanoid hand to estimate surface deformation.

## Key Results

- **PointNet++**: Sub-millimeter accuracy (0.7mm MAE) on rigid objects
- **VGG19**: 0.02mm MAE on real-world cylinder radius estimation
- **Dataset**: 6,000+ multi-modal grasping samples

## Related Repositories

- [inspire_hand_ws](https://github.com/laurent-19/inspire_hand_ws) - ROS2 Inspire Hand driver and tactile processing
- [unitree_sim_isaaclab](https://github.com/laurent-19/unitree_sim_isaaclab) - IsaacSim simulation environment

## Citation

```bibtex
@InProceedings{popa2026vitacdef,
  author    = {Popa, Ioan Laurentiu and Brezae, Tudor and Sucala, Paul and Konievic, Robert and Tamas, Levente},
  booktitle = {ICRA 2026 ViTac Workshop},
  title     = {{3D Deformable Surface Reconstruction from Visual and Tactile Input with Geometric Prior}},
  year      = {2026},
}
```
