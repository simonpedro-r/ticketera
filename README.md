# Ticketera

Aplicación web de tickets para uso personal. Subes lo que tienes que hacer, lo vas revisando y lo vas tachando.

Es un solo archivo HTML: no hay que instalar nada, no pide cuenta y funciona sin conexión.

## Cómo abrirla

1. Descarga el proyecto con **Code > Download ZIP** y descomprímelo, o clónalo:

   ```
   git clone https://github.com/simonpedro-r/ticketera.git
   ```

2. Abre `index.html` con doble clic. Se abre en tu navegador.

## Cómo se usa

| Quiero... | Cómo |
| --- | --- |
| Agregar tickets | Escribe o pega tu lista y pulsa **Agregar** (o Ctrl + Enter). Cada línea es un ticket. |
| Empezar uno | Pulsa **Empezar** y pasa a "Haciendo". **Pausar** lo regresa a "Por hacer". |
| Tacharlo | Marca su casilla y pasa a "Hecho". Si la desmarcas, vuelve a "Por hacer". |
| Editarlo | Haz clic en su texto para cambiarlo, agregar notas o marcarlo como urgente. |
| Eliminarlo | Haz clic en su texto y pulsa **Eliminar**. Puedes deshacerlo durante unos segundos. |
| Buscar | Escribe en el buscador. Revisa títulos, notas y números de ticket. |

Los tickets urgentes aparecen primero en su sección.

También puedes pegar listas con viñetas o casillas. Lo que venga con `[x]` entra ya tachado:

```
- Llamar al dentista
- [ ] Pagar la luz
- [x] Comprar pan
```

## Dónde se guardan los tickets

Se guardan solo en el navegador donde abres la app (`localStorage`). No se envían a ningún servidor.

- No se sincronizan entre dispositivos ni entre navegadores.
- Si borras los datos del navegador, se pierden.

Usa **Descargar copia** de vez en cuando para guardar un respaldo `.json`. Con **Restaurar copia** lo recuperas o lo pasas a otro equipo; esto reemplaza los tickets que haya en ese momento.

## Tecnología

HTML, CSS y JavaScript, sin dependencias ni pasos de compilación. Todo el código está en `index.html`. Se adapta al celular y al modo claro u oscuro del sistema.
