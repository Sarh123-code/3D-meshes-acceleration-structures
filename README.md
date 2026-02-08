# 3D-meshes-acceleration-structures
This second stage of my 3D engine project focuses on rendering complex geometries and optimizing performance.

Key technical challenges addressed:

    Triangle Mesh Rendering: Implemented the Möller-Trumbore intersection algorithm to handle complex .obj files.

    Barycentric Interpolation: Achieved smooth shading by interpolating vertex normals, moving beyond flat per-face rendering.

    Bounding Volume Hierarchy (BVH): Developed a recursive Top-Down BVH to reduce intersection complexity from O(N) to O(logN), enabling the rendering of high-poly models like the "Killeroo".

    Optimization & Debugging: Detailed analysis of common ray tracing bugs (z-buffer issues, incorrect normal interpolation, and AABB pruning).
