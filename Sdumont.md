# Job submission
Example of job header


    #!/bin/bash -l
    #SBATCH --nodes=1                #Numero de Nós
    #SBATCH --ntasks-per-node=20     #Numero de tarefas por Nó
    #SBATCH --ntasks=20              #Numero total de tarefas MPI
    #SBATCH -p sequana_cpu           #Fila (partition) a ser utilizada
    #SBATCH -J BGW_testing           #Nome do Job
    #SBATCH --time=10:00:00          #Walltime

# Useful packages
## Quantum Espresso
### Native 7.3.1

Module load

    module load  quantum-espresso/7.3.1_intel_2020_sequana

Binaries path

    /scratch/app_sequana/quantum-espresso/7.3.1_intel_sequana/bin

### Native 7.0

(_For some reason, this is the only version whose_ `pw2bgw.x` _is able to produce VXC file._)

Module load

    module load sequana/current quantum-espresso/7.0_intel_sequana

## BerkeleyGW 

### 4.0 (NAMOR compilation)

Modules load

    module load intel-oneapi/2022_sequana elpa/2022.05_intel_2020_sequana hdf5/1.12_intel_2020_sequana

Binaries path

    /scratch/simnano/marcos.menezes/Software/BerkeleyGW-4.0/bin



# VPN connection
On a Linux machine, first you should have the vpn packages which can be installed by

    sudo apt-get update
    sudo apt-get install vpnc network-manager-vpnc
    sudo apt-get install vpnc network-manager-vpnc-gnome

You can connect to the LNCC's vpn from the command line. Create a config file

     sudo nano /etc/vpnc/sdumont.conf

with the following content

    IPSec gateway 146.134.0.14
    IPSec ID sdumont
    IPSec secret !$#Sdu#@mon!T321
    Xauth username your_username
    Xauth password your_password

Establish the vpn connection with

    sudo vpnc /etc/vnpc/sdumont.conf

Once you are done, terminate it with

    sudo vpnc-disconnect