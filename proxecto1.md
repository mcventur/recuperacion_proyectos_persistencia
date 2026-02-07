# Recuperación Proxecto 1: Procesamento de Cualificacións (TXT e DNI)

O departamento de administración do centro enviouche un ficheiro chamado `alumnos.txt` cunha exportación de notas antiga. O ficheiro está "sucio" e precisa ser procesado para que os datos sexan fiables.

Os problemas detectados no ficheiro orixinal son:
- Separadores inconsistentes (mestura de `;` e `,`).
- Espazos sobrantes arredor dos datos.
- Maiúsculas e minúsculas sen criterio.
- Campos de DNI que poden ser inválidos (formato incorrecto ou letra falsa).
- Notas fóra de rango (menores que 0 ou maiores que 10).

## Obxectivos do exercicio

Implementa un script en Python chamado `procesar_notas.py` que realice as seguintes tarefas:

### 1 - Lectura e Normalización
- Ler o ficheiro ignorando liñas baleiras ou comentarios (as que empezan por `#`).
- **Normalizar**:
  - `Nome`: Capitalizado (Ex: "xoan perez" -> "Xoan Perez").
  - `DNI`: Todo en maiúsculas e sen espazos.
  - `Módulo`: Todo en maiúsculas (Ex: "iaw" -> "IAW").
  - `Convocatoria`: Se está baleira ou é un guión `-`, converter ao valor `None` de Python.
  - `Nota`: Converter a tipo `float`.

### 2 - Validación Avanzada (Obrigatorio)
Para cada alumno, debes validar que os datos teñan sentido lóxico:
1.  **Nome**: Non pode estar baleiro.
2.  **Nota**: Debe ser un número (float) entre **0 e 10**.
3.  **DNI**: Aquí reside a parte crítica. Debes validar dúas cousas:
    - **Formato**: Usar **Expresións Regulares** (libraría `re`) para asegurar que son exactamente 8 díxitos seguidos dunha letra.
    - **Algoritmo**: Calcular se a letra é correcta (o resto da división do número entre 23 debe corresponder á letra segundo a táboa oficial).
    
    > **Nota**: Lembra a cadea de letras para o cálculo: `"TRWAGMYFPDXBNJZSQVHLCKE"`

### 3 - Xeración de Informe
Xerar un ficheiro de texto chamado `informe_notas.txt` cos seguintes datos:
- Cantidade de alumnos procesados correctamente.
- Cantidade de rexistros descartados.
- Nota media global dos alumnos válidos.
- Listado de DNIs inválidos detectados (para avisar a secretaría).

Informe resultante co ficheiro actual:

```bash
=== INFORME DE PROCESAMENTO DE NOTAS ===
Alumnos procesados correctamente: 4
Rexistros descartados: 3
Nota media global: 7.42

=== DETALLE DE ERROS ===
[ERRO: ERROR_DNI_INVALIDO (12345A78Z)] -> Liña orixinal: Pedro Gil ; 12345A78Z ; IAW ; 4 ; ordinaria
[ERRO: ERROR_DNI_INVALIDO (12345678H)] -> Liña orixinal: Luis Miguez ; 12345678H ; SAD ; 6.5 ; ordinaria
[ERRO: ERROR_NOTA_RANGO (11)] -> Liña orixinal: Clara Diaz ; 99999999R ; IAW ; 11 ; extra
```

## Descomposición en funcións

O teu código debe estruturarse, como mínimo, nas seguintes funcións para garantir a modularidade:

### `validar_dni(dni: str) -> bool`
Función auxiliar que:
1. Comproba con **regex** se o formato é `NNNNNNNNL`.
2. Se o formato é correcto, separa número e letra.
3. Calcula a letra correcta e compáraa coa proporcionada.
4. Devolve `True` só se ambas comprobacións pasan.

### `normalizar_linea(linea: str) -> dict`
Recibe a liña "sucia", limpa espazos, unifica separadores e devolve un dicionario.
Exemplo de retorno:
```python
{
    "nome": "Ana Bouza",
    "dni": "11111111H",
    "modulo": "IAW",
    "nota": 9.0,
    "convocatoria": None
}
```

### `validar_alumno(alumno: dict) -> tuple[bool, str]`
Recibe o dicionario do alumno xa normalizado.
- Comproba tipos de datos, rangos de notas e chama a `validar_dni`.
- Devolve `(True, alumno_validado)` ou `(False, "Razón do erro")`.

### `procesar_alumnos(ruta_fichero)`
Función principal que orquesta a lectura, o bucle de procesamento e a escritura do informe.
**Debe devolver** dúas listas: `lista_alumnos` (validos) e `lista_erros`.

---
**IMPORTANTE**: Para que este módulo poida ser usado no Proxecto 2 sen executar o código ao importalo, protexe a execución das probas ao final do ficheiro:
```python
if __name__ == '__main__':
    # As túas probas aquí
    lista_ok, lista_bad = procesar_alumnos("alumnos.txt")
    print(f"Procesados: {len(lista_ok)}")
    
```