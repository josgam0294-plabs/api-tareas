# Laboratorio de empaquetado y despliegue

## 1. Enlaces

| Qué | Enlace |
|---|---|
| Repositorio en el tag `lab-cd` | https://github.com/josgam0294-plabs/api-tareas/tree/lab-cd |
| Imagen en GHCR con el tag del SHA (paquete con visibilidad pública) | [<enlace al paquete en GHCR>](https://github.com/josgam0294-plabs/api-tareas/pkgs/container/api-tareas/1632110220?tag=4e6c436445bda66654a7e340c1e68ec7542c4017) |
| Ejecución completa en verde, con la aprobación de producción | [<enlace a la ejecución>](https://github.com/josgam0294-plabs/api-tareas/actions/runs/45540426963) |
| Ejecución con la versión defectuosa: staging en rojo y producción sin correr | [<enlace a la ejecución>](https://github.com/josgam0294-plabs/api-tareas/actions/runs/45536175958) |
| Ejecución del rollback | [<enlace a la ejecución>](https://github.com/josgam0294-plabs/api-tareas/actions/runs/45537522609/job/138947674942#step:3:1) |

## 2. Lo que está en el README

La sección **Despliegue y rollback** del `README.md` tiene (marcar con `x` cuando esté):

- [x] El tamaño de la imagen con `python:3.12` y con `python:3.12-slim`, y la elección.
- [x] La justificación de cada línea del `.dockerignore`.
- [x] Cómo saber de qué commit salió una imagen.
- [x] Cuándo conviene el rollback y cómo se lanza.

## 3. Uso de IA

No se usó IA