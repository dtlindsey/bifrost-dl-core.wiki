## [Bifrost Graphs](https://github.com/dtlindsey/bifrost-dl-core/tree/main/Compounds/graphs)

These are graphs you can import using the Bifrost Browser.

To use these graphs, user needs to set `${DL_CORE_GRAPHS_DIR}` variable in their application to point to the `bifrost-dl-core/Compounds/graphs`.

***

## [Maya Files](https://github.com/dtlindsey/bifrost-dl-core/tree/main/maya)

This is where the Maya scripts and example files live.  These are Maya 2019 files.

### [./example_files](https://github.com/dtlindsey/bifrost-dl-core/tree/main/maya/example_files)

1. `basic_deformer_setup.ma:` This is a basic graph showing how you can create groups on a mesh, and use those groups, as well as a weight volume to drive a deformer.

2. `multi_res_geom.mb:` This file has 4 resoltions of Maya geometry in it.  They have poly faces assigned to selection sets, and the included *group_utils.build_group_attrs* was used to generate attributes on the geometry.  There are 2 graphs in this file. *step_1* is used to illustrate how you can write the geom to disk. *step_2* is used to illustrate how you can read that geometry off disk, and on demand change the resolution by selecting which geom index you want to display.

#### [./python](https://github.com/dtlindsey/bifrost-dl-core/tree/main/maya/python)

Append your `${PYTHONPATH}` in maya to point to the python directory in here.