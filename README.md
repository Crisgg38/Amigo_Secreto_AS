# Amigo_Secreto_AS
Simplemente para jugar

# 🎁 Amigo Secreto - Sistema de Deducción

Un sistema interactivo de **deducción lógica** para resolver el clásico juego del Amigo Secreto mediante propagación de restricciones y visualización en grafo.

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat-square&logo=python)
![NetworkX](https://img.shields.io/badge/NetworkX-Graphs-red?style=flat-square&logo=networkx)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualización-blue?style=flat-square&logo=matplotlib)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## 📋 Características

✨ **Interfaz interactiva** para introducir asignaciones de regalos  
🧠 **Propagación de restricciones** que deduce automáticamente las asignaciones  
📊 **Visualización en grafo circular** con colores intuitivos:
  - 🟢 **Verde**: Asignaciones confirmadas
  - 🟡 **Amarillo**: Posibilidades pendientes
  - ⚫ **Gris**: Pares eliminados
  
🔀 **Flechas curvas** que hacen el grafo más legible  
💾 **Guardado automático** de imágenes PNG después de cada cambio  
🧮 **Cálculo de derangements** para mostrar posibilidades restantes (!n)  

---

## 🚀 Instalación

### Requisitos previos
- Python 3.8+
- pip

### Clonar y configurar

```bash
git clone https://github.com/tu-usuario/amigo-secreto.git
cd amigo-secreto
pip install -r requirements.txt
```

### Dependencias

```bash
pip install networkx matplotlib
```

O usar `requirements.txt`:

```bash
pip install -r requirements.txt
```

---

## 💻 Uso

### Ejecución básica

```bash
python amigo_secreto_mejorado.py
```

### Interfaz de comandos

Una vez ejecutado, dispondrás de estos comandos:

| Comando | Atajo | Descripción |
|---------|-------|-------------|
| **Confirmar** | `c` | Registra una asignación regalo (persona → destino) |
| **Graficar** | `g` | Muestra/actualiza la visualización del grafo |
| **Listar** | `l` | Muestra todas las asignaciones conocidas y posibilidades |
| **Salir** | `s` | Cierra el programa |

### Ejemplo de uso

```
  ══════════════════════════════════════════════
    AMIGO SECRETO -- Sistema de Deduccion
  ══════════════════════════════════════════════
  Participantes : 15
  Posibilidades : !15 = 481,000,000
  
  >>> c
  
    Quien entrega?
       1. Cristhian GG
       2. Andrew 2.1 Hamada
       ...
    --> 1
    
    A quien entrega?
       1. Cristhian GG
       2. Andrew 2.1 Hamada
       ...
    --> 5
    
    [OK] Confirmado: Cristhian GG --> ipi (La Chica Zara Melisa Uni)
    [*]  Inferido automaticamente: Andrew 2.1 Hamada --> William Canvas
    
    Confirmados: 2/15
    Posibilidades restantes: !13 = 3,113,510
```

---

## 🧮 Lógica de Deducción

El sistema utiliza **propagación de restricciones** para inferir automáticamente asignaciones:

### Regla 1: Eliminación de destinos confirmados
Cuando se confirma que **A regala a B**, automáticamente se elimina B de los posibles destinos de todos los demás participantes.

### Regla 2: Confirmación automática
Si alguien tiene solo **una opción posible restante**, se confirma automáticamente sin necesidad de validación.

### Iteración
Estas reglas se aplican iterativamente hasta alcanzar un estado estable, minimizando las posibilidades totales.

**Ejemplo matemático:**
- Con 15 participantes: !15 = 481,000,000 posibilidades iniciales
- Cada confirmación reduce exponencialmente las restantes
- Al final: solo 1 asignación es válida

---

## 📊 Visualización

### Componentes del grafo

**Nodos:**
- 🟢 **Verde oscuro**: Persona con asignación confirmada
- 🔵 **Azul claro**: Persona sin asignación confirmada

**Aristas (flechas):**
- 🟢 **Verde brillante** (grosor 3.0): Regalos confirmados
- 🟡 **Amarillo** (grosor 1.0): Posibles regalos
- ⚫ **Gris** (muy tenue): Regalos descartados

### Ejemplo de grafo

El grafo se actualiza automáticamente tras cada comando y se guarda como PNG:
```
amigo_secreto_00_confirmados.png
amigo_secreto_01_confirmados.png
amigo_secreto_02_confirmados.png
...
```

---

## 📁 Estructura del proyecto

```
amigo-secreto/
├── README.md                    # Este archivo
├── requirements.txt             # Dependencias
├── amigo_secreto_mejorado.py   # Código principal
└── amigo_secreto_*.png         # Imágenes generadas
```

---

## 🔧 Configuración

### Cambiar participantes

Edita la lista `nombres` en el código:

```python
nombres = [
    "Cristhian GG",
    "Andrew 2.1 Hamada",
    "Felipota Garrido",
    # Agrega o quita nombres aquí
]
```

### Ajustar la curvatura de flechas

Modifica el parámetro `rad` en la función `graficar()`:

```python
rad = 0.12  # Cambiar a 0.25 para más curvatura, 0.05 para menos
```

### Cambiar colores

Edita el diccionario `COLORES`:

```python
COLORES = {
    "confirmado": "#2ecc71",   # verde
    "posible":    "#f1c40f",   # amarillo
    "eliminado":  "#4a4a6a",   # gris
    "nodo_conf":  "#27ae60",   # nodo verde
    "nodo_pend":  "#aed6f1",   # nodo azul
}
```

---

## 🧮 Matemáticas: Derangements

Un **derangement** es una permutación donde **ningún elemento ocupa su posición original**.

En Amigo Secreto, nadie puede regalarse a sí mismo, por lo que el total de asignaciones válidas es el subfactorial de N:

**!n = ⌊(n!/e) + 0.5⌋**

Ejemplos:
- !3 = 2
- !5 = 44
- !10 = 1,334,961
- !15 = 481,000,000

---

## 📝 Ejemplos de uso

### Caso 1: Pequeño grupo (3 personas)

```bash
python amigo_secreto_mejorado.py
# Participantes: 3
# Posibilidades: !3 = 2
```

Con solo 2 posibilidades válidas, el sistema deduce rápidamente.

### Caso 2: Grupo completo (15+ personas)

```bash
python amigo_secreto_mejorado.py
# Participantes: 15
# Posibilidades: !15 = 481,000,000
```

El sistema reduce las posibilidades exponencialmente a medida que confirmas asignaciones.

---

## 🤝 Contribuir

Las contribuciones son bienvenidas. Para cambios significativos:

1. Fork el repositorio
2. Crea una rama (`git checkout -b feature/mejora`)
3. Commit tus cambios (`git commit -m 'Agrega mejora'`)
4. Push a la rama (`git push origin feature/mejora`)
5. Abre un Pull Request

---

## 📄 Licencia

Este proyecto está bajo la licencia **MIT**. Ver `LICENSE` para más detalles.

---

## 👨‍💻 Autor CGG

Creado con ❤️ para amigos y diversión navideña.

---

## 🙋 Preguntas frecuentes

**P: ¿Qué pasa si cometo un error al confirmar una asignación?**  
R: En esta versión, los pares incorrectos se eliminan automáticamente, pero toda la lógica se basa en confirmaciones. Considera usar la versión con validación si necesitas garantizar corrección.

**P: ¿Puedo usar este sistema sin internet?**  
R: Sí, es completamente local. Solo necesitas Python y las dependencias instaladas.

**P: ¿Funciona con más de 15 personas?**  
R: Sí, aunque el grafo se volverá más denso. Para grupos muy grandes (>30), considera aumentar el tamaño de la figura.

**P: ¿Cómo guardo los gráficos?**  
R: Se guardan automáticamente como PNG en el directorio actual después de cada comando.

---

## 📞 Soporte

Si encuentras problemas o tienes sugerencias, abre un **Issue** en el repositorio.

---

**Disfruta jugando Amigo Secreto con deducción lógica** 🎉
