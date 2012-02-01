proteusGraphical is a Python package that connects the data structures in proteus to vtk and provides a simple GUI for displying the solutions as they are being computed.  It relies on the Qt user interface framework, the PyQt bindings to Qt, and VTK, all of which need to be installed.

1. Download and install the Qt libraries for your system from http://qt.nokia.com.  You don't need the Qt SDK.
2. Download the latest release of sip and PyQt into $PROTEUS/externalPackages and name the directories 'sip' and 'pyqt'
3. Do 'make install_ipython'. That command will build sip, pyqt, matplotlib, ipython, and several more dependencies
4. Download ParaView with git clone --recursive git://paraview.org/ParaView.git
5. Download and install cmake from http://cmake.org/
6. Configure, build and and install Paraview using the following options
7. cd $PROTEUS/proteusExtensions/proteusGraphical
8. python setup.py install