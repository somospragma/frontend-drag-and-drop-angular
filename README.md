# Plataforma de Carga y Procesamiento de Documentos

Aplicación Angular para cargar, validar, procesar y descargar documentos (PDF y otros formatos) integrándose con servicios backend, ideal para procesos de vinculación y cumplimiento normativo.

---

## Características

- Carga de archivos mediante drag & drop o selector.
- Validación de extensión y tamaño de archivos.
- Subida y procesamiento asíncrono de documentos vía servicios backend.
- Visualización y descarga de documentos originales y procesados.
- Interfaz intuitiva y responsiva.
- Manejo de errores y reintentos automáticos en el procesamiento.
- Personalización de extensiones y tamaño máximo permitido.
- Separación clara entre archivos subidos y archivos procesados.

---

## Versiones y Stack Tecnológico

- **Angular:** 15.x
- **Node.js:** 18.x o superior
- **npm:** 9.x o superior
- **TypeScript:** 4.9.x
- **GitHub Desktop:** (opcional, para gestión sin comandos)

Puedes consultar las versiones exactas en el archivo `package.json` del proyecto.

---

## Instalación

1. **Clona el repositorio:**
    git clone https://github.com/somospragma/frontend-drag-and-drop-angular.git
2. **Instala las dependencias:**
    npm install
3. **Ejecuta la aplicación:**
    npm run start
4. **Abre** [http://localhost:4200](http://localhost:4200) **en tu navegador.**

---

## Uso

1. Arrastra o selecciona un archivo PDF (u otro permitido).
2. Espera a que el archivo sea procesado.
3. Descarga el archivo procesado desde la tabla de documentos.

---

## Personalización

- Modifica las extensiones y tamaño máximo permitidos en `upload-documents.component.ts`.
- Configura las URLs de los servicios en `constants/urls.constants.ts`.

---

## Pruebas

Ejecuta las pruebas unitarias con:
    ng test

---

## Contribuciones

¡Las contribuciones son bienvenidas!  
Por favor, abre un issue o pull request para sugerencias o mejoras.

---

## Licencia

    MIT
