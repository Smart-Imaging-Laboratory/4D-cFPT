# 4D cine Fourier ptycho-tomography (cFPT)

**4D cine Fourier ptycho-tomography recovers gigavoxel volumes at camera framerates**

Qianhao Zhao<sup>1,†</sup>, Zhixuan Hong<sup>1,†,\*</sup>, Zhongtian Zheng<sup>1,†</sup>, Qiong Ma<sup>1</sup>, Zikun Ma<sup>1</sup>, Zhenyu Dong<sup>2</sup>, Nadia Upah<sup>3</sup>, Daniel Gage<sup>3</sup>, Ruihai Wang<sup>1</sup>, Bin Feng<sup>1</sup>, Maria G. Gervasi<sup>4</sup>, Qian Wu<sup>5</sup>, Mary Lipton<sup>6</sup>, Christopher Anderton<sup>6</sup>, Arunima Bhattacharjee<sup>6,\*</sup>, David Brady<sup>7</sup>, Changhuei Yang<sup>2</sup>, and Guoan Zheng<sup>1,\*</sup>

<sup>1</sup>Department of Biomedical Engineering, University of Connecticut, Storrs, CT 06269, USA  
<sup>2</sup>Department of Electrical Engineering, California Institute of Technology, Pasadena, CA 91125, USA  
<sup>3</sup>Department of Molecular and Cell Biology, University of Connecticut, Storrs, CT 06269, USA  
<sup>4</sup>Department of Animal Science, University of Connecticut, Storrs, CT 06269, USA  
<sup>5</sup>Department of Pathology and Laboratory Medicine, UConn Health, Farmington, CT 06030, USA  
<sup>6</sup>Integrated Discovery Sciences Directorate, Pacific Northwest National Laboratory, Richland, WA 99354, USA  
<sup>7</sup>Wyant College of Optical Sciences, University of Arizona, Tucson, AZ 85721, USA  
<sup>†</sup>These authors contributed equally to this work. <sup>\*</sup>Corresponding authors.

https://github.com/user-attachments/assets/11814582-d24c-4414-b664-2fd30947e6a0

## Abstract

Volumetric imaging typically assembles a volume from sequential measurements, and the specimen has to hold still throughout the scan. Here we present cine Fourier ptychographic tomography (cFPT), which recovers gigavoxel refractive-index volumes of living specimens at camera framerates. In cFPT, angle-varied illumination yields one intensity image per angle, and each image records the dynamic at one time point. We model the evolving volumes as dynamic 3D primitives whose positions and shapes vary over time. This representation replaces billions of unknown voxel values by millions of primitive parameters, turning an underdetermined problem into a well-constrained one. It also restores low-spatial-frequency components that conventional voxel-based reconstruction misses. Our exact-phase scattering model gives each slice its exact phase delay at every angle, instead of the usual Born or Rytov approximation. The joint fit over all frames exploits the temporal correlation of specimen dynamics, so each snapshot yields a full volume. We demonstrate cFPT on freely-moving nematodes, bacteriophage-host interactions, dividing embryos, lipid metabolism in yeast, and bacterial biofilms. With cFPT, living specimens no longer have to hold still for volumetric imaging. Each camera frame yields a gigavoxel volume, and the sequence forms a 4D movie.

## Key points
- Dynamic 3D primitives whose positions and shapes vary over time.
- Billions of voxel values replaced by millions of primitive parameters.
- Exact-phase scattering model instead of the Born or Rytov approximation.
- Joint fit over all frames, so each snapshot yields a full volume.
- Gigavoxel volumes recovered at the camera framerate.
- Living specimens no longer have to hold still for volumetric imaging.
- cFPT requires only an LED array added to an existing microscope, with no sample labelling, no laser and no other modification.

## Figures

<div align="center"><img src="figures/Fig1.jpg" width="820" alt="Fig. 1"></div>
<p><b>Fig. 1 | Principle of cine Fourier ptycho-tomography. a,</b> Experimental setup where a programmable LED array changes the illumination angle with every camera frame, so that each intensity image records the specimen at its own time point. <b>b,</b> The evolving volume is modelled as dynamic 3D Gaussian primitives whose positions and shapes vary over time; evaluating the primitives at the time of any camera frame (<i>t</i><sub>1</sub> to <i>t<sub>n</sub></i>) yields a full gigavoxel volume. <b>c,</b> Refractive-index volumes of a dynamic 3D sample. <b>d,</b> Exact-phase scattering model. Intensity profile across the image of a sphere illuminated at an NA of 0.75 (schematic, top left), calculated with the analytical Mie solution (black dashed line), the exact-phase model (red), the layered Born model (green) and the layered Rytov model (blue). <b>e,</b> Experimental demonstration of uniform phase transfer. Voxel-based recovery loses the low-spatial-frequency components whereas cFPT recovers a uniform refractive index of the microsphere.</p>
<br>

<div align="center"><img src="figures/Fig2.jpg" width="700" alt="Fig. 2"></div>
<p><b>Fig. 2 | 4D gigavoxel imaging of a freely moving nematode in water. a,</b> 3D refractive-index rendering of the moving nematode at one time point. Inset, dynamic 3D primitives of the boxed region. <b>b,</b> Magnified view of <b>a</b> (left) and orthogonal sections (right). <b>c,</b> Time-lapse volumes at <i>t</i><sub>ref</sub>, <i>t</i><sub>ref</sub>+5 s, and <i>t</i><sub>ref</sub>+10 s. The coloured curves in the first volume trace the motion trajectories of the dynamic primitives. <b>d,</b> Reconstruction with a static model. The stationary debris is recovered, but the moving nematode is not. <b>e,</b> Recovered sections at different depths, obtained without axial scanning. Also refer to Supplementary Video S2.</p>
<br>

<div align="center"><img src="figures/Fig3.jpg" width="820" alt="Fig. 3"></div>
<p><b>Fig. 3 | 4D imaging and motion tracking of moving pollen grains. a,</b> 3D refractive-index rendering of 4 pollen grains at the reference time. <b>b,</b> Magnified view of the region in <b>a</b>, showing both the dynamic 3D primitives (upper left) and the rendered refractive index (lower right). <b>c,</b> Recovered volumes at 3 time points. In the last volume, the 4 trajectories of the grains are shown with arrows indicating the orientation of each grain. <b>d,</b> Reconstruction of the same data with a static model, in which the grains are corrupted. <b>e,</b> Motion trajectories of the dynamic primitives at Δ<i>t</i> = 2, 6 and 25.2 s, overlaid on the recovered volume. <b>f,</b> Recovered lateral sections at different depths, resolving the exine and the spines. Also refer to Supplementary Video S3.</p>
<br>

<div align="center"><img src="figures/Fig4.jpg" width="820" alt="Fig. 4"></div>
<p><b>Fig. 4 | 4D label-free imaging of early pre-implantation embryo development. a,</b> 3D rendering of the embryo, with both the dynamic 3D primitives (upper left) and the refractive index (lower right). <b>b,</b> Rendered orthogonal sections, resolving the zona pellucida, the pronuclei and the nucleoli. <b>c,</b> Time-lapse volumes, with the dashed frame marking the section shown in <b>d</b>. <b>d,</b> Lateral sections at <i>z</i> = 30.0 µm, showing the spindle elongation, the cleavage furrow and the nucleoli of the daughter cells.</p>
<br>

<div align="center"><img src="figures/Fig5.jpg" width="820" alt="Fig. 5"></div>
<p><b>Fig. 5 | 4D imaging of lipid metabolism and osmotic response in <i>Yarrowia lipolytica</i>. a,</b> 3D rendering of a <i>Y. lipolytica</i> colony at <i>t</i> = 10 h, with both the dynamic 3D primitives (upper left) and the refractive index (lower right). <b>b,</b> The colony at <i>t</i> = 58 h, during the response to a sorbitol shock. Inset, refractive index of the three marked cells over about 20 s. <b>c,</b> Lateral sections of the boxed region in <b>a</b> at depths <i>z</i> = 4, 8, 12 and 16 µm, resolving lipid droplets and vacuoles (arrows). <b>d,</b> Lateral (top) and axial (bottom) sections of the boxed region in <b>b</b>, tracking the rapid rise in refractive index after the shock.</p>
<br>

<div align="center"><img src="figures/Fig6.jpg" width="760" alt="Fig. 6"></div>
<p><b>Fig. 6 | Label-free 4D imaging of bacteriophage infection and of a <i>Klebsiella</i> biofilm. a,</b> 3D refractive-index rendering of <i>Escherichia coli</i> infected by bacteriophage T4 at the reference time point (left) and magnified view of the dotted region (right), with both refractive index (upper left) and dynamic 3D primitives (lower right). The white box marks the region shown in <b>b</b>. <b>b,</b> Time-lapse sections of a single cell at different time points and refractive index of the outlined cell as a function of time (right). The outline marks the tracked cell and the arrow the accumulation of virions before lysis. The index rises as virions accumulate and drops abruptly on lysis. <b>c,</b> 3D refractive-index rendering of a <i>Klebsiella</i> colony (top) and its x-z section (bottom). <b>d,</b> Lateral sections of the colony at different depths. For phage-host infection, also refer to Supplementary Video S5.</p>
<br>

<details>
<summary><b>Extended Data figures</b></summary>

<div align="center"><img src="figures/ExtendedDataFig1.jpg" width="820" alt="Extended Data Fig. 1"></div>
<p><b>Extended Data Fig. 1 | Uniform phase transfer with different primitive kernels and conventional voxel. a,</b> Shapes of the Gaussian, Beta, Kaiser-Bessel and Student-t kernels and of a conventional voxel. <b>b,c,</b> Lateral (x-y) sections of a microsphere recovered with each representation at depths <i>z</i> = 21.5 µm (<b>b</b>) and 16.5 µm (<b>c</b>). <b>d,</b> Axial (x-z) sections of the same microsphere. Insets, profiles of the refractive-index contrast along the dashed lines. The four kernels recover a uniform refractive index across the sphere, whereas the voxel grid loses the low-spatial-frequency components.</p>
<br>

<div align="center"><img src="figures/ExtendedDataFig2.jpg" width="820" alt="Extended Data Fig. 2"></div>
<p><b>Extended Data Fig. 2 | Refractive-index recovery of moving microspheres. a,</b> Time-lapse volumes of microspheres at the reference time <i>t</i><sub>ref</sub> and at Δ<i>t</i> = 1.8 and 3.6 s. The dashed circle marks the position of the boxed microsphere at <i>t</i><sub>ref</sub> and the arrow its displacement. <b>b,</b> Lateral sections of the boxed poly(methyl methacrylate) microsphere (~14 µm in diameter) at the three time points and profiles of the refractive-index contrast Δ<i>n</i> along the red dashed lines. The profile at <i>t</i><sub>ref</sub> (black dashed line) is overlaid on the later profiles (red), showing that the profile is preserved during motion.</p>
<br>

<div align="center"><img src="figures/ExtendedDataFig3.jpg" width="700" alt="Extended Data Fig. 3"></div>
<p><b>Extended Data Fig. 3 | 4D gigavoxel volumetric imaging of a moving nematode. a,</b> 3D refractive-index rendering of the nematode at one time point. The dotted curve marks the body axis and the boxes the regions shown in <b>c</b> and <b>d</b>. <b>b,</b> Longitudinal section along the body axis. <b>c,</b> Lateral sections of the terminal-bulb region at depths <i>z</i> = 9.5, 12, 14.5 and 19 µm, resolving the grinder, the terminal bulb, the isthmus, the intestine, the body wall and granules. <b>d,</b> Lateral sections of the anterior pharynx at <i>z</i> = 13, 14.5, 16 and 17.5 µm, showing the pharyngeal lumen and the body wall. Also refer to Supplementary Video S2.</p>
<br>

<div align="center"><img src="figures/ExtendedDataFig4.jpg" width="820" alt="Extended Data Fig. 4"></div>
<p><b>Extended Data Fig. 4 | Dynamic primitives are required to recover a moving nematode. a,</b> Refractive index recovered with dynamic 3D primitives, shown at Δ<i>t</i> = 1.8 s with respect to the reference time point <i>t</i><sub>ref</sub>. Boxes mark regions 1 and 2. <b>b,</b> Recovery from the same data with static 3D primitives, which assume a stationary object. The stationary debris is recovered, but the moving nematode is not. <b>c,</b> Regions 1 (top) and 2 (bottom) recovered with dynamic primitives at the reference time <i>t</i><sub>ref</sub> and at Δ<i>t</i> = 1.8 and 3.6 s. Insets, change in refractive index since <i>t</i><sub>ref</sub>. <b>d,</b> The same regions recovered with the static model, in which the structure of the nematode is lost. Also refer to Supplementary Video S2.</p>
<br>

<div align="center"><img src="figures/ExtendedDataFig5.jpg" width="820" alt="Extended Data Fig. 5"></div>
<p><b>Extended Data Fig. 5 | Dynamic primitives are required to recover moving and rotating pollen grains. a,</b> Refractive index recovered with dynamic 3D primitives, shown at Δ<i>t</i> = 1.8 s. Dashed boxes mark regions 1 and 2. <b>b,</b> Recovery from the same data with static 3D primitives, which assume a stationary object. <b>c,</b> Regions 1 (top) and 2 (bottom) recovered with dynamic primitives at the reference time <i>t</i><sub>ref</sub> and at Δ<i>t</i> = 1.8 and 3.6 s. Cyan outlines mark the positions of the grains at <i>t</i><sub>ref</sub>. <b>d,</b> The same regions recovered with the static model, in which the grains are blurred and their surface structure is lost. Also refer to Supplementary Video S3.</p>
<br>

<div align="center"><img src="figures/ExtendedDataFig6.jpg" width="820" alt="Extended Data Fig. 6"></div>
<p><b>Extended Data Fig. 6 | 4D imaging of a swimming <i>Paramecium</i>. a,</b> 3D rendering of the <i>Paramecium</i>, divided along the diagonal into the dynamic 3D primitives (upper left) and the refractive index (lower right). <b>b,</b> Magnified view of the boxed region in <b>a</b> with orthogonal (y-z and x-z) projections. <b>c,</b> Time-lapse volumes at the reference time <i>t</i><sub>ref</sub> and at Δ<i>t</i> = 25.2, 50.4 and 75.6 s. Also refer to Supplementary Video S4.</p>
<br>

<div align="center"><img src="figures/ExtendedDataFig7.jpg" width="820" alt="Extended Data Fig. 7"></div>
<p><b>Extended Data Fig. 7 | Dynamic primitives represent specimens beyond the detector field of view.</b> Dashed boxes mark the detector field of view (FOV); the region outside is not measured. <b>a,</b> Refractive-index renderings of pollen grains leaving the FOV, at the reference time <i>t</i><sub>ref</sub> and at Δ<i>t</i> = 5.7, 11.4 and 15.1 s. The primitives persist after the grains have crossed the edge of the FOV (arrow). <b>b,</b> A <i>Paramecium</i> leaving the FOV, at <i>t</i><sub>ref</sub> and at Δ<i>t</i> = 8.4, 16.8 and 25.2 s. <b>c,</b> A nematode entering the FOV, at <i>t</i><sub>ref</sub> and at Δ<i>t</i> = 14.2, 28.4 and 37.8 s. The joint fit over all frames places primitives outside the FOV at <i>t</i><sub>ref</sub> (arrow); by Δ<i>t</i> = 37.8 s all primitives have entered the FOV.</p>
<br>

<div align="center"><img src="figures/ExtendedDataFig8.jpg" width="820" alt="Extended Data Fig. 8"></div>
<p><b>Extended Data Fig. 8 | 4D imaging of lipid metabolism in a growing <i>Yarrowia lipolytica</i> colony. a,</b> 3D refractive-index renderings of the colony at the reference time <i>t</i><sub>ref</sub> and at Δ<i>t</i> = 3.6, 7.8 and 13.2 h. <b>b,</b> Lateral sections of the boxed region in <b>a</b> at a single depth (<i>z</i> = 1.4 µm) at different time points, revealing the consumption of lipid droplets over time. Arrows mark a lipid droplet (first frame) and a vacuole (last frame). <b>c,</b> Lateral sections at different depths of one time point. <b>d,</b> Axial sections at <i>y</i> = 77.5 µm at different time points, showing the colony growing from a monolayer to multiple layers.</p>
<br>

<div align="center"><img src="figures/ExtendedDataFig9.jpg" width="820" alt="Extended Data Fig. 9"></div>
<p><b>Extended Data Fig. 9 | Population-scale lysis of <i>Escherichia coli</i> by bacteriophage T4.</b> 3D refractive-index renderings of the full field of view at <i>t</i> = 0, 25, 50 and 75 min. The bacteria lyse one after another, and the population thins as the infection proceeds. Also refer to Supplementary Video S5.</p>
<br>

<div align="center"><img src="figures/ExtendedDataFig10.jpg" width="760" alt="Extended Data Fig. 10"></div>
<p><b>Extended Data Fig. 10 | Dynamic primitives are required to capture the lysis of single bacteria. a,</b> Refractive index recovered with dynamic 3D primitives at the reference time. <b>b,</b> Recovery from the same data with static 3D primitives. <b>c,</b> Regions 1–3 recovered with dynamic primitives at three time points each. Arrows mark a cell before, during and after lysis. <b>d,</b> The same regions recovered with the static model. Each lysing cell appears in a single state that averages the sequence. It is a faint remnant in region 1, where the cell lyses early, a cell of reduced refractive index in region 2, where it lyses midway, and a nearly intact cell in region 3, where it lyses late. In all three regions the static model misses the process of lysis.</p>

</details>

## Code and data
The reconstruction code and the experimental datasets are available on Zenodo; a DOI will be provided upon acceptance. 

## Citation
Qianhao Zhao, Zhixuan Hong, Zhongtian Zheng, Qiong Ma, Zikun Ma, Zhenyu Dong, Nadia Upah, Daniel Gage, Ruihai Wang, Bin Feng, Maria G. Gervasi, Qian Wu, Mary Lipton, Christopher Anderton, Arunima Bhattacharjee, David Brady, Changhuei Yang, and Guoan Zheng, "4D cine Fourier ptycho-tomography recovers gigavoxel volumes at camera framerates", arXiv preprint [arXiv:2612.30860](https://arxiv.org/abs/2612.30860) (2026). https://doi.org/10.48550/arXiv.2612.30860

```bibtex
@article{zhao2026cfpt,
  title   = {4D cine Fourier ptycho-tomography recovers gigavoxel volumes at camera framerates},
  author  = {Zhao, Qianhao and Hong, Zhixuan and Zheng, Zhongtian and Ma, Qiong and Ma, Zikun and Dong, Zhenyu and Upah, Nadia and Gage, Daniel and Wang, Ruihai and Feng, Bin and Gervasi, Maria G. and Wu, Qian and Lipton, Mary and Anderton, Christopher and Bhattacharjee, Arunima and Brady, David and Yang, Changhuei and Zheng, Guoan},
  journal = {arXiv preprint arXiv:2612.30860},
  year    = {2026},
  doi     = {10.48550/arXiv.2612.30860}
}
```

The figures and videos on this page are from the manuscript and are © the authors.
