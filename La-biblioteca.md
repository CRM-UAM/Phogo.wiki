#Objetivos y guías de diseño:

Crear una biblioteca Python que sea capaz de mandar ordenes por BT a la tortuga con una interfaz para el usuario muy sencilla inspirada en Logo.

La biblioteca debe ser fácil de usar pero no por ello menos potente para los usuarios más avanzados. Por eso, todas las funciones deben tener parámetros por defecto, de tal manera que se puedan usar nada más empezar.

Debe ser lo más transparente al usuario final toda la comunicación con la tortuga y todo el manejo del hardware. Así mismo, debe poder ser utilizada y puesta en marcha por un usuario sin demasiados conocimientos informáticos (idealmente el propio alumno, pero opcionalmente el profesor).

#Ejemplos de uso desde la perspectiva de un usuario final:

##1. Cuadrado
Un fichero Python con solo el siguiente código debería dibujar un cuadrado en el suelo:

    import Phogo
    
    UsarTortugaNumero(3)

    EmpezarADibujar()

    Avanzar()
    GirarDerecha()
    Avanzar()
    GirarDerecha()
    Avanzar()
    GirarDerecha()
    Avanzar()

Idealmente, la función de `UsarTortugaNumero(int)` no existiría.
