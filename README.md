# Registro de clases particulares de inglés

Aplicación HTML de una sola página con Firebase Authentication y Cloud Firestore.

## Configuración

1. Crea un proyecto en Firebase y registra una aplicación web.
2. Activa **Authentication > Email/Password**.
3. Crea **Cloud Firestore**.
4. Publica las reglas incluidas en `firestore.rules`.
5. Abre la aplicación y pega el objeto `firebaseConfig` que te entrega Firebase.
6. Crea una cuenta e inicia sesión.

## Horario inicial

- Lunes: 09:00–10:30
- Jueves: 16:00–17:30
- Sábado: 10:30–12:00

Desde la pestaña **Horario fijo** puedes generar automáticamente todas las clases de un mes.

## Reposiciones

Cada cadena conserva un mismo código, por ejemplo `ING-007`:

- Original → `ING-007 / Original`
- Primera reposición → `ING-007 / R1`
- Reposición de la reposición → `ING-007 / R2`

Si un intento se cancela, el sistema permite crear el siguiente sin perder el historial anterior.

## Fotos

Para mantener esta versión utilizable sin Firebase Storage, las evidencias se comprimen y se guardan en documentos separados de Firestore, con un límite de 600 KB por imagen definido por la aplicación. Para archivos grandes o fotos originales, conviene migrar esa parte a Firebase Storage.

## Publicar con Firebase Hosting

Con Firebase CLI instalado e iniciado:

```bash
firebase login
firebase use --add
firebase deploy --only firestore:rules,hosting
```

También puedes usar cualquier hosting estático que sirva `public/index.html` por HTTPS.
