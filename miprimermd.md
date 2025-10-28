# Esto es el titulo para el ejericcio de Markdown

## Subtitulo del ejemplo

Esto esta escrito en  **negritas** , *cursiva* y `subrallado`

```
function jugar(eleccionUsuario) {
              let eleccionBot = opciones[Math.floor(Math.random() * opciones.length)];
              let resultado = determinarGanador(eleccionUsuario, eleccionBot);
              $('#elecciones').text(`Tú elegiste: ${eleccionUsuario} | Bot eligió: ${eleccionBot}`);
              $('#resultado').text(resultado);
         }
```

1. Elemnto lista 1 ordenado
2. Elemnto lista 2 ordenado
3. Elemnto lista 3 ordenado 

- Elemnto lista 1 desordenado
- Elemnto lista 2 desordenado
- Elemnto lista 3 desordenado

[Web Aules](https://portal.edu.gva.es/aules/)

[Enlace a otro fichero](misegundomd.md)

![ Imagen](arbol.jpg)

| Columna 1 | Columna 2 | Columna 3 |
|-----------|-----------|-----------|
| Dato 1    | Dato 2    | Dato 3    |
| Dato 4    | Dato 5    | Dato 6    |