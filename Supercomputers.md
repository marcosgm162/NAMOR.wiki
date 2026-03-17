# Santos Dummont (SDumont)

**Nome do projeto:** Simulação computacional de nanoestruturas por meio de cálculos de primeiros princípios (SimNano) \
**Coordenador:** Marcos Menezes \

**OBS:** A migração total para o ambiente sdumont2nd se dará a partir de Março de 2026. Não esqueça de transferir seus arquivos do ambiente antigo para o novo. As instruções abaixo já se referem ao novo ambiente.

**Host:** [login.sdumont2nd.lncc.br](login.sdumont2nd.lncc.br)

[Manual do usuário](https://github.com/lncc-sered/manual-sdumont2nd/wiki) \
[VPN Instalacao LINUX](https://github.com/marcosgm162/NAMOR/files/14074202/VPN.Instalacao.LINUX.SD.-.CSRDOC.pdf) \
[VPN Instalacao WINDOWS](https://github.com/marcosgm162/NAMOR/files/14074206/VPN.Instalacao.WINDOWS.SD.-.CSRDOC.pdf) \
[VPN Instalacao MAC](https://github.com/marcosgm162/NAMOR/files/14074215/VPN.Instalacao.MAC.SD.-.CSRDOC.pdf) \
[Formulário para criação de novo usuário](https://github.com/user-attachments/files/16315840/formulario_sdumont_usuario.docx)

**Dúvidas e solicitações:** helpdesk-sdumont@lncc.br

**Ver filas:** 
```
sacctmgr show User nome_do_usuario --associations -p
```

**Exemplo de jobscript para filas sdumont2nd**

```bash
#!/bin/bash
#SBATCH --nodes=1                       # Numero de Nós
#SBATCH --ntasks-per-node=192           # Numero de tarefas por Nó
#SBATCH -p lncc-cpu_amd                 # Fila (partition) a ser utilizada
#SBATCH -J jobname                      # Nome do job
#SBATCH --time=06:00:00                 # Altera o tempo limite (walltime, default = valor maximo da fila)

### Executáveis ###
PW="pw.x"
MPIRUN="srun"
export OMP_NUM_THREADS=1

### Configura o ambiente para executar o Espresso ### 
module load quantum-espresso/6.7_openmpi_4.1

### Rodar cálculos ###
$MPIRUN $PW < scf.in > scf.out

```

***
# CENAPAD (Lovelace)

**Nome do projeto:** Propriedades eletrônicas, ópticas e estruturais de materiais 2D e heteroestruturas relacionadas (proj755) \
**Coordenador:** Marcos Menezes \
**Host:** [cenapad.unicamp.br](cenapad.unicamp.br) (porta 31459)

[Manual do usuário](https://www.cenapad.unicamp.br/portal-do-usuario/guia/) \
[Formulário para criação de novo usuário](https://www.cenapad.unicamp.br/abertura-de-contas/formularios/)

**Dúvidas e solicitações:** suporte@cenapad.unicamp.br

**Filas e limites:** [Clique aqui](https://www.cenapad.unicamp.br/parque-computacional/equipamentos/dell-lovelace/execucao-jobs.shtml#jobslimites) \
**Exemplos de jobscript:** [Clique aqui](https://www.cenapad.unicamp.br/parque-computacional/equipamentos/dell-lovelace/execucao-jobs.shtml#jobsexemplos)

***

# Dirac

**Coordenador:** Marcos Menezes \
**Host:** dirac.if.ufrj.br

[Manual do usuário](https://github.com/marcosgm162/NAMOR/files/14112592/dirac_user_guide.pdf) \
[Novas filas](https://github.com/user-attachments/files/26057487/Filas_Dirac.pdf)

**Dúvidas e solicitações:** amartins@colaborador.inmetro.gov.br

**Exemplo de jobscript para filas regulares**

```bash
#!/bin/bash
#SBATCH --partition=small           # Fila a ser usada
#SBATCH --nodes=1                    # Número de nós
#SBATCH --ntasks-per-node=64         # Número de tarefas por nó
#SBATCH --time=06:00:00              # Altera o tempo limite (walltime, default = valor maximo da fila)
#SBATCH --job-name=system-DFT        # Nome do job
#SBATCH --error=job.%j.err           # Arquivos de output e erro
#SBATCH --output=job.%j.out

# Data e hora de inicio
echo -e "\n## Job iniciado em $(date +'%d-%m-%Y as %T') #####################\n"

# Informacoes do job impressos no arquivo de saida.
echo -e "\n## Node de execucao do job: $(hostname -s) \n"

# Modulos
module load quantum-espresso/7.2

# Caminhos para software
PW="pw.x"

# Execucao do software
mpirun $PW < QE.in > QE.out

# Data e horario de termino
echo -e "\n## Job finalizado em $(date +'%d-%m-%Y as %T') ###################"
```


***


# Lobo Carneiro (LoboC)

**Coordenador:** Rodrigo Capaz \
**Host:** loboc.nacad.ufrj.br \
**Porta:** 2022

[Manual do usuário](https://portal.nacad.ufrj.br/online/ug/index.html)

**Dúvidas e solicitações:** [portal.nacad.ufrj.br](https://portal.nacad.ufrj.br/) (faça o login e acesse Perfil > Suporte)

**Exemplo de jobscript**

```bash
#!/bin/bash
#PBS -l select=2:ncpus=48:mpiprocs=48     # Número de nós / Número de cpus por nó / Número de processos mpi por nó
#PBS -l walltime=06:00:00                 # Altera o tempo limite
#PBS -j oe                                # Junta arquivos de output e erro
#PBS -V
#PBS -N system-DFT                        # Nome do job

# Comando MPI e localização do software
MPIRUN="mpirun"
ESPRESSO_BIN="/home/users/marcosgm/qe-6.0-no-scalapack/bin"     # Compilação própria do Quantum Espresso

# Caminho para o executável
PW="$ESPRESSO_BIN/pw.x"

# Carregar módulos
module load intel/2018.3
module load mvapich-intel/2.2

# Diretório de cálculo
cd $PBS_O_WORKDIR

# Executar cálculo
$MPIRUN $PW < QE.in > QE.out
rm ./*.wfc*

```