# Comisión Web 10P - Ejercicios

Repositorio de ejercicios para la comisión Web 10P.

## Flujo de trabajo para alumnos

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/FT-Key/comision_web10p_ejercicios.git
   cd comision_web10p_ejercicios
   ```

2. **Crear tu rama personal:**
   ```bash
   git checkout -b tu-nombre
   ```

3. **Subir tus cambios:**
   ```bash
   git add .
   git commit -m "Descripción de los cambios"
   git push -u origin tu-nombre
   ```

4. **Crear un Pull Request** desde `tu-nombre` hacia `dev` en GitHub.

5. El profesor revisará y mergeará tu PR a `dev`.

## Reglas del repositorio

- `main` está protegida: no se permite push directo ni PRs directos.
- `dev` está protegida: solo el dueño del repo puede mergear PRs.
