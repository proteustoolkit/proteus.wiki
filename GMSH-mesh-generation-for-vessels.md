To be able to generate gmsh meshes you need to have a working installation of gmsh in your path.
See http://geuz.org/gmsh/ for downloadable executables and a manual.

### Install gmsh

Often times the precompiled executable works directly, this can be downloaded using the following commands 
* wget http://geuz.org/gmsh/bin/Linux/gmsh-2.5.0-Linux.tgz
* wget http://geuz.org/gmsh/bin/MacOSX/gmsh-2.5.0-MacOSX.dmg
* wget http://geuz.org/gmsh/bin/Linux/gmsh-2.5.0-Windows.zip
Unpack in convenient location and and bin directory to path. 

To convert the mesh outputted by gmsh in to tetgen-format readable by Proteus a small fortran routine needs to be compiled. This can be done as follows:

cd $PROTEUS_DIR/proteusModule/scripts
make

Given a [[valid gmsh geo file]], gmsh's native geometry file format, a mesh can be generated as follows: 

$PROTEUS_DIR/proteusModule/scripts/generate_gmsh_mesh geo-file length-scale

This will create a vtk-file and directory, mesh.$NODES.vtk and mesh$NODES, identifiable by the number of nodes(vertices) in the mesh.

Keep in mind that the provided length scale is a LINEAR scale. Reducing the length scale by a factor 2, results in a mesh which consists of roughly 8 times the elements and vertices.