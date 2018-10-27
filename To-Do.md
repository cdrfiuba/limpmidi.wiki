### Pendiente
* en `live_player`, ver historial de serial inputs.
* (quizás) con `nextPeriod`, hacer slides con parámetro en ms.
* vibrato al mantener una nota por cierto tiempo.
* probar un pulso a frecuencia B4 (o superior) en el pin DIRECTION para poder compartir el pin entre todos los floppies.

### Listo
* en `live_player`, ver más grande los comandos
* arreglar el note off (usando, además de un `currentPeriod`, un `nextPeriod`)
* empezar siempre con el motor adelante
* probar mútiples FD, pensar cómo hacerlo en placa robusta
* terminar de arreglar el `PlayNotes`, controlando que lo que está en `loop()` no se dispare más de una vez por nota (quizás con un `lastNoteListIndex`)
* agregar notas faltantes a `printCurrentNote`
* polifonía multi floppy: múltiples notas activas se mandan a los floppies disponibles, siempre en orden, para que la elección de floppy sea determinística.
