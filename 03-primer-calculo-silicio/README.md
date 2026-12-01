# 3.6. Primer cálculo autoconsistente del silicio

Descargue [si_libro.scf.in](si_libro.scf.in) y abra la terminal en la carpeta que contiene ese archivo. Cree las carpetas de trabajo:

```bash
mkdir -p pseudo tmp_libro
```

Coloque en `pseudo/` el archivo `Si_PBE_USPP.UPF` descrito en el apartado 3.5.2 del libro. El pseudopotencial se obtiene por separado.

```bash
pw.x -in si_libro.scf.in > si_libro.scf.out
grep -E 'convergence has been achieved|total energy|JOB DONE' si_libro.scf.out
```
