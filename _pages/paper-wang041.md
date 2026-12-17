---
layout: page
title: "Alias-Aware Channel Extrapolation for Upper Mid-Band Systems under Mobility:
  A Spatial-Frequency-Temporal Tensor Learning Approach"
permalink: /publications/2026-07-27-arxiv-2607.24330/
nav: false
---

{% bibliography --query @*[key=wang041] %}

## Abstract

Upper mid-band massive multiple-input multiple-output (MIMO) offers a favorable capacity-coverage trade-off for next-generation wireless systems, but its large antenna arrays, wide bandwidths, and faster temporal variation under mobility substantially increase the pilot overhead required for accurate channel state information (CSI) acquisition. To reduce this overhead, this paper establishes a tensor-structured multi-domain channel extrapolation framework that exploits the limited-scattering nature of practical propagation environments to recover complete CSI across the spatial-frequency-temporal (SFT) domains from limited observations. Specifically, we develop a Tucker-based SFT-domain signal model to represent the complete CSI, with factor matrices parameterized by angle-delay-Doppler (ADD)-domain grids. Thanks to this representation, we reveal that limited SFT-domain observations imposed by uniform pilot patterns and antenna-port selection inherently induce ADD-domain aliasing, so that multiple physically distinct ADD-domain components become indistinguishable within structured ADD aliasing groups. To tackle this issue, we introduce a support-prior-assisted ADD-domain aliasing mitigation mechanism that leverages coarse-grained support information. Since exact closed-form characterization of this mechanism is difficult to derive, we propose a tensor-structure-aware axial-attention neural network (TANN), which integrates axis-wise attention with a lightweight multi-scale CNN-based gating module to incorporate support priors for channel recovery in the ADD domain. With tensor-structured modeling and mixed-configuration training, TANN enables multi-domain channel extrapolation across diverse pilot configurations using a unified model. Numerical results show that the proposed framework consistently outperforms baselines across diverse system, mobility, and propagation conditions.
