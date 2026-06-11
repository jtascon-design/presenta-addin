[README.md](https://github.com/user-attachments/files/28834789/README.md)
# Presenta · Add-in PowerPoint
## Instalación y puesta en marcha

---

### Archivos incluidos

```
presenta/
├── panel_addin_powerpoint.html   ← el panel (no tocar)
├── manifest.xml                  ← configuración del add-in
├── arrancar-servidor.bat         ← arranque en Windows
├── arrancar-servidor.sh          ← arranque en Mac
└── README.md                     ← este archivo
```

---

### Requisitos previos (una sola vez)

**1. Instalar Node.js**
Descarga e instala desde https://nodejs.org (versión LTS)

**2. Instalar las herramientas necesarias**
Abre una terminal (CMD en Windows, Terminal en Mac) y ejecuta:

```bash
npm install -g http-server
npm install -g office-addin-dev-certs
```

**3. Generar los certificados HTTPS locales**

```bash
npx office-addin-dev-certs install
```

Esto genera los certificados en tu ordenador para que PowerPoint
acepte el servidor local como seguro. Solo se hace una vez.

---

### Puesta en marcha

**Cada vez que quieras usar el add-in:**

- **Windows:** doble clic en `arrancar-servidor.bat`
- **Mac:** abre Terminal, navega a la carpeta y ejecuta `bash arrancar-servidor.sh`

Deja esa ventana abierta mientras trabajas en PowerPoint.

---

### Registrar el add-in en PowerPoint (una sola vez)

**En Windows:**

1. Crea una carpeta compartida, por ejemplo `C:\AddIns\Presenta\`
2. Copia `manifest.xml` en esa carpeta
3. Abre PowerPoint
4. Archivo → Opciones → Centro de confianza →
   Configuración del Centro de confianza →
   Catálogos de complementos de confianza
5. En "URL del catálogo" escribe la ruta: `C:\AddIns\Presenta\`
6. Pulsa "Agregar catálogo" → marca "Mostrar en menú" → Aceptar
7. Cierra y vuelve a abrir PowerPoint

**En Mac:**

1. Copia `manifest.xml` en esta ruta (créala si no existe):
   `/Users/TU_NOMBRE/Library/Containers/com.microsoft.Powerpoint/Data/Documents/wef/`
2. Reinicia PowerPoint

---

### Activar el add-in en PowerPoint

1. Abre PowerPoint con tu archivo maestro
2. Insertar → Mis complementos → pestaña "Carpeta compartida"
3. Selecciona "Presenta" → Agregar
4. El panel se abre en el lateral derecho

A partir de ahí aparece disponible en todos los archivos.
No necesitas repetir este paso.

---

### Si el panel no carga

Comprueba que el servidor está arrancado (la ventana de terminal
debe estar abierta y sin errores).

Verifica que puedes acceder a esta URL en el navegador:
https://localhost:3000/panel_addin_powerpoint.html

Si el navegador muestra un aviso de seguridad, acepta la excepción
para localhost. Solo ocurre la primera vez.

---

### Para distribuirlo a todo el equipo (Microsoft 365)

El administrador de Microsoft 365 puede desplegar el add-in
centralmente desde el centro de administración:

Configuración → Aplicaciones integradas → Cargar aplicaciones
personalizadas → sube `manifest.xml`

En ese caso cada usuario necesita tener el servidor local arrancado
en su propio ordenador, o el panel debe estar alojado en un
servidor compartido (GitHub Pages, Azure, etc.).
