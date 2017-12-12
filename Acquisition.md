Data are acquired by kgdaq@togxxl.

source acquisition codes are in /home/kgdaq/Desktop/Esperienza_EAS/anno

# How to run acquisition code

## Load PCIVME drivers

1. login as root: `$ su`
2. `# cd /root/pcivme/driver`
3. `# ./pcivme_load 1`
4. `# cat /proc/pcivme` and check the output
5. `# exit` to exit as root

## Run acquisition code

Acquisition code is read_all, acquisition configuration are written in read.inp