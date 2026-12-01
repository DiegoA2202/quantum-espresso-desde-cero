# 1.6. Instalación en Ubuntu 26.04 LTS

Compruebe la versión del sistema e instale los paquetes de compilación.

```bash
cat /etc/os-release
sudo apt update
sudo apt install build-essential gfortran libblas-dev liblapack-dev libfftw3-dev
gfortran --version
make --version
```

Descargue el archivo tar.gz de la [versión oficial qe-7.5](https://gitlab.com/QEF/q-e/-/tree/qe-7.5). Desde la carpeta que contiene el archivo descargado, ejecute:

```bash
tar -xzf q-e-qe-7.5.tar.gz
cd q-e-qe-7.5
./configure --disable-parallel
grep -E '^(DFLAGS|MPIF90|F90|MPI_LIBS)[[:space:]]*=' make.inc
make pw pp
ls -l bin/pw.x bin/bands.x
```

Para obtener la línea que debe añadirse al final de `~/.bashrc`, ejecute desde la raíz del código fuente:

```bash
printf 'export PATH=%q:$PATH\n' "$(pwd -P)/bin"
nano ~/.bashrc
```

Guarde el archivo y compruebe los ejecutables.

```bash
source ~/.bashrc
command -v pw.x
command -v bands.x
pw.x
```

El encabezado debe mostrar `Program PWSCF v.7.5`. Presione Ctrl+C cuando el programa quede esperando el archivo de entrada.
