### Pendiente
* en `live_player`, ver historial de serial inputs
* (quizás) con `nextPeriod`, hacer slides con parámetro en ms

### Listo
* en `live_player`, ver más grande los comandos
* arreglar el note off (usando, además de un `currentPeriod`, un `nextPeriod`)
* empezar siempre con el motor adelante
* probar mútiples FD, pensar cómo hacerlo en placa robusta
* terminar de arreglar el `PlayNotes`, controlando que lo que está en `loop()` no se dispare más de una vez por nota (quizás con un `lastNoteListIndex`)
* agregar notas faltantes a `printCurrentNote`
