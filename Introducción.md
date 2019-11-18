Esta herramienta de extracción de foros funciona sobre la exportación de los entornos de aprendizaje aLF/dotLRN en formato ANSI.

## Manual de ejecución

_python \_\_main\_\_.py OPCIONES_

### Opciones de ejecución del script en base a los parámetros de la línea de comandos sys.argv

     - 2 parámetros: (ejecuta sobre un único fichero SIN información en el nombre)
         # FICHERO         sys.argv[1]:    "D:\ruta\nombre.txt"
         # ID-ASIGNATURA   sys.argv[2]:    "71901037"

     - 1 parámetro: (ejecuta sobre un único fichero CON información aparte del nombre con guiones bajos cuádruples '___')
        # FICHERO         sys.argv[1]:    "D:\ruta\nombre____ABRV____ID____AÑO.txt"
             - ABRV : nombre corto de la asignatura
             - ID   : identificador UNED de la asignatura
             - ANO  : curso (2017, 2018, 1029, ...)

     - 1 parámetro: (se ejecuta sobre todos los ficheros del directorio con el formato "nombre____ABRV____ID____AÑO.txt")
         # DIRECTORIO      sys.argv[1]:    "D:\ruta\"



