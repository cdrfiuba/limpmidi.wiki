### Pendiente
* probar mútiples FD, pensar cómo hacerlo en placa robusta
* empezar siempre con el motor adelante?
* en `live_player`, ver historial de serial inputs
* en `live_player`, ver más grande los comandos
* (quizás) arreglar el note off (usando, además de un `currentPeriod`, un `nextPeriod`)
* (quizás) con `nextPeriod`, hacer slides con parámetro en ms

### Listo
* terminar de arreglar el `PlayNotes`, controlando que lo que está en `loop()` no se dispare más de una vez por nota (quizás con un `lastNoteListIndex`)
* agregar notas faltantes a `printCurrentNote`
