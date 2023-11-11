Casos de prueba para la clase Integer
Método: public static int parseInt(String s)
Caso de prueba 1
Objetivo del caso de prueba: Verificar que el método parseInt puede convertir correctamente una cadena de caracteres que representa un número entero.

Pasos:

Llamar al método parseInt con la cadena de caracteres "123".
Resultado esperado: El método devuelve el número entero 123.

Caso de prueba 2
Objetivo del caso de prueba: Verificar que el método parseInt lanza una excepción NumberFormatException cuando se le pasa una cadena de caracteres que no representa un número entero.

Pasos:

Llamar al método parseInt con la cadena de caracteres "abc".
Resultado esperado: Se lanza una excepción NumberFormatException.