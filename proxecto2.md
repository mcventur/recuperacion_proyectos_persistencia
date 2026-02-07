# Recuperación Proxecto 2: Integración Modular (JSON + SQLite)

## Obxectivo
Partindo da lóxica de validación creada no Proxecto 1, deseñar un sistema modular que permita persistir a información dos alumnos validados. Gardaranse primeiro nun ficheiro de intercambio **JSON** e posteriormente cargaranse nunha base de datos **SQLite**.

## Requisitos Previos
Debes ter o ficheiro `procesar_notas.py` (Solución do Proxecto 1) no mesmo directorio.

## Estrutura do Proxecto
Teredes que implementar **dous novos módulos Python**:

### 1. Módulo `alumnos_json.py`
Este módulo encárgase da "serialización" dos datos.

**Funcións necesarias:**
1. `gardar_alumnos_json()`: 
   - Importa e chama a `procesar_alumnos()` do proxecto anterior.
   - Recolle só a lista de alumnos válidos.
   - Gárdaos nun ficheiro `alumnos_validos.json` con indentación de 4 espazos.
   
2. `ler_alumnos_json()`:
   - Abre o JSON xerado e devolve unha lista de dicionarios de Python.

3. `cargar_fluxo_completo()`:
   - Orquesta a chamada ás dúas anteriores e devolve a lista de alumnos lista para ser inxestada pola base de datos.

### 2. Módulo `sqlite_alumnos.py`
Este módulo xestiona a persistencia relacional. Debe importar o módulo `alumnos_json`.

**Funcións necesarias:**

1. `crear_bd(ruta_db)`:
   - Crea a base de datos e a táboa `Alumnos`.
   - **Esquema da Táboa**:
     - `dni`: TEXTO, CLAVE PRIMARIA.
     - `nome`: TEXTO, SEN NULOS.
     - `modulo`: TEXTO.
     - `nota`: REAL (flotante).
     - `convocatoria`: TEXTO (pode ter nulos).
   - *Nota*: Recorda facer un `DROP TABLE IF EXISTS` para limpar probas anteriores se reinicias a BD.

2. `insertar_alumnos(ruta_db)`:
   - Obtén os datos chamando a `alumnos_json.cargar_fluxo_completo()`.
   - Insire os datos na táboa `Alumnos`.
   - **Seguridade**: Debes usar **consultas parametrizadas** (Named placeholders `:dni`, `:nome`, etc.) para evitar Inxección SQL. **Prohibido usar f-strings na consulta INSERT**.

3. `consultar_alumno(ruta_db)`:
   - Solicita ao usuario un **DNI**.
   - Busca na base de datos e devolve:
     - Os datos do alumno e a súa nota se existe.
     - Unha mensaxe de "Alumno non atopado" se non existe.
     - usar de novo consultas parametrizadas para evitar ataques por inxección. 

4. `menu_principal()`:
   - Un bucle infinito que permita:
     1. Reiniciar Base de Datos (Crear táboa).
     2. Importar datos dende JSON.
     3. Consultar nota por DNI.
     4. Saír.

## Diagrama de fluxo de datos
O fluxo de información debe ser o seguinte:
1. `procesar_notas.py` lee TXT -> valida DNI -> Limpa datos.
2. `alumnos_json.py` recibe datos limpos -> Escribe JSON -> Lee JSON.
3. `sqlite_alumnos.py` recibe lista de dicts -> INSERT SQL -> SELECT SQL.

## Criterios de Avaliación
- Correcta modularización (uso de `import` entre os 3 ficheiros).
- Uso correcto de `with` para ficheiros e conexións a BD.
- **Validación de DNI**: É crítico que o DNI se valide correctamente co algoritmo do módulo 23.
- **Seguridade**: Parametrización das consultas SQL para evitar inxección.