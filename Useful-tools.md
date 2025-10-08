## Bioinformatics and protein analysis tools

* [ExPASy proteomics](https://www.expasy.org/proteomics)
  * [ProtParam](https://www.expasy.org/resources/protparam) - quickly calculate your protein's MW, pI, extinction coefficient
  * [PeptideCutter](https://web.expasy.org/peptide_cutter/) - predict protease cleavage sites

* [Foldseek server](https://search.foldseek.com/search) - protein structure search
  * see also [Foldmason](https://search.foldseek.com/foldmason) - multiple protein structure alignment method ([paper](https://www.biorxiv.org/content/10.1101/2024.08.01.606130v1))

* [PDBSum](https://www.ebi.ac.uk/thornton-srv/databases/pdbsum/) - protein/ligand visualization of structures in 3D, residue conservation, 2D structure and interaction schematic diagrams, breakdown of protein motifs and active sites

* [LigPlot](https://www.ebi.ac.uk/thornton-srv/software/LigPlus/) - 2D ligand-protein interaction diagrams

* [MAGPIE](https://colab.research.google.com/github/glasgowlab/MAGPIE/blob/GoogleColab/MAGPIE_COLAB.ipynb) to visualize and analyze lots of protein-ligand interactions at once, with [tutorial](https://magpie-docs.readthedocs.io/en/latest/Introduction.html)

* [PDB-REDO](https://pdb-redo.eu/) - re-refine old or otherwise non-optimal X-ray crystal structures for a better model

## Protein structure/ensemble prediction

* [Alphafold multimer](https://cosmic-cryoem.org/tools/alphafoldmultimer/) on COSMIC2 (better than CoLab)

* [AlphaFold3 server](https://alphafoldserver.com/about)

* [Biogrid](https://thebiogrid.org/) - database of protein-protein interactions and evidence for these

* MSA subsampling methods to predict alternate conformations of proteins
  * [AF-Cluster](https://colab.research.google.com/github/HWaymentSteele/AF_Cluster/blob/main/AFcluster.ipynb) ([paper](https://www.nature.com/articles/s41586-023-06832-9))
  * [Rubenstein method](https://github.com/GMdSilva/gms_natcomms_1705932980_data) ([paper](https://www.nature.com/articles/s41467-024-46715-9))
  * [Cfold](https://github.com/GMdSilva/gms_natcomms_1705932980_data) ([paper](https://www.nature.com/articles/s41467-024-51507-2))

* [BioEmu CoLabFold](https://colab.research.google.com/github/sokrypton/ColabFold/blob/main/BioEmu.ipynb) - a machine learning method to emulate MD simulations ([preprint](https://www.biorxiv.org/content/10.1101/2024.12.05.626885v2))

## Protein design

* [RFdiffusion CoLab](https://colab.research.google.com/github/sokrypton/ColabDesign/blob/v1.1.1/rf/examples/diffusion.ipynb#scrollTo=TuRUfQJZ4vkM) - includes sequence design using ProteinMPNN and structure validation with AF2

* [ProteinMPNN CoLab](https://colab.research.google.com/github/sokrypton/ColabDesign/blob/v1.1.1/mpnn/examples/proteinmpnn_in_jax.ipynb)

* [DL4Proteins Notebook Series](https://github.com/Graylab/DL4Proteins-notebooks) from Gray Lab

* [Robetta Server](https://robetta.bakerlab.org/) and [Old Robetta Server](http://old.robetta.org/) - the old server includes legacy code for making fragment libraries, alanine scanning, and the DNA Interface Residue Scanning server

* [ProDomino](https://github.com/Niopek-Lab/ProDomino) - automated protein domain insertion program. [Paper](https://www.nature.com/articles/s41592-025-02741-z)