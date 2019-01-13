Es algo realmente interesante. Se pueden programar disparadores y eventos para automatizar tareas en las bases de datos de firebase. 
Tiene muchos campos de uso y existen código ya programados para infinidad de funciones.
En este proyecto se ha hecho uso para contabilizar los viajes totales (cuando se crea un documento o elimina en la colecciona viajes, automaticamente se actualiza el contador viajes de la colección sistema).
Lo mismo se ha hecho para los usuarios.
Para saber el paso a paso de cómo se instala y emplea:
[https://firebase.google.com/docs/hosting/functions?hl=es-419](https://firebase.google.com/docs/hosting/functions?hl=es-419)

Para ver el código programado en este proyecto (archivo index.ts de la carpeta functions que se crea):
`
'use strict';

const functions = require('firebase-functions');
const admin = require('firebase-admin');
admin.initializeApp();

// Keeps track of the length of the 'likes' child list in a separate property.

exports.counttripchange = functions.firestore.document('/viajes/{tripid}').onWrite(
  async (change) => {

    //const sfDocRef = admin.firestore().collection('sistema').doc('viajes')
    const sfDocRef = admin.firestore().collection('sistema').doc('stats')

    let increment;
    if (change.after.data() && !change.before.data()) {
      increment = 1;
    } else if (!change.after.data() && change.before.data()) {
      increment = -1;
    } else {
      return null;
    }

    // Return the promise from countRef.transaction() so our function
    // waits for this async event to complete before it exits.
    await admin.firestore().runTransaction((transaction) => {
      return transaction.get(sfDocRef).then(function (sfDoc) {
        var o = (sfDoc.data().viajes || 0) + increment;
        transaction.update(sfDocRef, { viajes: o });
        return o;
      });
    });


  });

exports.countuserchange = functions.firestore.document('/usuarios/{tripid}').onWrite(
  async (change) => {

    //const sfDocRef = admin.firestore().collection('sistema').doc('usuarios')
    const sfDocRef = admin.firestore().collection('sistema').doc('stats')
    
    let increment;
    if (change.after.data() && !change.before.data()) {
      if(change.after.data().role=="user")
       increment = 1;
    } else if (!change.after.data() && change.before.data()) {
      if(change.before.data().role=="user")
        increment = -1;
    } else {
      return null;
    }

    // Return the promise from countRef.transaction() so our function
    // waits for this async event to complete before it exits.
    await admin.firestore().runTransaction((transaction) => {
      return transaction.get(sfDocRef).then(function (sfDoc) {
        var o = (sfDoc.data().usuarios || 0) + increment;
        transaction.update(sfDocRef, { usuarios: o });
        return o;
      });
    });


  });`