# Historia de Usuario: Regularización y modificación de fichas en SISA

**ID**: HU-SISA-001  
**Título**: Regularización de fichas de candidatos para inscripción y titulación  

---

## Descripción  
Como **personal de servicios escolares**,  
quiero **consultar, modificar y aceptar fichas de candidatos en SISA** (incluyendo carrera, especialidad y generación, sin importar si la carrera está actualmente ofertada o no),  
para que **los alumnos puedan ser regularizados, se les genere matrícula, se registren en un grupo y se les cree usuario en el sistema, facilitando procesos de inscripción y titulación**.  

---

## Criterios de Aceptación

### 1. Consulta y Modificación de Ficha
- El sistema debe permitir ubicar la ficha de un candidato en la tabla **Candidato**.  
- Se podrán modificar los siguientes datos:
  - Carrera (aunque ya no esté en oferta).  
  - Especialidad (tabla **ComplementoCandidatoTCU**).  
  - Generación de ingreso.  
- La interfaz debe mostrar claramente los datos actuales y permitir editarlos.  

### 2. Aceptación de Ficha
- Al dar clic en **Aceptar**, el sistema debe:  
  - Desplegar los **grupos disponibles** de la generación seleccionada (ej. Septiembre–Diciembre 2009).  
  - Permitir asignar al candidato a un grupo específico.  
  - Generar una **matrícula** siguiendo el patrón:  
    ```
    Año + ID Carrera + consecutivo de 3 dígitos
    ```

### 3. Registro Automático en Tablas
El candidato aceptado debe registrarse en:  
- **AlumnoAceptado** → con ID candidato, matrícula y grupo asignado.  
- **HistorialGrupos** → con matrícula, grupo y fecha de aceptación.  
- **Usuarios** → con:  
  - Usuario = matrícula.  
  - Contraseña inicial = últimos 3 dígitos de la CURP.  
  - Clave de identidad = matrícula.  

### 4. Proceso Completo
- Una vez aceptado, el alumno debe poder ingresar al sistema con el usuario generado.  
- El sistema debe permitir posteriormente la carga de calificaciones para completar certificados (TCU + Ingeniería).  

---

## Notas Técnicas
- **Tablas involucradas**:  
  - `Candidato`  
  - `ComplementoCandidatoTCU`  
  - `AlumnoAceptado`  
  - `HistorialGrupos`  
  - `Usuarios`  
- **Reglas de matrícula**: tomar la última matrícula generada para la carrera y continuar con el consecutivo.  
- **Integridad de datos**: no se debe aceptar un candidato sin matrícula válida y grupo asignado.  
