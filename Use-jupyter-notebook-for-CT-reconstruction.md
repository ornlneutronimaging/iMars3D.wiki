---
This tutorial is obsolete. Please refer to [the new tutorial](./Use-SNS-jupyter-notebook-site-for-CT-reconstruction)
---

Connect to CG1D-analysis2 cluster using thinlinc client or browser (https://cg1d-analysis2.ornl.gov).
![](https://cloud.githubusercontent.com/assets/1796155/19042868/cee51e6a-895b-11e6-9648-bd5558f5ef2f.png)

All the following actions happen inside the connected thinlinc or browser window.

* First [start the jupyter notebook](./Tutorial:-Start-jupyter-at-CG1D-analysis2) if you have not done so
* Then make a copy of the notebook template in the notebooks subdir in your home directory in a terminal:
```
$ cp /HFIR/CG1DImaging/shared/notebook-examples/Cu_block.ipynb \
    ~/notebooks/MySample.ipynb
```

* Open the new notebook by
```
$ /HFIR/CG1DImaging/shared/open-jupyter-notebook ~/notebooks/MySample.ipynb
```
  A new browser window should show up.
* In the browser window for your new notebook, click menu "Kernel" -> "Change kernel" -> "imars3d"
* Follow the instructions in the notebook.
