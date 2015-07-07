#Building and deploying LAPACK 3.5

    cd ~
    wget http://www.netlib.org/lapack/lapack-3.5.0.tgz
    tar -xzvf ./lapack-3.5.0.tgz
    rm lapack-3.5.0.tgz
    cd lapack-3.5.0/
    mkdir build
    cd build/
    cmake .. -DBUILD_SHARED_LIBS=yes
    make
    sudo robotpkgin remove lapack
    sudo robotpkgin remove blas
    sudo rm /opt/openrobots/lib/liblapack*
    sudo rm /opt/openrobots/lib/libblas*
    sudo rm /opt/openrobots/lib/libtmglib* 
    sudo ln -sf /home/nao/lapack-3.5.0/build/lib/*.so /opt/openrobots/lib/