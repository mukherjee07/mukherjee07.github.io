---
layout: single
title: "Research"
permalink: /Research/
date: 2025-6-20
categories: pages
toc: true
toc_label: "Project"
toc_icon: "columns"
---
My primary research lies in the intersection of computational simulation methods, machine learning models, and material science. I am deeply interested in applying the right computational methodology to discover structure-property relationships of material systems. In my PhD journey, I have been mostly involved in gas-solid systems, and in my postdoctoral work I have extended this to gas transport in polymeric membranes, but I am open to investigate other systems as well. Some of the projects I have been involved are listed below (For publications please refer to the publication page):

### Gas-conditioned message passing neural network for predicting permeability in polymeric membranes (accepted in Digital Discovery)
* Conceived and developed the gas-conditioned message passing neural network, abbreviated as GC-MPNN, where the polymer repeat unit is encoded as a molecular graph and the gas is encoded separately through thermodynamic, kinetic, and electrostatic descriptors (when I say 'gas-conditioned' I am referring to a single model that takes the gas as an input, instead of training a separate model for every gas).
* Demonstrated through a leave-one-gas-out validation that the model can predict permeability of a gas that was never seen during training, with R<sup>2</sup> of 0.86-0.96 for five of the six gases and a Pearson correlation of 0.77-0.89 for the unseen hydrocarbons.
* Found that the kinetic descriptors (kinetic diameter and diffusion volume) transfer best to an unseen gas, and that a few labelled samples of the new gas, picked through an ensemble-based active learning, raise the R<sup>2</sup> to about 0.95 for all the six gases. For more details, visit the github page of the project.
[[Github]](https://github.com/mukherjee07/gc_mpnn)
[[Preprint]](https://doi.org/10.26434/chemrxiv.15010381/v2)
<img width="1891" height="940" alt="GC_MPNN_workflow-screenshot" src="https://github.com/user-attachments/assets/a4448c6b-e51a-4bd7-8dac-b900f80a4136" />

### Investigating the role of electrostatic distribution/configuration in tuning water vapor adsorption
* Applied an advanced monte carlo protocol (continuous fractional component grand canonical monte carlo), abbreviated as CFC-GCMC to find equilibrated water loadings at the desired operating conditions (in terms of temperature and pressure)
* Found a special case of an electrostatic configuration than can make the nanopore adsorb water at much lower pressure and this behaviour is proportional to charge strength/magnitude q (when I say 'configuration' I am referring to arrangement of charged sites in a different order/pattern ('configuration') but of same magnitude) 
* Analysis of local environment reveals a unique behaviour of this configuration in terms of host-adsorbate energies (coulombic part), hydrogen bonding, as well as orientational order. For details, we encourage to refer to the published paper.
[[Github]](https://github.com/mukherjee07/water_vapor_adsorption_modeling/tree/main/)
[[Publication]](https://doi.org/10.1021/acs.langmuir.5c01303)
![TOC_new](https://github.com/user-attachments/assets/e929c34a-9916-47cf-a223-102aa50f5e56)

{% include figure image_path="/assets/images/water_clusters_ICC.png" alt="Water clusters at saturation inside the AA, AR, AAR, Inner and Outer pores" caption="Water clusters at saturation (4.157 kPa, 300 K) inside the five electrostatic configurations (d = 11.76 Å): AA holds a larger, hexagonal cluster; the others hold pentagonal ones" %}


### Gaussian process transfer active learning for gas mixture adsorption in MOFs (collaborated with Ashiat Bakare)
* A transfer active learning framework, abbreviated as TAL, led by Ashiat Bakare (a graduate student I mentored at Notre Dame), which combines active learning with transfer learning so that what is learnt from pure-gas adsorption carries over to the prediction of mixture adsorption (or of a different gas) in MOFs.
* TAL is built on Gaussian process regression (stacked single-task regression and co-kriging), and it outperforms ideal adsorbed solution theory (IAST) for all the systems tested, while also avoiding the large early-stage errors (the 'cold start') of standard active learning.
* The learned correlations between systems also show which pure-gas data are most informative for a given target and adsorption region. For more details, refer to the published paper.
[[Publication]](https://doi.org/10.1039/D6DD00631K)

### Active learning for efficient navigation of multi-component gas adsorption landscapes in a MOF
* Designed a Active learning workflow to predict gas mixture adsorption in MOFs (CO<sub>2</sub>-CH<sub>4</sub>, Xe-Kr, and H<sub>2</sub>S-CO<sub>2</sub>).
* Developed an accuracy-based protocol as a stoppage criteria for the Active learning on gas mixture
adsorption in MOFs for a pressure-mole fraction and also for pressure-mole fraction-temperature phase
space (CO<sub>2</sub>-CH<sub>4</sub>, Xe-Kr, and H<sub>2</sub>S-CO<sub>2</sub>). For more details, visit the github page of the project.
[[Github]](https://github.com/mukherjee07/Active-Learning-for-multicomponent-adsorption-in-a-MOF/tree/main/)
[[Publication]](https://doi.org/10.1039/D3DD00106G)
{% include figure image_path="/assets/images/AL_Outline_new.png" caption="Active learning workflow for modeling gas mixtures adsorption in a MOF" %}

### Sequential design of Pure component adsorption simulation in MOFs
* Implemented an Active learning protocol (using Gaussian Process regressions) to predict CH<sub>4</sub> and CO<sub>2</sub> adsorption in a Cu-BTC metal-organic framework (MOF) for a temperature-pressure phase space, and demonstrated a reduction of 97-98% of the total data requirement with comparable accuracy to high-fidelity monte carlo simulations. For more details, visit the github link or the publication landing page of the project.
[[Github]](https://github.com/mukherjee07/Sequential-design-adsorption-for-small-molecules-in-MOFs)
[[Publication]](https://pubs.rsc.org/en/content/articlelanding/2022/me/d1me00138h/unauth)
{% include figure image_path="/assets/images/AL_workflow.png" caption="Active learning workflow for modeling single component gas adsorption in a MOF" %}

### Discovery of nanoporous materials for a multi-purpose gas sensor from the CoRE MOF database (collaborated with Jack Gonzalez)
* Led and assisted an undergraduate student, Jack Gonzalez, to calculate selectivity of 30 gas mixtures (all combinations of CO<sub>2</sub>, N<sub>2</sub>, N<sub>2</sub>O, O<sub>2</sub>, CH<sub>4</sub>, and H<sub>2</sub>O) on the CoRE-MOF database (> 9000 structures), performed the structure-property analysis, and recommended MOF candidates for gas sensing. For more details, visit the github link or the publication landing page of the project.
[[Github]](https://github.com/JackTGonzalez/Sensor-Modeling)
[[Publication]](https://pubs.acs.org/doi/abs/10.1021/acs.jced.2c00443)
{% include figure image_path="/assets/images/TOC.png" caption="Computational workflow for discovery of sensor candidate materials from the CoRE database" %}

### Machine learning and descriptor selection for the computational discovery of metal-organic frameworks (Review Project)
* Through my literature review work, a paper was published which highlighted how machine learning and specific descriptors (chemical or physical features fed to a machine learning model) were used to design and discover new MOFs. The papers also includes many pedagogical introduction to the field of MOFs, Machine learning, feature selection, as well commentary on the future of the domain.
[[Publication]](https://www.tandfonline.com/doi/full/10.1080/08927022.2021.1916014)
{% include figure image_path="/assets/images/ML_workflow_final.png" caption="Typical computational workflow adopted for building ML model for MOF related systems" %}
