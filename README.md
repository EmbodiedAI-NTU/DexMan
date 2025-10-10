## DexMan: Learning Bimanual Dexterous Manipulation from Human and Generated Videos
![teaser-1](https://github.com/user-attachments/assets/4327fa6a-732a-4bd9-88d2-8f41ecd23592)

[[paper]](https://arxiv.org/abs/2510) [[website]](https://dexman2026.github.io/) 

## 🙏 Acknowledgement
Some code and ideas in this project are adapted from the following excellent works. I am grateful to their authors for making these resources available:

<details>
<summary><b>🔹 RL Training</b></summary>

- [IsaacGymEnvs](https://github.com/isaac-sim/IsaacGymEnvs)  
- [rl_games](https://github.com/Denys88/rl_games)  
- [ManipTrans](https://github.com/ManipTrans/ManipTrans)  
- [OakInk2](https://oakink.net/v2/)  
- [TACO](https://taco2024.github.io/)  
- [Genesis](https://github.com/Genesis-Embodied-AI/Genesis)

</details>

<details>
<summary><b>🔹 Digital Twin</b></summary>

- [OWLv2](https://github.com/inuwamobarak/OWLv2)  
- [sam2](https://github.com/facebookresearch/sam2)  
- [vggt](https://github.com/facebookresearch/vggt)  
- [SpaTrackerV2](https://github.com/henry123-boy/SpaTrackerV2)  
- [FoundationPose](https://github.com/NVlabs/FoundationPose)  
- [Any6D](https://github.com/taeyeopl/Any6D)  
- [TRELLIS](https://github.com/microsoft/TRELLIS)  
- [HaMeR](https://github.com/geopavlakos/hamer)  

</details>

## TODOs
  - [ ] Release `Neural IK Tracker` for Fingers  
  - [ ] Release `DexMan` RL Script in `IsaacGym` and `IsaacLab` 
  - [ ] Release `video-to-simulator` Pipeline  

## Contributions
This work was a collaborative effort with the following main contributions:

- **Jhen Hsieh** ([@spen2005](https://github.com/spen2005)): Video-to-simulator pipeline design and implementation, RL training, and system integration  
- **Kuan-Hsun Tu** ([@syun413](https://github.com/syun413)): Image to object mesh pipeline development, Any6d setup and experiments, pose estimation ablation studies, environments setup, website development, and manuscript preparation
- **Kuo-Han Hung** ([@khhung-906](https://github.com/khhung-906)): Object selection and mesh generation pipeline, genesisIK testing, and manuscript preparation
