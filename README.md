# Meteor para Claude se mudó a meteor-ia

El plugin de **Meteor** para Claude Code ahora vive en
**[Welcome-To-Meteor/meteor-ia](https://github.com/Welcome-To-Meteor/meteor-ia)**, junto con el SDK de TypeScript y de
Python, la CLI y el servidor MCP. Este repositorio quedó archivado: ya no recibe cambios.

## Si es la primera vez

En Claude Code:

```
/plugin marketplace add Welcome-To-Meteor/meteor-ia
/plugin install meteor@meteor
```

Todos los detalles (la API key, los permisos, qué cuesta cada cosa y qué hacer si algo falla):
[plugins/meteor en meteor-ia](https://github.com/Welcome-To-Meteor/meteor-ia/tree/main/plugins/meteor).

## Si ya lo tenías instalado desde aquí

No lo desinstales: quitar el marketplace borra tu API key. En la terminal:

```
claude plugin marketplace add Welcome-To-Meteor/meteor-ia
claude plugin marketplace update meteor
claude plugin update meteor@meteor
```

El primer comando cambia el marketplace `meteor` al repo nuevo, y los otros dos traen la versión nueva (0.2.0, con la
skill `meteor-api` para construir sobre Meteor por API, SDK y MCP). Tu key se queda. Abre Claude Code de nuevo.

Licencia MIT. Hecho por [Meteor](https://meteor.com.co).
