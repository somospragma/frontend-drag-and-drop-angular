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


### Descripción de Componentes

#### **1. upload-documents**
Componente principal para la carga de documentos. Permite al usuario seleccionar o arrastrar archivos, valida extensión y tamaño, inicia la subida y procesamiento, y gestiona el estado de carga. Emite eventos con los archivos subidos y mantiene los arrays de archivos originales y procesados.
- retryProcessFile Incluye manejo de errores y reintentos automáticos.

#### **2. table-docs**
Componente para visualizar los documentos subidos y procesados. Muestra listas separadas para archivos originales y procesados, permite descargar cada archivo y muestra el estado de carga si está activo.

#### **3. header**
Componente de encabezado de la aplicación. Incluye el logo y branding institucional.

#### **4. drag-drop.directive**
Directiva personalizada que habilita la funcionalidad de arrastrar y soltar archivos sobre el área de carga, gestionando los eventos de drag & drop y comunicando los archivos al componente principal.

#### **5. services/documents.service.ts**
Servicio encargado de la integración con los servicios backend:
- Solicita URLs prefirmadas para la subida de archivos.
- uploadDocument Realiza la subida de archivos al bucket.
- processFile Solicita el procesamiento de los archivos.
- getDownloadUrl Obtiene las URLs de descarga de los archivos procesados.
- Incluye manejo de errores y reintentos automáticos.

#### **6. constants/urls.constants.ts**
Archivo de constantes donde se configuran las URLs de los servicios backend utilizados por la aplicación.

#### **7. assets/images/**
Carpeta con imágenes utilizadas en la interfaz, como íconos, logos y gráficos de ayuda.

---

#### **8. Estructura del proyecto

frontend-drag-and-drop-angular/
│
├── src/
│   ├── app/
│   │   ├── components/
│   │   │   ├── header/             # Componente de encabezado (logo y branding)
│   │   │   ├── table-docs/         # Componente para visualizar y descargar documentos
│   │   │   └── upload-documents/   # Componente principal para carga y procesamiento de documentos
│   │   ├── constants/
│   │   │   └── urls.constants.ts   # Archivo de constantes con URLs de servicios backend
│   │   ├── directives/
│   │   │   └── drag-drop.directive.ts # Directiva personalizada para drag & drop de archivos
│   │   ├── pages/
│   │   │   └── home/               # Página principal de la aplicación
│   │   ├── services/
│   │   │   ├── documents.service.ts     # Servicio para integración con backend (subida, procesamiento, descarga)
│   │   │   └── documents.service.spec.ts # Pruebas unitarias del servicio de documentos
│   │   ├── app-routing.module.ts   # Módulo de rutas de la aplicación
│   │   ├── app.component.*         # Componente raíz de la aplicación
│   │   ├── app.module.ts           # Módulo principal de la aplicación
│   ├── assets/
│   │   ├── images/                 # Imágenes usadas en la interfaz (íconos, logos, etc.)
│   │   └── .gitkeep                # Archivo para mantener la carpeta en el repositorio
│   ├── favicon.ico                 # Ícono de la aplicación
│   ├── index.html                  # Archivo HTML principal
│   ├── main.ts                     # Punto de entrada de la aplicación Angular
│   ├── styles.css                  # Estilos globales
│
├── .editorconfig                   # Configuración de estilos de código
├── .gitignore                      # Archivos y carpetas ignorados por git
├── angular.json                    # Configuración del proyecto Angular
├── package.json                    # Dependencias y scripts del proyecto
├── README.md                       # Documentación del proyecto
├── tsconfig*.json                  # Configuración de TypeScript
├── .vscode/                        # Configuración recomendada para VS Code
│
└── .angular/                       # Caché interna de Angular (puede ser ignorada)

---

#### **9. Versiones y Stack Tecnológico

- **Angular:** 15.x
- **Node.js:** 18.x o superior
- **npm:** 9.x o superior
- **TypeScript:** 4.9.x
- **GitHub Desktop:** (opcional, para gestión sin comandos)

Puedes consultar las versiones exactas en el archivo `package.json` del proyecto.

---

#### **10. Instalación

1. **Clona el repositorio:**
    git clone https://github.com/somospragma/frontend-drag-and-drop-angular.git
2. **Instala las dependencias:**
    npm install
3. **Ejecuta la aplicación:**
    npm run start
4. **Abre** [http://localhost:4200](http://localhost:4200) **en tu navegador.**

---

#### **11. Uso

1. Arrastra o selecciona un archivo PDF (u otro permitido).
2. Espera a que el archivo sea procesado.
3. Descarga el archivo procesado desde la tabla de documentos.

---

#### **12. Personalización

- Modifica las extensiones y tamaño máximo permitidos en `upload-documents.component.ts`.
- Configura las URLs de los servicios en `constants/urls.constants.ts`.

---

#### **13. Pruebas

Ejecuta las pruebas unitarias con:
    ng test

---

#### **14. Contribuciones

¡Las contribuciones son bienvenidas!  
Por favor, abre un issue o pull request para sugerencias o mejoras.

---

#### **15. Licencia

    MIT
