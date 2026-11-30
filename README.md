# Tarea · Parking público · Semáforos, synchronized y monitores

PSP · Tema 6 · 2.º A DAM · 2026/2027 · Nombre y apellidos: José Miguel Gutiérrez López

## Estado de la tarea

| Nivel | Clase | Qué hay que hacer | Hecho |
|---|---|---|---|
| 1 | `Nivel1SinControl` | Ejecutar y observar (no se cambia el código) | Sí |
| 2 | `Nivel2Synchronized` | TODO 2a-2c | Sí |
| 3 | `Nivel3Semaforos` | TODO 3a-3g | Sí |
| 4 | `Nivel4Monitor` | TODO 4a-4c | Sí |

## Capturas

### Nivel 2
![Nivel 2](capturas/nivel2.png)

### Nivel 3
![Nivel 3](capturas/nivel3.png)

### Nivel 4
![Nivel 4](capturas/nivel4.png)

## Respuestas a «Para pensar»

### Nivel 1
1. No falla siempre. Lo ejecuté 10 veces y casi siempre salía bien, solo alguna vez salía "ERROR". Pero no es correcto, porque entre mirar si hay plaza y entrar se puede seguir colando otro coche, solo que pasa menos.
2. No se arregla nada. Es lo mismo, ya que lee, resta y guarda, y otro hilo se puede meter en medio. Además el fallo está en que el if y la resta van separados.

### Nivel 2
3. Que el número ya no sería el suyo. Cuando sale de entrar() suelta el cerrojo y otro coche puede entrar o salir antes de que lea, y mostraría las plazas mal.
4. Puede fallar la de la caja, porque dos coches pueden pagar a la vez y se pierde un pago. También la de las plazas libres al cerrar.

### Nivel 3
5. Sin el true ya no se respeta el orden, uno que llega después se puede colar. Con muchos coches alguno podría quedarse esperando siempre sin entrar, que sería inanición.
6. Si salta una excepción con el coche dentro, el release() no se hace y esa plaza se pierde para siempre. El parking se queda con menos plazas.
7. Con 2 podrían pagar dos a la vez en el cajero, y ya no sería un solo cajero. Con 0 nadie puede pagar, el primero se queda esperando para siempre y el programa se bloquea.

### Nivel 4
8. El que espera plaza sale como WAIT, porque está en wait() esperando a que le avisen. El aparcado sale como TWAIT porque está en un sleep con tiempo y se despierta solo.
9. Aquí funciona porque todos esperan lo mismo, una plaza. Fallaría en un productor-consumidor, porque notify() puede despertar a uno que no toca, el aviso se pierde y se quedan todos esperando.
10. Puede fallar la de que nunca hubo más coches que plazas y la de las plazas libres al cerrar. Por ejemplo: está lleno y esperan el Coche-4 y el Coche-5. Sale el Coche-1 y notifyAll() despierta a los dos. Entra el Coche-4 y deja 0 plazas. Luego el Coche-5, como es un if, no vuelve a mirar y entra también, y las plazas se quedan en -1. Con while volvería a mirar y se dormiría otra vez.
