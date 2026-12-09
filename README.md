# 📱 Sistema de Asesoramiento Normativo Escolar (Ley 15.678)

**Conciencia Digital, Algoritmos y Marco Legal: El uso de celulares en el aula.**

Este proyecto consiste en un programa de consola desarrollado en **C++** que simula la lógica condicional y el flujo de toma de decisiones establecidos por la **Ley 15.678**, regulando el uso de dispositivos móviles dentro del ámbito escolar.

---

## 📋 Datos Académicos

* **Estudiante:** Alma Lazarte
* **Curso:** 5to 3ra - Grupo B
* **Docentes:** Yamil Ganduglia y Mansilla York
* **Repositorio:**  https://github.com/almaaluzz05/ley15678.git

---

## ⚙️ Lógica y Funcionamiento del Algoritmo

El sistema evalúa dos condiciones principales mediante estructuras condicionales (`if / else`) para determinar si el estudiante puede utilizar el teléfono móvil en el aula:

1. **¿El docente dio autorización explícita pedagógica?**
   * **SÍ (`True`):** Uso autorizado como herramienta de estudio.
   * **NO (`False`):** Pasa a la siguiente evaluación.
2. **¿Es una emergencia familiar real validada por preceptoría?**
   * **SÍ (`True`):** Se canaliza la situación por administración.
   * **NO (`False`):** **[RESTRICCIÓN LEY 15.678]** El celular debe permanecer guardado en la mochila.

## 📁 Estructura del Repositorio Obligatoria
El espacio de trabajo mantiene estrictamente la organización jerárquica de archivos solicitada en la guía de evaluación:

```text
/ley15678/
├── .gitattributes          # Normalización de finales de línea
├── .gitignore              # Exclusiones de binarios (.exe, *.out, .vscode/)
├── LICENSE                 # Licencia MIT Escolar
├── README.md               # Portada del proyecto con integrantes (Este archivo)
├── docs/                   # Entregables y documentación técnica
│   ├── InformeEEST1_LPR2026_ACT07_G03_Informe_v1.0.0.pdf   # Informe APA v7
├── src/                    # Código fuente compilable
│   ├── ley_celulares.py            # Código principal  en python
└── capturas/               # Evidencias de ejecución obligatorias (.png)
    ├── muestra_consola.png  # Captura del menú y partida en consola
```

### Ejemplo de salida en consola
```text
====================================================
=== SISTEMA DE ASESORAMIENTO NORMATIVO ESCOLAR ===
====================================================

Estado de Autorización Docente : False
Estado de Emergencia Validada  : False

[RESTRICCIÓN LEY 15.678] Tu celular debe permanecer guardado en la mochila.
====================================================
