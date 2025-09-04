☣️ Laboratorio de Simulación de Ransomware ☣️
¡Bienvenido a este laboratorio educativo sobre ransomware! Este proyecto es una simulación simplificada e inofensiva creada con fines puramente académicos para entender el modus operandi básico de un ataque de ransomware.

(Aquí puedes poner el GIF que grabes mostrando el funcionamiento del script)

⚠️ ¡ADVERTENCIA IMPORTANTE! ⚠️
Este script es una herramienta educativa y NO debe ser usado para fines maliciosos.
El método de cifrado utilizado (XOR) es débil y fácilmente reversible. No representa la complejidad ni la peligrosidad de un ransomware real. Su propósito es únicamente ilustrar el concepto de secuestro de archivos.

🎯 ¿Cuál es el Objetivo del Proyecto?
Este script simula un ataque de ransomware en un entorno controlado y seguro (una única carpeta llamada carpeta_victima). Su objetivo es demostrar de forma práctica los siguientes pasos:

Búsqueda de archivos: Recorrer un directorio específico.

Cifrado de archivos: "Secuestrar" el contenido de los archivos mediante una operación de cifrado.

Creación de una nota de rescate: Dejar un mensaje para la "víctima" con instrucciones.

Proceso de descifrado: Revertir el proceso para recuperar los archivos originales.

✨ Características Principales
Entorno Seguro: El script solo opera dentro de la carpeta carpeta_victima y no puede afectar otros archivos de tu sistema.

Cifrado Simétrico Reversible: Utiliza un cifrado XOR, que es perfecto para fines didácticos, ya que la misma función que cifra, también descifra.

Menú Interactivo: Una interfaz de línea de comandos sencilla para ejecutar la simulación del ataque o revertirlo.

Código Limpio y Comentado: Escrito en Python, fácil de leer y entender para principiantes.

🚀 Instalación y Uso
No necesitas instalar ninguna librería externa, solo tener Python 3 en tu sistema.

Clona el repositorio:

Bash

git clone https://github.com/tu-usuario/tu-repositorio.git
cd tu-repositorio
Crea la carpeta víctima:
El script necesita una carpeta donde operar.

Bash

mkdir carpeta_victima
Añade archivos de prueba:
Crea algunos archivos de ejemplo dentro de carpeta_victima para ver la magia.

Bash

echo "Este es mi archivo secreto." > carpeta_victima/secreto.txt
echo "Contenido de un documento importante." > carpeta_victima/documento.docx
# Puedes copiar también alguna imagen pequeña
Ejecuta el simulador:

Bash

python nombre_de_tu_script.py
Sigue las instrucciones del menú:

Opción 1: Cifrará los archivos en carpeta_victima, les añadirá la extensión .locked y creará la nota de rescate.

Opción 2: Descifrará los archivos, restaurará sus nombres originales y eliminará la nota de rescate.

Opción 3: Salir del programa.

💡 ¿Cómo Funciona? El Cifrado XOR
El corazón de este script es el cifrado XOR. Es una operación lógica bit a bit que tiene una propiedad fascinante: es su propia inversa.

Esto significa que si tienes un dato A y una clave K:

Cifrado: A XOR K = C (donde C es el dato cifrado)

Descifrado: C XOR K = A (vuelves a obtener el dato original)

En el código, la función cifrar_descifrar_xor hace exactamente esto. Lee los bytes de un archivo y aplica la operación XOR con cada byte de la CLAVE.

Python

def cifrar_descifrar_xor(data, key):
  """
  Función que aplica un cifrado XOR. Es reversible:
  cifrar(cifrar(data)) == data
  """
  output = bytearray()
  for i in range(len(data)):
    # Se aplica el XOR byte a byte
    output.append(data[i] ^ key[i % len(key)])
  return output
🛠️ Posibles Mejoras (¡Anímate a Contribuir!)
Este proyecto es una base. Si quieres llevarlo al siguiente nivel (siempre con fines educativos), aquí tienes algunas ideas:

[ ] Implementar un cifrado más robusto como AES (usando la librería cryptography).

[ ] Permitir que el usuario elija la carpeta objetivo mediante un argumento en la línea de comandos.

[ ] Añadir una barra de progreso para el proceso de cifrado/descifrado.

[ ] Generar una clave de cifrado aleatoria en lugar de usar una fija en el código.
