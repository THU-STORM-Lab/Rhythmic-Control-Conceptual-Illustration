# Conceptual Illustration for Rhythmic Control

## Overview
This repository contains several animated figures illustrating the concept of rhythmic control for traffic management.

The illustration is based on the following two-part paper:

> Chen, X., Li, M., Lin, X., Yin, Y., & He, F. (2021). **Rhythmic Control of Automated Traffic-Part I: Concept and Properties at Isolated Intersections**. *Transportation Science*, 55(5), 969-987. [https://doi.org/10.1287/trsc.2021.1060](https://doi.org/10.1287/trsc.2021.1060)

> Lin, X., Li, M., Shen, Z. J. M., Yin, Y., & He, F. (2021). **Rhythmic control of automated traffic—Part II: Grid network rhythm and online routing**. *Transportation Science*, 55(5), 988-1009. [https://doi.org/10.1287/trsc.2021.1061](https://doi.org/10.1287/trsc.2021.1061)

## Animated Figures
### Virtual Container
A virtual container is a space-time passage reservation with a predefined speed curve. At conflicts, two virtual containers pass alternately in a conflict-free and orderly manner.

![single-conflict-point](fig/Animation1.gif)

### Network-level Operation
At the network scale, virtual containers operate in a coordinated and highly ordered fashion.

The traffic rules are designed offline to minimize online computation, ensuring efficient execution during operation.

![virtual-container-network](fig/Animation2.gif)

### Agent Flow Illustration
An automated agent fulfills its trip by repeating the process of joining a virtual container, moving forward in a virtual container, and leaving to join another virtual container.

![agent-flow](fig/Animation3.gif)


## Citation
If you find this repository useful for your research, please consider citing the following paper:

```bibtex
@article{chen2021rhythmic,
  title={Rhythmic control of automated traffic—Part I: Concept and properties at isolated intersections},
  author={Chen, Xiangdong and Li, Meng and Lin, Xi and Yin, Yafeng and He, Fang},
  journal={Transportation Science},
  volume={55},
  number={5},
  pages={969--987},
  year={2021},
  publisher={INFORMS}
}
@article{lin2021rhythmic,
  title={Rhythmic control of automated traffic—Part II: Grid network rhythm and online routing},
  author={Lin, Xi and Li, Meng and Shen, Zuo-Jun Max and Yin, Yafeng and He, Fang},
  journal={Transportation Science},
  volume={55},
  number={5},
  pages={988--1009},
  year={2021},
  publisher={INFORMS}
}
```