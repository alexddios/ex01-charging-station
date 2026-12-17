# Estación de recarga eléctrica

Simulación en **Java** de una estación con **4 plazas** y una **reserva de energía compartida**: llegan 20 vehículos, cada uno en su propio hilo, esperan su turno, cargan unidad a unidad y se van. Cuando la reserva baja, otro hilo la repone mientras los coches siguen cargando.

Es el primer examen de *Programación de Servicios y Procesos* (2º DAM), al que después le añadí la versión gráfica: un `Canvas` de Swing que anima lo que hacen los hilos. El enunciado y las figuras son del profesor y se usan con su permiso.

**Pruébala en el navegador:** [alexddios.github.io/proyectos/estacion-recarga](https://alexddios.github.io/proyectos/estacion-recarga)

![La estación con los cuatro coches cargando y la cola de espera](capturas/simulacion.jpg)

## Ejecutarlo

Necesita **JDK 17** o superior.

- **IntelliJ IDEA**: File → Open, elegir esta carpeta y ejecutar `Main.java`.
- **Terminal**, desde esta carpeta:
  ```bash
  javac -d out $(find src -name '*.java')
  cp -r src/recursos out/
  java -cp out Main
  ```

Se empieza con el botón **Iniciar simulación**, con Enter o con la barra espaciadora. En la consola sale la misma traza que pedía el examen.

## Las reglas

| Regla | Valor |
|---|---|
| Vehículos | 20, llega uno cada 200 ms |
| Plazas | 4, por orden de llegada |
| Energía que pide cada uno | Entre 10 y 20 unidades, al azar |
| Carga | Una unidad cada 100 ms |
| Reserva inicial | 100 unidades |
| Reabastecimiento | Empieza con 30 o menos, tarda 3 s y suma 70 |
| Cierre | Al salir el vehículo 20; lo que se esté reponiendo ya no se incorpora |

Al acabar siempre se cumple: `energía restante = 100 + 70 × reabastecimientos − energía suministrada`.

## Cómo se sincroniza

Todo lo compartido está en `Estacion`, con métodos `synchronized`, y los hilos esperan con `wait()` dentro de un `while`:

| Método | Espera mientras… | A quién despierta |
|---|---|---|
| `ocuparPlaza` | no haya plaza libre o no sea el primero de la cola | Al siguiente, por si queda otra plaza |
| `consumirUnidad` | la reserva esté a 0 | Al reabastecedor, por si ya toca reponer |
| `liberarPlaza` | (no espera) | A quien espera plaza y, al cerrar, al reabastecedor |
| `esperarReabastecimiento` | haya más de 30 unidades y la estación siga abierta | — |
| `terminarReabastecimiento` | (no espera) | A los vehículos parados sin energía |

- Se usa `notifyAll()` y no `notify()`, porque en el mismo cerrojo esperan hilos por motivos distintos: `notify()` podría despertar a uno que no puede seguir.
- Los `sleep()` de cargar y de reponer van **fuera** de `synchronized`. Así las cuatro plazas cargan a la vez y se puede consumir mientras se repone.

![Reserva a cero: los coches esperan a que termine el reabastecimiento](capturas/sin-energia.jpg)

## Estructura

Arquitectura **MVP**: `Main` crea modelo, vista y presentador y los conecta.

| Archivo | Qué hace |
|---|---|
| `model/Estacion.java` | Las plazas, la cola y la reserva: el único objeto que comparten los hilos |
| `model/Vehiculo.java` | Hilo de un vehículo: llegar, ocupar plaza, cargar y salir |
| `model/Reabastecedor.java` | Hilo que repone la reserva hasta que cierra la estación |
| `model/Llegadas.java` | Arranca los vehículos de uno en uno |
| `model/Vigilante.java` | Espera a todos con `join()` y muestra el resumen, sin bloquear la ventana |
| `model/Estadisticas.java` | La clase que daba el examen, sin modificar |
| `model/EstadisticasGraficas.java` | Hereda de la anterior y apunta el estado para poder pintarlo |
| `model/Foto.java`, `VehiculoFoto.java` | Copia del estado en un instante: es lo que recibe la vista |
| `presenter/Presenter.java` | El único que habla con el modelo y con la vista |
| `view/View.java` | Ventana, botón, teclado e hilo de repintado (16 ms, doble buffer) |
| `view/Escena.java` | Compara cada foto con la anterior, anima los cambios y los pinta |
| `view/Actor.java`, `Efecto.java` | Un vehículo en pantalla y los textos y chispas |
| `view/Catalogo.java`, `Imagenes.java` | Qué imagen corresponde a cada id y su carga |

Los dibujos pueden ir un poco por detrás de los hilos (un coche tarda en entrar y salir), pero los números siempre son los del modelo.

## Licencia

Código bajo licencia [MIT](LICENSE) © 2026 Álex De Dios.
