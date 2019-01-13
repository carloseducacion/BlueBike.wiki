Servir online: 

`ionic serve -l`

Añadir plataformas: 

`ionic cordova platform add (android,ios,browser...)`

Servir en dispositivo: 

`ionic cordova run --device` (En caso de tener un emulador serviría el mismo código sin --device)

Servir en dispositivo con cambios interactivos: 

`ionic cordova run --device --livereload`

Generar apk para debug: 

`ionic cordova build`

Generar apk para release: 

`ionic cordova build --release`
***
En caso de querer generar aplicación web:

`ionic cordova platform add browser`

`ionic cordova build browser`

***
Para generar documentación:

`npm install typedoc --save-dev`

`sudo typedoc --out dist/doc --mode file --ignoreCompilerErrors` o bien
`sudo typedoc --out dist/doc --mode modules --ignoreCompilerErrors`