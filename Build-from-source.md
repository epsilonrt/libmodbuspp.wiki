The compilation requires a compiler [g ++](https://gcc.gnu.org) managing [C++11](https://en.wikipedia.org/wiki/C%2B%2B11), the compilation has been made with gcc version 6.3.0 20170516. This compiler is usually installed with a complete tool chain on Linux systems.

To build from sources you must do the following. 

If you are on a Debian (Armbian, Raspbian ...), you can use my repository to install [libmodbusepsi](https://github.com/epsilonrt/libmodbus/tree/libmodbusepsi-3.1.6) (or [libmodbus](https://github.com/epsilonrt/libmodbus/tree/master) at your convenience) :

    wget -O- http://www.piduino.org/piduino-key.asc | sudo gpg --dearmor --yes --output /usr/share/keyrings/piduino-archive-keyring.gpg
    echo "deb [signed-by=/usr/share/keyrings/piduino-archive-keyring.gpg] http://apt.piduino.org $(lsb_release -c -s) piduino" | sudo tee /etc/apt/sources.list.d/piduino.list
    sudo apt update
    sudo apt install build-essential pkg-config cmake libunittest++-dev libmodbusepsi-dev

otherwise, you will have to compile and install  [libmodbusepsi](https://github.com/epsilonrt/libmodbus/tree/libmodbusepsi-3.1.6) (or [libmodbus](https://github.com/epsilonrt/libmodbus/tree/master) at your convenience) from source.

Then you can clone and compile libmodbuspp :

    git clone --recurse-submodules https://github.com/epsilonrt/libmodbuspp.git
    cd libmodbuspp
    git submodule init
    git submodule update
    mkdir cmake-build-Release
    cd cmake-build-Release
    cmake ..
    make 
    sudo make install
    sudo ldconfig

To uninstall:

     cd cmake-build-Release
     sudo make uninstall

## Debian packages

You can also generate Debian packages with:

     cd cmake-build-Release
     rm -fr *
     cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr ..
     sudo apt-get install fakeroot
     fakeroot make package

then install them:

     sudo apt install ./*.deb

## Doxygen documentation

To generate documentation in HTML format and Man pages, you must install the pre-requisites:

     sudo apt install doxygen doxygen-latex doxygen-doc doxygen-gui graphviz

To correctly display the C ++ code in the documentation, it is better to install [marked](https://github.com/markedjs/marked) which depends on nodejs:

     sudo apt install npm
     sudo npm install -g marked

If you do not have nodejs 8.x minimum, you will need to add the necessary repository beforehand :

     curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -

then built the doc:

     cd cmake-build-Release
     cmake -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Release  -DMODBUSPP_WITH_DOXYGEN_DOC=1 ..
     fakeroot make package
