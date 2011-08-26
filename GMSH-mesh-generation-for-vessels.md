To be able to generate gmsh meshes you need to have a working installation of gmsh in your path.
See http://geuz.org/gmsh/ for downloadable executables and a manual.

To convert the mesh outputted by gmsh in to tetgen-format readable by Proteus a small fortran routine needs to be compiled. This can be done as follows:

cd $PROTEUS_DIR/proteusModel/scripts
make

Given a [[Generating a valid gmsh geo file]], gmsh's native geometry file format, a mesh can be generated as follows: 

$PROTEUS_DIR/proteusModel/scripts/generate_gmsh_mesh geo-file lenght-scale

This will create a vtk-file and directory, mesh.$NODES.vtk and mesh$NODES, identifiable by the number of nodes(vertices) in the mesh.

Keep in mind that the provided lenght-scale is a LINEAR scale. Reducing the lenght-scale by a factor 2, results in a mesh which consists of roughly 8 times the elements and vertices.