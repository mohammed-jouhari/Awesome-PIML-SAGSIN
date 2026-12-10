# Physics-Informed Machine Learning for SAGSIN: A Tutorial and Survey

Companion repository of the article

> M. Jouhari, H. Benaddi, and M. Guizani, "Physics-Informed Machine Learning for Space-Air-Ground-Sea Integrated Networks: A Tutorial and Survey," submitted to *IEEE Communications Surveys & Tutorials*, 2026.

Space-air-ground-sea integrated networks (SAGSIN) join satellite, aerial, terrestrial, and marine networks. Each segment follows its own physics, such as orbital motion in space, evaporation ducts over the sea, and the strong absorption of sound under water, and data are scarce in space and under water. Physics-informed machine learning (PIML) embeds physical laws in a learning model to work with little data and to generalize beyond it.

This repository lists the PIML works reviewed in the survey, with the family of physics and the evaluation data of each work, and public datasets, simulators, and software for physics-informed learning in each segment.

## Contents

| File | Content |
|---|---|
| `README.md` | The five families of PIML, the paper list, and the datasets, simulators, and software |
| `papers.bib` | BibTeX entries of all papers in the list |
| `CITATION.cff` | Citation metadata of the survey |

**Paper list:** [Space and air](#space-and-air-segments-physical-layer) · [Ground](#ground-segment-radio-maps-and-channel-models) · [Sea surface and underwater](#sea-surface-and-underwater-segments) · [Platform dynamics](#platform-dynamics-orbits-aircraft-vessels-and-underwater-vehicles) · [Datasets, simulators, and software](#datasets-simulators-and-software) · [Citation](#citation)

## Five families of physics-informed learning

Each work in the list is labeled with the family, or families, through which physics enters its model.

| Family | How physics enters | Main limitation |
|---|---|---|
| Data | Quantities computed by a law are given as inputs, or a physics simulator generates the training data | The network can still ignore or misuse the inputs; gap between simulation and reality |
| Architecture | The network structure encodes the law, exactly (hard constraint) or as an inductive bias, or physical quantities guide a generative model | Needs a different design for each law; an inductive bias or a generative prior gives no guarantee |
| Loss | The residual of a governing equation is penalized at collocation points, as in physics-informed neural networks (PINNs) | Soft: the law holds only approximately, and the loss weights are hard to tune |
| Hybrid | A physics model gives the main effect, and a network learns the correction | Inherits the errors of the physics model outside the data |
| After training | A physical model predicts outcomes, removes infeasible actions, or checks observations against a prediction | Decisions are only as safe as the model; attacks that respect the physics remain undetected |

"Operator" marks a neural operator. Evaluation: Sim. = simulated data, Meas. = measured data, Sim.+Meas. = both.

## Paper list

### Space and air segments (physical layer)

#### Space

**LEO CSI prediction** (Architecture; Sim.)

- Hameed et al., "Deep State-Space Modeling of Channel Dynamics for CSI Prediction in LEO Non-Terrestrial Networks," *IEEE Trans. Veh. Technol.*, 2026. [[DOI]](https://doi.org/10.1109/tvt.2026.3655374)

**LEO Ku-band channel prediction** (Loss; Sim.+Meas.)

- Ekolama et al., "Deep Learning-Based Channel Prediction for LEO Satellite Communications under Dynamic Propagation Conditions," *Journal of High-Frequency Communication Technologies*, 2026. [[DOI]](https://doi.org/10.58399/kuac4786)

**LEO channel modeling** (Loss, Architecture; Sim.)

- Xia, "Low Earth Orbit Satellite Channel Modeling Based on Latent Diffusion Models and Physics-Informed Neural Networks," *Proc. International Conference on Signal Processing and Communication Technology (SPCT)*, 2025. [[DOI]](https://doi.org/10.1109/spct68223.2025.11406771)

**LEO MIMO CSI prediction** (Data, Architecture; Sim.)

- Tao et al., "Physics-Guided Channel Prediction for LEO Satellite MIMO Systems," *Proc. 5th International Conference on Computer, Artificial Intelligence and Control Engineering*, 2026. [[DOI]](https://doi.org/10.1145/3804601.3804638)

**Orthogonal time frequency space prediction; pilot selection** (Data; Sim.)

- He et al., "Collaborative Method for OTFS Channel Estimation and Prediction Based on LEO Satellite-Ground Link," *IEEE Trans. Cogn. Commun. Netw.*, 2026. [[DOI]](https://doi.org/10.1109/tccn.2025.3618264)
- Wan et al., "Physics-Informed Reinforcement Learning for Utility-Aware Pilot Selection in LEO Channel Estimation," *IEEE Trans. Wireless Commun.*, 2026. [[DOI]](https://doi.org/10.1109/twc.2026.3679026)

**Rain attenuation, Earth-space link** (Hybrid; Meas.)

- Xu et al., "ANN_ITU: Predicting rain attenuation with a hybrid model for earth-space links," *Proc. Inst. Mech. Eng. G, J. Aerosp. Eng.*, 2023. [[DOI]](https://doi.org/10.1177/09544100231202930)

**Ionosphere** (Loss; Sim.)

- Ma et al., "A Novel Ionospheric Inversion Model: PINN-SAMI3 (Physics Informed Neural Network Based on SAMI3)," *Space Weather*, 2024. [[DOI]](https://doi.org/10.1029/2023sw003823)

**Scintillation** (Data; Architecture; Sim.)

- Reis et al., "AI-Driven Modeling of the S4 Index for UHF Satellite Communication," *IEEE Access*, 2026. [[DOI]](https://doi.org/10.1109/access.2026.3692417)
- Molina et al., "An Improved Neural-Network to Estimate the Inputs of Rino's Ionospheric Scintillation Model," *IEEE J. Sel. Topics Appl. Earth Observ. Remote Sens.*, 2026. [[DOI]](https://doi.org/10.1109/jstars.2025.3625408)

**Slant total electron content** (Loss, operator; Meas.)

- Cai et al., "Global 4-D Ionospheric STEC Prediction Based on DeepONet for GNSS Rays," *IEEE Trans. Geosci. Remote Sens.*, 2024. [[DOI]](https://doi.org/10.1109/tgrs.2024.3422150)

#### Air

**HAPS massive MIMO beamforming** (Architecture; Sim.)

- Sarhan et al., "Physics-Informed Uncertainty-Aware Beamforming for HAPS Massive MIMO under Imperfect CSI," *arXiv:2606.29074 [eess.SP]*, 2026. [[DOI]](https://doi.org/10.48550/arXiv.2606.29074)

**A2G path loss** (Architecture; Meas.)

- Tekbıyık et al., "PIKAN: Physics-Inspired Kolmogorov-Arnold Networks for Explainable UAV Channel Modelling," *Proc. IEEE Aerospace Conference*, 2026. [[DOI]](https://doi.org/10.1109/aero66936.2026.11519945)

**Urban A2G channel, 70 MHz** (Architecture; Meas.)

- Huang et al., "Non-Stationary UAV A2G Channel Characterization: From Urban Measurements to Expert-Assisted Neural Modeling," *IEEE Trans. Veh. Technol.*, 2026. [[DOI]](https://doi.org/10.1109/tvt.2026.3671317)

**A2G path loss** (Data; Sim.+Meas.)

- Li et al., "Air-to-ground path loss prediction using ray tracing and measurement data jointly driven DNN," *Comput. Commun.*, 2022. [[DOI]](https://doi.org/10.1016/j.comcom.2022.10.007)

**A2G path loss, 3.6 GHz** (Data; Sim.+Meas.)

- Li et al., "Air-to-Ground Path Loss Model at 3.6 GHz under Agricultural Scenarios Based on Measurements and Artificial Neural Networks," *Drones*, 2023. [[DOI]](https://doi.org/10.3390/drones7120701)

**Advanced air mobility path loss** (Data; Sim.)

- Wielnad et al., "Predicting AAM Path Loss through Neural Networks and Statistical Modeling," *Proc. Integrated Communications, Navigation and Surveillance Conference (ICNS)*, 2024. [[DOI]](https://doi.org/10.1109/icns60906.2024.10550570)

**A2G path loss under shift** (Data; Meas.)

- Ma et al., "Measurement-Driven Path-Loss Modeling for Low-Altitude UAV Air-to-Ground Links Using Physics-Aware Ensemble Learning and Calibrated Uncertainty," *Drones*, 2026. [[DOI]](https://doi.org/10.3390/drones10100727)

### Ground segment: radio maps and channel models

**Sparse radio map** (Loss, Architecture; Sim.)

- Jia et al., "Physics-Informed Representation Alignment for Sparse Radio-Map Reconstruction," *Proc. 33rd ACM International Conference on Multimedia*, 2025. [[DOI]](https://doi.org/10.1145/3746027.3758161)

**Multipath radio map** (Architecture; Sim.)

- Wang et al., "RadioDiff-k^2: Helmholtz Equation Informed Generative Diffusion Model for Multi-Path Aware Radio Map Construction," *IEEE J. Sel. Areas Commun.*, 2026. [[DOI]](https://doi.org/10.1109/jsac.2025.3641105)
- Wang et al., "Multi-Path Aware Radio Map Construction for 6G Environment-Aware Communication: A Helmholtz Equation-Informed Approach," *Proc. IEEE/CIC International Conference on Communications in China (ICCC)*, 2025. [[DOI]](https://doi.org/10.1109/iccc65529.2025.11148641)

**Path loss** (Loss, Hybrid; Sim.+Meas.)

- Jiang et al., "Physics-Informed Neural Networks for Path Loss Estimation by Solving Electromagnetic Integral Equations," *IEEE Trans. Wireless Commun.*, 2024. [[DOI]](https://doi.org/10.1109/twc.2024.3429196)

**Signal-strength map from sparse samples** (Loss; Meas.)

- Shahid et al., "ReVeal: A Physics-Informed Neural Network for High-Fidelity Radio Environment Mapping," *Proc. IEEE International Symposium on Dynamic Spectrum Access Networks (DySPAN)*, 2025. [[DOI]](https://doi.org/10.1109/dyspan64764.2025.11115911)

**Path loss** (Loss; Data; Meas.)

- Limmer et al., "Physics-Informed Neural Networks for Pathloss Prediction," *Proc. IEEE 33rd International Workshop on Machine Learning for Signal Processing (MLSP)*, 2023. [[DOI]](https://doi.org/10.1109/mlsp55844.2023.10285952)
- Calist et al., "Enhancing Urban Wireless Path Loss Prediction With Physics-Based Deep Learning and OpenStreetMap Features," *Proc. International Symposium on Antennas and Propagation (ISAP)*, 2025. [[DOI]](https://doi.org/10.23919/isap63122.2025.11361834)

**Radio map** (Hybrid; Sim.)

- Zhang et al., "PhysRes-Net: A Physics-Informed Residual Learning Framework for Radio Map Construction in 6G AI-Native Networks," *Proc. Global 6G Conference (Global 6G)*, 2026. [[DOI]](https://doi.org/10.1109/global6g69473.2026.11566753)
- Huai et al., "An RT-Supervised Simulation-to-Simulation Framework for Path Loss Radio Map Prediction Based on Geographic Environmental Information," *Electronics*, 2026. [[DOI]](https://doi.org/10.3390/electronics15081750)

**Radio map** (Architecture; Sim.)

- Chen et al., "RadioDUN: A Physics-Inspired Deep Unfolding Network for Radio Map Estimation," *IEEE Trans. Cogn. Commun. Netw.*, 2026. [[DOI]](https://doi.org/10.1109/tccn.2026.3683882)
- Jiang et al., "PIHG: Physics-Inspired Heterogeneous Graph Neural Networks for Multi-Band Radio Map Prediction," *IEEE Trans. Wireless Commun.*, 2026. [[DOI]](https://doi.org/10.1109/twc.2026.3734160)
- Qiu et al., "PhySNet: Physics-Inspired Spectral-Spatial Decoupled Attention for Radio Map Estimation," *IEEE Commun. Lett.*, 2026. [[DOI]](https://doi.org/10.1109/lcomm.2026.3705413)
- Liang et al., "Robust Pathloss Radio Map Prediction via Physics-Informed Transformer," *Proc. IEEE International Symposium on Spectrum Innovation (DySPAN)*, 2026. [[DOI]](https://doi.org/10.1109/dyspan69846.2026.11571154)

**Channel modeling** (Architecture; Sim.+Meas.)

- Xiao et al., "C-GRBFnet: A Physics-Inspired Generative Deep Neural Network for Channel Representation and Prediction," *IEEE J. Sel. Areas Commun.*, 2022. [[DOI]](https://doi.org/10.1109/jsac.2022.3180800)
- Bian et al., "GeNeRT: A Physics-Informed Approach to Intelligent Wireless Channel Modeling via Generalizable Neural Ray Tracing," *arXiv:2506.18295 [cs.LG]*, 2025. [[DOI]](https://doi.org/10.48550/arXiv.2506.18295)
- Bian et al., "Generalizable Neural Ray Tracing Towards Physics-Informed Intelligent Channel Modeling," *Proc. IEEE/CIC International Conference on Communications in China (ICCC)*, 2025. [[DOI]](https://doi.org/10.1109/ICCC65529.2025.11149042)
- Chen et al., "A physics-informed Airy beam learning framework for blockage avoidance in sub-terahertz wireless networks," *Nat. Commun.*, 2025. [[DOI]](https://doi.org/10.1038/s41467-025-62443-0)

**MIMO channel prediction** (Architecture; Sim.)

- Xiao et al., "From Data-Driven Learning to Physics-Inspired Inferring: A Novel Mobile MIMO Channel Prediction Scheme Based on Neural ODE," *IEEE Trans. Wireless Commun.*, 2024. [[DOI]](https://doi.org/10.1109/twc.2023.3338419)

**Regional channel impulse response** (Architecture; Sim.)

- Wang et al., "A Physics-Informed Deep Ray Tracing Network for Regional Channel Impulse Response Estimation," *IEEE Trans. Wireless Commun.*, 2025. [[DOI]](https://doi.org/10.1109/twc.2025.3549498)

**Radio map** (Data; Sim.)

- Kojima et al., "Sparse-Guided RadioUNet with Adaptive Sampling for the MLSP 2025 Sampling-Assisted Pathloss Radio Map Prediction Data Competition," *Proc. IEEE 35th International Workshop on Machine Learning for Signal Processing (MLSP)*, 2025. [[DOI]](https://doi.org/10.1109/mlsp62443.2025.11204292)
- Chen et al., "REM-Net+: Quantified 3D Radio Environment Map Construction Guided by Radio Propagation Model," *IEEE Trans. Veh. Technol.*, 2026. [[DOI]](https://doi.org/10.1109/tvt.2025.3623917)

**Foundation models** (Data; Sim.)

- Xiao et al., "Wireless AI Evolution: From Statistical Learners to Electromagnetic-Guided Foundation Models," *IEEE Commun. Mag.*, 2026. [[DOI]](https://doi.org/10.1109/mcom.001.2500367)

### Sea-surface and underwater segments

#### Sea surface

**Duct propagation** (Loss; Sim.)

- Alimouch et al., "A Novel Approach Combining Physics-Informed Neural Networks and Parabolic Equations for Maritime Propagation Modeling," *Proc. 8th International Conference on Advanced Communication Technologies and Networking (CommNet)*, 2025. [[DOI]](https://doi.org/10.1109/commnet68224.2025.11288834)

**Duct propagation loss** (Architecture, Loss; Meas.)

- Wu et al., "Physics-Informed Condition-Triggered Learning for Propagation-Loss Prediction in Atmospheric Duct Environments," *IEEE Trans. Geosci. Remote Sens.*, 2026. [[DOI]](https://doi.org/10.1109/tgrs.2026.3709465)

**Over-the-horizon loss** (Architecture; Meas.)

- Wang et al., "Prediction of Over-the-Horizon Electromagnetic Wave Propagation in Evaporation Ducts Based on the Gated Recurrent Unit Network Model," *IEEE Trans. Antennas Propag.*, 2023. [[DOI]](https://doi.org/10.1109/tap.2023.3240998)

**Maritime radio map** (Loss, Data; Sim.)

- Yi et al., "STFD-SNN: A Physics-Constrained Spiking Neural Network Framework for Maritime Radio Environment Map Reconstruction," *IEEE Internet Things J.*, 2026. [[DOI]](https://doi.org/10.1109/jiot.2026.3702982)

**Duct inversion; loss prediction** (Data; Sim.)

- Cui et al., "Deep Learning Method for Evaporation Duct Inversion Based on GPS Signal," *Atmosphere*, 2022. [[DOI]](https://doi.org/10.3390/atmos13122091)
- Shen et al., "An Accurate Maritime Radio Propagation Loss Prediction Approach Employing Neural Networks," *Remote Sens.*, 2022. [[DOI]](https://doi.org/10.3390/rs14194753)

#### Underwater acoustic

**Acoustic field** (Loss; Sim.+Meas.)

- Du et al., "Research on underwater acoustic field prediction method based on physics-informed neural network," *Front. Mar. Sci.*, 2023. [[DOI]](https://doi.org/10.3389/fmars.2023.1302077)
- Gao et al., "Physics-Informed Neural Networks for Solving Underwater Two-dimensional Sound Field," *Proc. OES China Ocean Acoustics (COA)*, 2024. [[DOI]](https://doi.org/10.1109/coa58979.2024.10723708)
- Park et al., "Physics-Informed Neural Networks for Ocean Acoustic Field Prediction with Envelope Smoothing," *Proc. IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)*, 2025. [[DOI]](https://doi.org/10.1109/icassp49660.2025.10888842)
- Duan et al., "Spatial domain decomposition-based physics-informed neural networks for practical acoustic propagation estimation under ocean dynamics," *J. Acoust. Soc. Amer.*, 2024. [[DOI]](https://doi.org/10.1121/10.0026025)

**Stochastic field** (Loss; Sim.)

- Duan et al., "Uncertainty quantification in stochastic ocean acoustic propagation using physics-informed neural network," *AIP Adv.*, 2026. [[DOI]](https://doi.org/10.1063/5.0317002)

**Broadband channel** (Loss; Sim.)

- Huang et al., "A broadband modeling method for range-independent underwater acoustic channels using physics-informed neural networks," *J. Acoust. Soc. Amer.*, 2024. [[DOI]](https://doi.org/10.1121/10.0034458)

**Range-dependent field** (Loss; Sim.)

- Chen et al., "An accelerated coupled normal-mode model based on physics-informed neural networks," *J. Acoust. Soc. Amer.*, 2026. [[DOI]](https://doi.org/10.1121/10.0044124)

**Long-range TL** (Architecture; Loss; Sim.+Meas.)

- Huang et al., "A parabolic equation-based physics-informed machine learning method for underwater sound propagation modeling," *J. Acoust. Soc. Amer.*, 2026. [[DOI]](https://doi.org/10.1121/10.0042152)
- Yoon et al., "Predicting ocean pressure field with a physics-informed neural network," *J. Acoust. Soc. Amer.*, 2024. [[DOI]](https://doi.org/10.1121/10.0025235)

**Field from sparse data** (Architecture; Meas.)

- Li et al., "Data-Aided Underwater Acoustic Ray Propagation Modeling," *IEEE J. Ocean. Eng.*, 2023. [[DOI]](https://doi.org/10.1109/joe.2023.3292417)

**PINN training** (Loss; Sim.+Meas.)

- Li et al., "Adaptive physics-informed neural networks for underwater acoustic field prediction," *JASA Express Lett.*, 2025. [[DOI]](https://doi.org/10.1121/10.0036834)
- Marques et al., "Stable adaptive training for physics-informed neural networks in acoustic wave propagation," *JASA Express Lett.*, 2025. [[DOI]](https://doi.org/10.1121/10.0039767)
- Gao et al., "Spectrum-adaptive physics-informed neural network for rapid ocean acoustic field prediction," *JASA Express Lett.*, 2026. [[DOI]](https://doi.org/10.1121/10.0043595)
- Tang et al., "Physics-informed neural network with pretraining optimization for ocean acoustic field prediction," *J. Acoust. Soc. Amer.*, 2025. [[DOI]](https://doi.org/10.1121/10.0039871)

**Structural radiation** (Architecture; Sim.)

- Xi et al., "FEM-PIKFNN for underwater acoustic propagation induced by structural vibrations in different ocean environments," *Comput. Math. Appl.*, 2024. [[DOI]](https://doi.org/10.1016/j.camwa.2024.09.007)

**SSP inversion** (Loss; Data, Architecture; Meas.)

- Qu et al., "Full-Depth Inversion of the Sound Speed Profile Using Remote Sensing Parameters via a Physics-Informed Neural Network," *Remote Sens.*, 2026. [[DOI]](https://doi.org/10.3390/rs18030438)
- Xu et al., "Enhanced Inversion of Sound Speed Profile Based on a Physics-Inspired Self-Organizing Map," *Remote Sens.*, 2025. [[DOI]](https://doi.org/10.3390/rs17010132)

**Tomography** (Loss; Data; Sim.)

- Saha et al., "Leveraging sound speed dynamics and generative deep learning for ray-based ocean acoustic tomography," *JASA Express Lett.*, 2025. [[DOI]](https://doi.org/10.1121/10.0036312)
- Huang et al., "Collaborating Ray Tracing and AI Model for AUV-Assisted 3-D Underwater Sound-Speed Inversion," *IEEE J. Ocean. Eng.*, 2021. [[DOI]](https://doi.org/10.1109/joe.2021.3066780)

**Receivers, positioning, AUV links** (Data; Sim.)

- Zhang et al., "Deep learning based underwater acoustic OFDM communications," *Appl. Acoust.*, 2019. [[DOI]](https://doi.org/10.1016/j.apacoust.2019.04.023)
- Mahmutoglu, "Physics-Based Neural Network Approach for 2D Underwater Acoustic Positioning Using Time-of-Arrival," *IEEE Access*, 2026. [[DOI]](https://doi.org/10.1109/access.2026.3695355)
- McCarthy et al., "Reduced-Order Machine-Learning Model for Transmission Loss Prediction in Underwater Acoustics," *IEEE J. Ocean. Eng.*, 2023. [[DOI]](https://doi.org/10.1109/joe.2023.3291004)

#### Underwater optical

**Adaptive modulation** (Architecture; Sim.)

- Singh, "Design of a Framework for Machine Learning-Based SNR Prediction and Physics-Guided Neural Network for Adaptive Modulation in Underwater Optical Wireless Links," *IEEE Trans. Commun.*, 2026. [[DOI]](https://doi.org/10.1109/tcomm.2025.3646812)

**Turbulence compensation** (Architecture, operator; Sim.+Meas.)

- Hu et al., "Physics-driven untrained neural network for vortex beam compensation in adaptive optics aided underwater wireless optical communications," *Opt. Express*, 2024. [[DOI]](https://doi.org/10.1364/oe.541188)
- Zhang et al., "Single-Pass Wavefront Reconstruction via Depth Heterogeneity Self-Supervised Neural Operator for Turbulence Correction," *Laser Photon. Rev.*, 2025. [[DOI]](https://doi.org/10.1002/lpor.202500909)

**Noise suppression** (Loss; Sim.+Meas.)

- Liu et al., "Effective multiplicative noise suppression for underwater wireless optical communication via a three-branch physics-informed network," *Appl. Opt.*, 2026. [[DOI]](https://doi.org/10.1364/ao.610203)

**End-to-end design** (Architecture; Sim.+Meas.)

- Xiao et al., "Model-free autoencoder for adaptive optimization in turbulent underwater optical wireless communication systems," *Photon. Res.*, 2026. [[DOI]](https://doi.org/10.1364/prj.592449)
- Shalol et al., "Autoencoder-driven MIMO architecture for underwater optical wireless communications systems," *J. Opt. Commun.*, 2025. [[DOI]](https://doi.org/10.1515/joc-2025-0399)

**RIS control** (Loss, operator; Sim.)

- Betancourt et al., "Physics-Informed Neural Operators as Trustworthy AI Agents for Autonomous Underwater IoT Networks," *IEEE Internet Things J.*, 2026. [[DOI]](https://doi.org/10.1109/jiot.2026.3710691)

**Channel simulation** (Data; Sim.)

- Xu et al., "Deep Learning for Dynamic Slant Channel Modeling in Underwater Wireless Optical Communications," *IEEE Internet Things J.*, 2026. [[DOI]](https://doi.org/10.1109/jiot.2025.3638694)

### Platform dynamics: orbits, aircraft, vessels, and underwater vehicles

#### Orbits

**Orbit determination** (Loss; Sim.)

- Loshelder et al., "Orbit Determination Using Physics-Informed Neural Networks," *Proc. AIAA SCITECH 2025 Forum*, 2025. [[DOI]](https://doi.org/10.2514/6.2025-1931)
- Scorsoglio et al., "A Physic-Informed Neural Network Approach to Orbit Determination," *J. Astronaut. Sci.*, 2023. [[DOI]](https://doi.org/10.1007/s40295-023-00392-w)
- Zhao et al., "Perturbation Orbit Prediction Method Based on Physics-Informed ResNet," *IFAC-PapersOnLine*, 2025. [[DOI]](https://doi.org/10.1016/j.ifacol.2025.11.304)

**Orbit prediction from TLE** (Loss; Architecture; Meas.)

- Mahmud et al., "Physics-informed neural network for predicting orbital parameters of Low Earth Orbit satellites using two line element dataset," *Adv. Space Res.*, 2026. [[DOI]](https://doi.org/10.1016/j.asr.2026.01.017)
- Subramanian et al., "Orbit Propagation from Historical Data using Physics-informed Neural ODEs," *Proc. International Conference on Machine Learning and Applications (ICMLA)*, 2023. [[DOI]](https://doi.org/10.1109/icmla58977.2023.00248)

**Onboard orbit prediction** (Hybrid, operator; Meas.)

- Zhang et al., "AutoOrbit: Physics-Informed Satellite Orbit Prediction," *Proc. 32nd ACM SIGKDD Conference on Knowledge Discovery and Data Mining V.2*, 2026. [[DOI]](https://doi.org/10.1145/3770855.3818960)

**Unmodeled accelerations** (Hybrid; Hybrid, Data; Sim.)

- Varey et al., "Physics-Informed Neural Networks for Satellite State Estimation," *Proc. IEEE Aerospace Conference*, 2024. [[DOI]](https://doi.org/10.1109/aero58975.2024.10521414)
- Calderon et al., "Refining satellite trajectories with celestial body features using neural networks," *Expert Syst. Appl.*, 2025. [[DOI]](https://doi.org/10.1016/j.eswa.2025.127453)

**Conjunction screening** (Loss, operator; Sim.)

- Otto et al., "Machine learning meets Kepler: Inverting Kepler's equation for All vs All conjunction analysis," *Mach. Learn., Sci. Technol.*, 2024. [[DOI]](https://doi.org/10.1088/2632-2153/ad51cc)

#### Aircraft

**UAV dynamics** (Loss; Sim.+Meas.)

- Gu et al., "Physics-informed Neural Network for Quadrotor Dynamical Modeling," *Robot. Auton. Syst.*, 2024. [[DOI]](https://doi.org/10.1016/j.robot.2023.104569)
- Bianchi et al., "Physics-Informed Neural Networks for Unmanned Aerial Vehicle System Estimation," *Drones*, 2024. [[DOI]](https://doi.org/10.3390/drones8120716)
- Wang et al., "PI-WAN: A Physics-Informed Wind-Adaptive Network for Quadrotor Dynamics Prediction in Unknown Environments," *Proc. IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)*, 2025. [[DOI]](https://doi.org/10.1109/iros60139.2025.11247234)

**UAV wind estimation** (Loss; Sim.)

- Tian et al., "Local Three-Dimensional Wind Estimation for Fixed-Wing UAVs via a Physics-Informed GRU with Measurement-Noise-Adaptive Kalman Smoothing," *Drones*, 2026. [[DOI]](https://doi.org/10.3390/drones10090712)

#### Vessels

**Vessel trajectory** (Loss; Hybrid; Meas.)

- Alam et al., "Physics-Informed Neural Networks for Vessel Trajectory Prediction: Learning Time-Discretized Kinematic Dynamics via Finite Differences," *Proc. 19th International Symposium on Spatial and Temporal Data*, 2025. [[DOI]](https://doi.org/10.1145/3748777.3748779)
- Zhu et al., "An AIS Data-Driven Hybrid Approach to Ship Trajectory Prediction," *IEEE Trans. Syst., Man, Cybern., Syst.*, 2025. [[DOI]](https://doi.org/10.1109/tsmc.2024.3458469)

**Vessel trajectory** (Architecture; Meas.)

- Xia et al., "Safety-screened physics-informed hierarchical diffusion for near-real-time AIS-based vessel trajectory prediction," *Front. Mar. Sci.*, 2026. [[DOI]](https://doi.org/10.3389/fmars.2026.1929840)

**Surface currents** (Loss; --)

- Zhang et al., "Surface current prediction based on a physics-informed deep learning model," *Appl. Ocean Res.*, 2024. [[DOI]](https://doi.org/10.1016/j.apor.2024.104005)

#### Underwater vehicles

**AUV dynamics and control** (Loss; Sim.)

- Zhao et al., "Research on Modeling Method of Autonomous Underwater Vehicle Based on a Physics-Informed Neural Network," *J. Mar. Sci. Eng.*, 2024. [[DOI]](https://doi.org/10.3390/jmse12050801)
- Zhao et al., "Physics-Informed AUV Modeling Method and Application Under Current Disturbances," *Proc. 6th International Conference on Robotics and Computer Vision (ICRCV)*, 2024. [[DOI]](https://doi.org/10.1109/icrcv62709.2024.10758602)
- Liu et al., "Research on model predictive control of autonomous underwater vehicle based on physics informed neural network modeling," *Ocean Eng.*, 2024. [[DOI]](https://doi.org/10.1016/j.oceaneng.2024.117844)
- Amer et al., "Modelling of Underwater Vehicles using Physics-Informed Neural Networks with Control," *Proc. International Joint Conference on Neural Networks (IJCNN)*, 2025. [[DOI]](https://doi.org/10.1109/ijcnn64981.2025.11228873)

**AUV long-horizon prediction** (Architecture; Sim.)

- Jin et al., "Physics-Informed Dynamics Modeling: Accurate Long-Term Prediction of Underwater Vehicles with Hamiltonian Neural ODEs," *J. Mar. Sci. Eng.*, 2025. [[DOI]](https://doi.org/10.3390/jmse13112091)

**AUV navigation** (Hybrid; Meas.)

- Mo et al., "A Hybrid Physics-Data-Driven Navigation Method for AUVs Fusing Hydrographic Information With INS/DVL Integration," *IEEE Sensors J.*, 2026. [[DOI]](https://doi.org/10.1109/jsen.2026.3674924)

**AUV hydrodynamics** (Architecture, Data; Sim.)

- Liu et al., "CFD-driven physics-informed generative adversarial networks for predicting AUV hydrodynamic performance," *Ocean Eng.*, 2024. [[DOI]](https://doi.org/10.1016/j.oceaneng.2024.119638)

## Datasets, simulators, and software

Public resources for physics-informed learning in SAGSIN (Table X of the survey). "Reviewed works" says whether a work of the survey uses the resource (✓) or not yet (–). Each resource has its own license or terms of use.

| Segment | Resource | Type | Use for physics-informed learning | Reviewed works | Links |
|---|---|---|---|---|---|
| Space | TLE records and the SGP4 propagator | Data, model | Orbit inputs, and baseline of orbit prediction | ✓ | [CelesTrak](https://celestrak.org/NORAD/elements/) · [python-sgp4](https://github.com/brandon-rhodes/python-sgp4) · [Paper](https://doi.org/10.2514/6.2006-6753) |
| Space | Orbcomm Doppler dataset | Measured | Ten days of measured Doppler shifts of LEO satellites, to test Doppler predictors | – | [Data](https://doi.org/10.34810/DATA3383) · [Paper](https://doi.org/10.1016/j.dib.2026.113387) |
| Space | 3GPP NTN channel models (TR 38.811, TR 38.821) | Standard | Simulated LEO channels | ✓ | 3GPP technical reports |
| Space | OpenNTN | Simulator | Open-source simulation of NTN channels | – | [Code](https://github.com/ant-uni-bremen/OpenNTN) · [Paper](https://doi.org/10.1109/WSA65299.2025.11202820) |
| Space | ITU-R P.618, P.676, and P.840 | Standard | Physics prior of rain, gas, and cloud attenuation | ✓ | ITU-R recommendations |
| Space | Hypatia | Simulator | LEO network topology and routing over time, for learned network control | – | [Code](https://github.com/snkas/hypatia) · [Paper](https://doi.org/10.1145/3419394.3423635) |
| Air and ground | AERPAW air-to-ground dataset | Measured | UAV channel sounding and path loss at 3.4 GHz, to test air-to-ground path loss models | – | [Data](https://doi.org/10.5061/dryad.2ngf1vj4r) · [AERPAW](https://aerpaw.org/) |
| Air and ground | ARA wireless living lab | Testbed | Measured radio maps | ✓ | [ARA](https://arawireless.org/) |
| Air and ground | Vienna 4G/5G drive-test dataset | Measured | Urban drive tests of LTE and 5G, to test radio maps on unseen routes | – | [Paper](https://doi.org/10.1038/s41597-026-08259-z) |
| Air and ground | RadioMapSeer | Simulated | Path loss and ToA radio maps of urban scenes | ✓ | [Data](https://radiomapseer.github.io/) · [Paper](https://doi.org/10.48550/arXiv.2212.11777) |
| Air and ground | DeepMIMO | Simulated | Ray-traced mmWave and massive MIMO channels | – | [Data](https://deepmimo.net/) · [Paper](https://doi.org/10.48550/arXiv.1902.06435) |
| Air and ground | Sionna RT | Simulator | Differentiable ray tracing, for training data and the calibration of digital twins | ✓ | [Code](https://github.com/NVlabs/sionna-rt) · [Paper](https://doi.org/10.1109/gcwkshps58843.2023.10465179) |
| Sea surface | AIS vessel tracks | Data | Vessel trajectory prediction | ✓ | [NOAA AccessAIS](https://coast.noaa.gov/accessais/) |
| Sea surface | X-band propagation measurements | Measured | Point-to-point X-band propagation over the sea, to test duct and PE models | – | [Data](https://doi.org/10.5061/dryad.sbcc2fr61) · [Paper](https://doi.org/10.1029/2021RS007345) |
| Sea surface | PETOOL | Simulator | PE with evaporation duct models, for training data and baselines | – | [Paper](https://doi.org/10.1016/j.cpc.2020.107454) |
| Underwater | SWellEx-96 | Measured | Acoustic fields to test PINNs | ✓ | [Data](https://swellex96.ucsd.edu/) |
| Underwater | Underwater acoustic channel library | Measured | Time-varying impulse responses from field experiments, to test channel models | – | [Channels](https://uwa-channels.github.io/channels/) · [Data](https://doi.org/10.5281/zenodo.21287414) · [Paper](https://doi.org/10.48550/arXiv.2609.03207) |
| Underwater | KRAKEN and Bellhop | Simulator | Normal modes and rays, for training data and baselines | ✓ | [Acoustics Toolbox](https://github.com/oalib-acoustics/Acoustics-Toolbox) |
| Underwater | WOSS and DESERT | Simulator | Underwater network simulation with propagation models | – | [WOSS](https://woss.dei.unipd.it/) · [DESERT](https://github.com/signetlabdei/DESERT_Underwater) |
| Underwater | Argo floats | Data | Temperature and salinity profiles, as inputs of acoustic and optical models | ✓ | [Argo](https://argo.ucsd.edu/) · [Paper](https://doi.org/10.3389/fmars.2020.00700) |
| PIML software | DeepXDE | Library | PINNs for forward and inverse problems of differential equations | – | [Code](https://github.com/lululxvi/deepxde) · [Paper](https://doi.org/10.1137/19M1274067) |
| PIML software | NeuralOperator | Library | Neural operators, such as the Fourier neural operator | – | [Code](https://github.com/neuraloperator/neuraloperator) · [Paper](https://doi.org/10.48550/arXiv.2412.10354) |

## Citation

If you find this list useful, please cite the survey:

```bibtex
@article{jouhari2026physics,
  author  = {Jouhari, Mohammed and Benaddi, Hafsa and Guizani, Mohsen},
  title   = {Physics-Informed Machine Learning for Space-Air-Ground-Sea Integrated Networks: A Tutorial and Survey},
  journal = {IEEE Communications Surveys \& Tutorials},
  note    = {Submitted},
  year    = {2026}
}
```

## License

The list is released under the [MIT License](LICENSE).
