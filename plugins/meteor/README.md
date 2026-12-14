# Meteor

Plugin de Claude Code con tu cuenta de Meteor y el método de sus Mets. Al instalarlo pide la API key de tu cuenta
(Meteor → Ajustes → Desarrolladores → Crear API key, live) y con ella conecta el conector de Meteor: Claude ve y
trabaja en tus contactos, conversaciones, colecciones, flujos, Mets, sitios, Mediateca y Meteor Studio.

Trae tres skills:

- `meteor`: qué hay en una cuenta, qué herramienta usar para cada cosa y las reglas que no se rompen.
- `clip`: videos con animación hechos en tu computador con Remotion o HyperFrames, con tu marca, la voz de Meteor con
  tiempos por palabra y la entrega en Meteor Studio. Necesita Node 22+ y ffmpeg (ver `skills/clip/REQUISITOS.md`).
- `clip-autor`: escribir, publicar y editar recetas y estilos de autor de Meteor Studio.

Para instalarlo, en Claude Code:

```
/plugin marketplace add Welcome-To-Meteor/meteor-para-claude
/plugin install meteor@meteor
```

Para cambiar la key: `/plugin configure meteor@meteor`. Los detalles (permisos, costos, privacidad y qué hacer si algo
falla) están en el README de la raíz del repositorio.
