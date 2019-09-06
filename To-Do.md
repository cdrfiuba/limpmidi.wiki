### Pendiente
* en `live_player`, en modo midi, implementar comandos especiales del modo serial usando SysEx.
* implementar múltiples CYCLE_PERIOD y sus respectivas notas para hacer notas más altas. Quizás modo doble digitalWrite para ganar una octava en los altos.
* en input midi, distinguir modos "reproducción de archivo MIDI" a "modo performance", y distinguir modos monofónico y polifónico.
* (quizás) con `nextPeriod`, hacer slides con parámetro en ms.
* vibrato al mantener una nota por cierto tiempo.
* permitir programar por serie la lista de notas `NOTE_LIST` para el `autoPlay`.
* en `live_player`, permitir cambiar propiedad de una nota usando CTRL, SHIFT, ALT, o alguna otra combinación.
* probar simular volumen con cantidad de movimiento, y/o con múltiples floppies asignados en tiempo real (quizás usar un segundo floppy para velocities más altos)
* modo performance: comandos especiales para cambiar patrones rítmicos y de acordes.

temp links:  
https://itp.nyu.edu/physcomp/labs/labs-serial-communication/lab-midi-output-using-an-arduino/  
http://www.nickbester.com/midi-control-using-arduino/  
https://github.com/tttapa/MIDI_controller  
https://github.com/munshkr/picopico  
https://github.com/blakelivingston/DuinoTune  
http://www.technoblogy.com/show?Q7H  
https://web.archive.org/web/20171005230321/http://pighixxx.com/leonardopdf.pdf  
https://stackoverflow.com/questions/17553543/pyserial-non-blocking-read-loop  
https://stackoverflow.com/questions/21666106/using-serial-port-in-python3-asyncio  

### Listo
* en `live_player`, ver más grande los comandos
* arreglar el note off (usando, además de un `currentPeriod`, un `nextPeriod`)
* empezar siempre con el motor adelante
* probar mútiples FD, pensar cómo hacerlo en placa robusta
* terminar de arreglar el `PlayNotes`, controlando que lo que está en `loop()` no se dispare más de una vez por nota (quizás con un `lastNoteListIndex`)
* agregar notas faltantes a `printCurrentNote`
* polifonía multi floppy: múltiples notas activas se mandan a los floppies disponibles, siempre en orden, para que la elección de floppy sea determinística.
* incorporar [MIDI en Arduino](https://github.com/FortySevenEffects/arduino_midi_library/) con [MIDIUSB](https://github.com/arduino-libraries/MIDIUSB).
* Arreglado midi usando: https://askubuntu.com/a/1039003
* incorporar MIDI en Python (usado PyGame). Usando [mido](https://mido.readthedocs.io/en/latest/) o [python-midi](https://github.com/vishnubob/python-midi). Probar pygame midi directo, o [py-midi](https://github.com/edouardtheron/py-midi) (sólo Python3).
* en `live_player`, ver historial de serial inputs.
