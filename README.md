# Trabajo colaborativo: 36 funciones básicas de Python

Este repositorio contiene un Jupyter Notebook con la investigación, explicación y ejemplos prácticos de 37 funciones integradas de Python.

## Contenido
- `Funciones_basicas_de_Python.ipynb`: documento principal con introducción, objetivos, explicación de 36 funciones, ejemplos ejecutables, ejercicio integrador, conclusiones y bibliografía.
- `README.md`: instrucciones para instalar/ejecutar y colaborar.

## Requisitos
- Python 3
- Jupyter Notebook o JupyterLab

No se requieren librerías externas para ejecutar los ejemplos.

## Cómo ejecutar
1. Descargue o clone el repositorio.
2. Abra una terminal en la carpeta del proyecto.
3. Instale Jupyter si aún no está instalado: `python -m pip install notebook`
4. Ejecute: `jupyter notebook`
5. Abra `Funciones_basicas_de_Python.ipynb` y ejecute las celdas en orden.

También se puede abrir el notebook en Google Colab desde GitHub.

## Flujo de trabajo colaborativo en GitHub

**Importante:** cada integrante debe trabajar desde su propia cuenta de GitHub y realizar sus propios commits. No se deben inventar, copiar ni atribuir commits a otra persona. La evidencia real se verá en la pestaña **Commits** del repositorio y en el historial de contribuciones.

### Propuesta de distribución para un grupo de tres
- Integrante 1: revisión y documentación de las funciones 1–12.
- Integrante 2: revisión y documentación de las funciones 13–24.
- Integrante 3: revisión y documentación de las funciones 25–36, ejercicio integrador y revisión final.

Todos deben leer y probar el notebook completo. La distribución es una guía; los integrantes pueden ajustar las tareas y dejar evidencia de sus aportes.

### Pasos para publicar el trabajo
1. Un integrante crea un repositorio en GitHub, por ejemplo `funciones-basicas-python`.
2. Añade a los demás integrantes desde **Settings → Collaborators** (o la sección equivalente de acceso al repositorio).
3. Cada integrante acepta la invitación.
4. Clonen el repositorio en sus equipos:
   ```bash
   git clone https://github.com/USUARIO/funciones-basicas-python.git
   cd funciones-basicas-python
   ```
5. Copien el notebook y este README dentro de la carpeta.
6. Cada integrante configura su identidad de Git:
   ```bash
   git config user.name "Nombre Apellido"
   git config user.email "correo-verificado-de-GitHub"
   ```
   El correo debe estar asociado a su cuenta de GitHub para que el commit se atribuya correctamente.
7. Cada integrante realiza cambios propios, los guarda y ejecuta:
   ```bash
   git add .
   git commit -m "Documenta funciones de Python"
   git push
   ```
8. Si dos personas trabajan al mismo tiempo, antes de comenzar deben actualizar su copia:
   ```bash
   git pull
   ```
9. Verifiquen en GitHub que aparezcan los commits de cada integrante y que el notebook abra correctamente.

## Evidencias que se recomienda entregar
- Enlace al repositorio público o acceso otorgado al docente.
- Captura de la pestaña **Commits**, donde se observen los nombres de los integrantes y sus aportes.
- Captura de la lista de colaboradores del repositorio.
- Notebook ejecutado, sin errores y con las salidas visibles.

## Lista de verificación antes de entregar
- [ ] Los nombres de todos los integrantes están completos en la portada del notebook.
- [ ] Se ejecutaron todas las celdas del notebook.
- [ ] Los ejemplos y sus resultados son coherentes.
- [ ] Las referencias bibliográficas están incluidas.
- [ ] El repositorio contiene el notebook y el README.
- [ ] Todos los integrantes aparecen como colaboradores.
- [ ] Cada integrante realizó al menos un commit auténtico desde su cuenta.
- [ ] Se incluyó el enlace y la evidencia solicitada por el docente.
