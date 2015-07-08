#Building LAPACK 3.5
On the virtual machine do:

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

# Deploying on the robot
On the robot do:

    cd ~
    scp -r <VM_NAME>.local:/home/nao/lapack-3.5.0 .
    sudo robotpkgin remove lapack
    sudo robotpkgin remove blas
    sudo ln -sf /home/nao/lapack-3.5.0/build/lib/*.so /opt/openrobots/lib/
