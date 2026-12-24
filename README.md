<picture><source media="(max-width: 999px)" srcset="screenshots/portada-movil.svg"><img src="screenshots/portada.svg" width="100%" alt="Sistema Legal. La biblioteca jurídica y los expedientes de un bufete en la misma herramienta, desde el préstamo de un libro hasta el pago de un caso. Hecho con Next.js, TypeScript, Prisma, PostgreSQL y Radix UI. En la imagen, desde los documentos de los expedientes se vuelve al menú, se elige la Biblioteca Jurídica y se abre su panel."></picture>

Un bufete cuida dos cosas a la vez: los casos que lleva y los libros con los que los prepara. Sistema Legal atiende las dos desde el navegador, con la misma cuenta y el mismo buscador.

Está en producción para un bufete y su [código es privado](#mi-parte-y-el-código). Lo que se ve aquí es la app real con datos inventados.

## Un recorrido por la app

### En qué estante está un libro

Se busca por título, autor o código y la app responde con la sección, la viga, el nivel y la pared. El estante enseña qué puestos están ocupados, así que también se ve dónde cabe el próximo.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-ubicar-movil.svg"><img src="screenshots/escena-ubicar.svg" width="100%" alt="Se busca «responsabilidad civil» y la app responde con el libro, que está prestado, y su sitio: Derecho Civil, viga 1, nivel 1, pared norte de la sala principal. Al lado, esa viga con sus doce posiciones y cuáles están ocupadas."></picture>

### Quién lo tiene y desde cuándo

Cada préstamo tiene fecha de entrega. Antes de que llegue sale un aviso, y si se pasa, queda en rojo con los días de atraso hasta que el libro vuelve.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-prestamos-movil.svg"><img src="screenshots/escena-prestamos.svg" width="100%" alt="Dos préstamos de la biblioteca, uno con cinco días de atraso y otro que vence en dos, con botones para devolver, extender el plazo o marcar el libro como extraviado. Al lado, los avisos del día: dos préstamos vencidos en rojo, dos por vencer y un pago próximo."></picture>

### Un buscador para libros, casos y clientes

Se abre con ⌘K desde cualquier pantalla. Quien prepara un caso de contratos encuentra en la misma lista el tratado que necesita y los expedientes parecidos que ya llevó el bufete.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-buscador-movil.svg"><img src="screenshots/escena-buscador.svg" width="100%" alt="El buscador general con la palabra «contrato»: devuelve tres libros de la biblioteca y dos expedientes en la misma lista."></picture>

### Los casos, con lo urgente arriba

El módulo de expedientes abre con los pagos y los libros vencidos. Debajo están los casos, los juzgados y lo último que hizo cada quien. El recorrido completo de esta parte está en [Expedientes](https://github.com/AngelixVrobles/Expedientes-showcase), la versión que se entrega sin biblioteca.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-expedientes-movil.svg"><img src="screenshots/escena-expedientes.svg" width="100%" alt="El módulo de expedientes: total de casos, activos y urgentes, pagos pendientes, juzgados y la actividad reciente del bufete."></picture>

## Dos módulos sobre la misma base

Al entrar se elige con cuál trabajar. Por debajo comparten todo lo demás, y por eso el buscador y los avisos pueden mirar en los dos a la vez.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-capas-movil.svg"><img src="screenshots/escena-capas.svg" width="100%" alt="Arriba, los dos módulos tal como se eligen al entrar: biblioteca jurídica y expedientes legales. En medio, lo que comparten: usuarios, buscador, avisos, historial, PDF, Excel y respaldos. Abajo, el servidor en Next.js detrás de nginx y la base PostgreSQL de 16 tablas."></picture>

## Decisiones técnicas

<details>
<summary><b>El filtro por abogado vive en el servidor</b></summary>
<br>

Las listas, el calendario, los documentos y los pagos salen ya recortados a los casos del abogado que inició la sesión, sin depender de lo que esconda la pantalla. El administrador los ve todos y es el único que puede borrar un expediente o un cliente.
</details>

<details>
<summary><b>Los libros se guardan por el lugar que ocupan</b></summary>
<br>

Un libro no apunta a una descripción escrita a mano, sino a una sección, un estante, un nivel y un puesto. Eso permite dibujar el estante con sus huecos y saber cuánta capacidad queda sin contar tomo por tomo. Cada libro nuevo recibe el código siguiente.
</details>

<details>
<summary><b>Los atrasos se calculan, no se marcan</b></summary>
<br>

Nadie tiene que revisar la lista para saber qué venció. La app compara las fechas al abrir y actualiza sola los pagos que se pasaron.

El coste es que un pago cambia de estado cuando alguien usa la app, no a medianoche. Para un bufete que la abre todos los días es suficiente, y evita mantener otro proceso.
</details>

<details>
<summary><b>Actualizar no exige tocar la base a mano</b></summary>
<br>

El contenedor aplica las migraciones pendientes antes de empezar a atender. La instalación completa, con nginx y PostgreSQL, vive en un solo archivo de Docker Compose.
</details>

<details>
<summary><b>El respaldo también se queda en casa</b></summary>
<br>

Un proceso aparte saca una copia comprimida de PostgreSQL a la hora que elija el bufete y conserva las siete últimas. También se puede crear y descargar una desde la configuración.
</details>

## Calidad y límites

- TypeScript en modo estricto, con 16 tablas en Prisma y 43 rutas de API.
- Los formularios se validan otra vez en el servidor con Zod, aunque ya hayan pasado por la pantalla.
- Las listas salen a Excel y a PDF; los recibos, a PDF.
- Está pensado para la computadora del bufete, no para el teléfono.

## Mi parte y el código

Soy su único desarrollador: el modelo de datos, el servidor, la interfaz y la instalación con Docker. El código es privado porque es de un cliente y maneja información de sus casos; lo puedo mostrar en una entrevista o dar acceso de solo lectura.

[Angelix Vásquez R.](https://github.com/AngelixVrobles), desarrollador full-stack en República Dominicana.
