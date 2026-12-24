# Ticketera

Aplicación web de tickets para uso personal. Subes lo que tienes que hacer, lo vas revisando y lo vas tachando.

**[Abrir la ticketera](https://simonpedro-r.github.io/ticketera/)**

No hay que instalar nada. Puedes usarla sin cuenta, o entrar con Google para ver los mismos tickets en todos tus dispositivos.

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

**Sin cuenta:** solo en el navegador donde abres la app (`localStorage`). Si borras los datos del navegador, se pierden.

**Con tu cuenta de Google:** en Firebase (Cloud Firestore), y se sincronizan entre tus dispositivos. Cada persona solo puede leer y cambiar sus propios tickets. Si te quedas sin conexión con la app abierta, los cambios se suben al reconectar.

La primera vez que entras, el botón **Subir tickets de este navegador** pasa a tu cuenta los que ya tenías.

Con **Descargar copia** guardas un respaldo `.json`. Con **Restaurar copia** lo recuperas; esto reemplaza los tickets que haya en ese momento.

## Usar tu propia copia

La configuración de Firebase está en la constante `FIREBASE` de `index.html`. Para usar tu propio proyecto:

1. Crea un proyecto en Firebase, activa el acceso con Google y autoriza tu dominio.
2. Crea una base de datos de Firestore y publica estas reglas:

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{uid}/{document=**} {
         allow read, write: if request.auth != null && request.auth.uid == uid;
       }
     }
   }
   ```

3. Cambia `FIREBASE` y `SITE` por los tuyos.

Si abres `index.html` directamente desde tu computadora, funciona sin cuenta.

## Tecnología

HTML, CSS y JavaScript en un solo archivo, sin pasos de compilación. La cuenta y la sincronización usan el SDK web de Firebase. Se adapta al celular y al modo claro u oscuro del sistema.
