.. SpaTemporal documentation master file, created by
   sphinx-quickstart on Thu Jun  4 17:14:00 2026.
   You can adapt this file completely to your liking, but it should at least
   contain the root `toctree` directive.

SpaTemporal: a deep temporal-aware framework for developmental trajectory reconstruction from spatiotemporal transcriptomics
=======================================

.. toctree::
   :hidden:

   Home <self>

.. toctree::
   :caption: Tutorials
   :maxdepth: 1

   Tutorial_Align_MOE
   Tutorial_Align_Axolotl
   Tutorial_Align_Alzheimer
   Tutorial_Integration_MOE
   Tutorial_Integration_MOB
   Tutorial_Integration_Axolotl
   Tutorial_Integration_Alzheimer
   Tutorial_Trajectory_MOE
	

Overview of SpaTemporal
==================
.. image:: SpaTemporal_overview.jpg
   :width: 600

Installation
============

First, clone the SpaTemporal repository.

.. code-block:: bash

   git clone https://github.com/JinyunNiu/SpaTemporal.git
   cd SpaTemporal

We recommend creating a separate conda environment for running SpaTemporal.

.. code-block:: bash

   # Create a conda environment
   conda create -n SpaTemporal python=3.9 -y

   # Activate the environment
   conda activate SpaTemporal

Install PyTorch and PyTorch Geometric (PyG) according to your
hardware configuration. Choose one of the following two options.

**CPU only**

.. code-block:: bash

   conda install -y pytorch==2.2.2 torchvision==0.17.2 torchaudio==2.2.2 cpuonly -c pytorch

   pip install torch-geometric==2.6.1

   pip install torch-scatter==2.1.2 torch-sparse==0.6.18 torch-cluster==1.6.3 torch-spline-conv==1.2.2 -f https://data.pyg.org/whl/torch-2.2.0+cpu.html

**GPU available (CUDA 12.1)**

.. code-block:: bash

   conda install -y pytorch==2.2.2 torchvision==0.17.2 torchaudio==2.2.2 pytorch-cuda=12.1 -c pytorch -c nvidia

   pip install torch-geometric==2.6.1

   pip install torch-scatter==2.1.2 torch-sparse==0.6.18 torch-cluster==1.6.3 torch-spline-conv==1.2.2 -f https://data.pyg.org/whl/torch-2.2.0+cu121.html

For other PyTorch and CUDA versions, please refer to the
`PyTorch installation guide <https://pytorch.org/get-started/previous-versions/>`_
and the
`PyTorch Geometric installation guide <https://pytorch-geometric.readthedocs.io/en/latest/install/installation.html>`_.

Install R and mclust for model-based clustering.

.. code-block:: bash

   conda install -y -c conda-forge r-base=4.3 r-mclust

SpaTemporal uses rpy2 to access the R package mclust for clustering.
For more details, please refer to
`rpy2 <https://pypi.org/project/rpy2/>`_ and
`mclust <https://cran.r-project.org/web/packages/mclust/index.html>`_.

Install scikit-misc for highly variable gene selection in Scanpy.
We recommend using the following version to avoid potential
compatibility issues.

.. code-block:: bash

   pip install numpy==1.26.0
   pip install --no-deps -i https://test.pypi.org/simple/ "scikit-misc==0.2.0rc1"

Install the remaining dependencies.

.. code-block:: bash

   pip install -r requirements.txt

Finally, install SpaTemporal.

.. code-block:: bash

   pip install .

Citation
========
