# Santos Dummont (SDumont)

**Nome do projeto:** Simulação computacional de nanoestruturas por meio de cálculos de primeiros princípios (SimNano) \
**Coordenador:** Marcos Menezes \
**Host:** [login.sdumont.lncc.br](login.sdumont.lncc.br)

[Manual do usuário](https://sdumont.lncc.br/support_manual.php?pg=support#) \
[VPN Instalacao LINUX](https://github.com/marcosgm162/NAMOR/files/14074202/VPN.Instalacao.LINUX.SD.-.CSRDOC.pdf) \
[VPN Instalacao WINDOWS](https://github.com/marcosgm162/NAMOR/files/14074206/VPN.Instalacao.WINDOWS.SD.-.CSRDOC.pdf) \
[VPN Instalacao MAC](https://github.com/marcosgm162/NAMOR/files/14074215/VPN.Instalacao.MAC.SD.-.CSRDOC.pdf)

**Dúvidas e solicitações:** helpdesk-sdumont@lncc.br

**Exemplo de jobscript para filas regulares**

```bash
#!/bin/bash
#SBATCH --nodes=3                      # Numero de Nós
#SBATCH --ntasks-per-node=24           # Numero de tarefas por Nó
#SBATCH --ntasks=1                     # Numero total de tarefas MPI (= nodes x ntasks-per-node)
#SBATCH -p cpu_shared                  # Fila (partition) a ser utilizada
#SBATCH -J system-DFT                  # Nome do job
#SBATCH --time=06:00:00		       # Altera o tempo limite (walltime, default = valor maximo da fila)

# paths to executables
PW="pw.x"

# loading modules
module load quantum-espresso/7.0_intel

# run DFT calculations
srun $PW < QE.in > QE.out
rm ./*.wfc*

```

**Exemplo de jobscript para filas sequana**

```bash
#!/bin/bash
#SBATCH --nodes=2                      # Numero de Nós
#SBATCH --ntasks-per-node=48           # Numero de tarefas por Nó
#SBATCH -p sequana_cpu_shared          # Fila (partition) a ser utilizada
#SBATCH -J system-DFT                  # Nome do job
#SBATCH --time=04:00:00		       # Altera o tempo limite (walltime, default = valor maximo da fila)

# loading modules
module load sequana/current
module load quantum-espresso/7.1_intel_2020_sequana

# paths to executables
PW="pw.x"

# run DFT calculations
srun $PW < QE.in > QE.out
rm ./*.wfc*


```

***

# Dirac


***


# Lobo Carneiro (LoboC)

