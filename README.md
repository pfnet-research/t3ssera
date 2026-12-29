# T3ssera 💠: Generative Low-Poly Semantic Scene Reconstruction from Images

Atsuhiro Noguchi<sup>1\*</sup>, Yiming Liang<sup>1\*</sup>, Tianhan Xu<sup>1\*</sup>, Yuta Kikuchi<sup>1</sup>, Masahiro Ishiyama<sup>1</sup>, Shintaro Takagi<sup>2</sup>, Hitoshi Murai<sup>2</sup>, Eiichi Matsumoto<sup>1</sup>

<sup>1</sup>Preferred Networks, Inc. &nbsp; <sup>2</sup>The University of Tokyo &nbsp; <sup>\*</sup>Equal contribution

[![arXiv](https://img.shields.io/badge/arXiv-2612.45052-b31b1b.svg)](https://arxiv.org/abs/2612.45052)
[![Project page](https://img.shields.io/badge/Project-Page-blue.svg)](https://pfnet-research.github.io/t3ssera/)

![T3ssera teaser](assets/teaser.jpg)

Code is coming soon.

## Abstract

We aim to reconstruct scene-scale low-poly meshes with semantics from posed multi-view images. Existing low-poly mesh generators take a point cloud or a single image of an object, and extending them to multi-view scenes requires multi-stage pipelines or slow mesh extraction. Labeling the generated meshes with existing 2D or 3D segmentation methods can accumulate errors, since the labels may not follow the low-poly faces. We propose T3ssera, which directly generates the vertices and edges of a low-poly mesh and the semantics of its faces from images. A variational autoencoder compresses a low-poly mesh into a latent on sparse voxels, and a flow matching model generates this latent from the images. For scenes, the flow runs on overlapping cells with MultiDiffusion, and the decoder joins adjacent cells by sharing boundary vertices. For segmentation, a second flow trained on low-poly meshes generates a semantic latent on the same voxels. Its decoded features follow the low-poly faces and are text-aligned, so the faces can be segmented with any text query. On Toys4K objects, T3ssera reconstructs low-poly meshes with accuracy competitive with pipelines that simplify dense reconstructions and extracts the mesh an order of magnitude faster than field-based methods. On indoor scenes from ScanNet++ and on city blocks, it reconstructs scene-scale low-poly meshes on par with or better than these pipelines, and outperforms existing methods in semantic segmentation.

## Citation

```bibtex
@article{noguchi2026t3ssera,
  title   = {{T3ssera}: Generative Low-Poly Semantic Scene Reconstruction from Images},
  author  = {Noguchi, Atsuhiro and Liang, Yiming and Xu, Tianhan and Kikuchi, Yuta and Ishiyama, Masahiro and Takagi, Shintaro and Murai, Hitoshi and Matsumoto, Eiichi},
  journal = {arXiv preprint arXiv:2612.45052},
  year    = {2026}
}
```
