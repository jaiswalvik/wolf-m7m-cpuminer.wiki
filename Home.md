Welcome to the wolf-m7m-cpuminer-V2-RPi wiki!

* It is always a good idea to check for updates even if it is a freshly installed OS:`$ sudo apt-get update $ sudo apt-get upgrade`
* Grab all the dependence needed to compiled the software we need with this apt-get command below: `$ sudo apt-get install automake autoconf pkg-config libcurl4-openssl-dev libjansson-dev libssl-dev libgmp-dev make g++ git libgmp-dev`
* It’s time to clone the source codes for the miner from my git which i have forked from the original creator. This mean any changes or updates the created adds will not effect us and you should check with his code regularly: `$ git clone https://github.com/jaiswalvik/wolf-m7m-cpuminer`
* With the dependencies and source code in place, now it’s time to get into it and start generating the files we need to compile the miner: `$ cd wolf-m7m-cpuminer $ ./autogen.sh`
* Compiler flags are needed to improve software, depending on hardware and what the gcc can do, you only have limited options: `$ CFLAG="-O2 mfpu=neon-vfpv4" ./configure`
* We need to modify two “Makefiles” and change the “-march=native” to “-mcpu=cortex-a7” for cpu detection.To search in nano you can use the key combo “ctrl+w”: `$ nano Makefile $ nano m7/Makefile`
* It’s time to actually compile the software with the make command. Using the “-j#” options allows you to utilize the amount of cores you have on the device: `$ make -j4`
* Compiling is complete. All we need to do now is point the software into a pool `$ ./minerd -a m7mhash -o urlofpool:8080 -u worker.1 -p password`
