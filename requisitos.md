# Requisitos · Swayfi

## 1. Roles

| Rol | Quién es | Qué necesita conseguir |
|-----|----------|------------------------|
| Usuario/a | Persona que tiene Swayfi instalada en su ordenador (Windows, macOS o Linux) | Convertir uno o varios archivos a otro formato sin subirlos a internet |
| Visitante | Persona que entra en el README de GitHub o en ksaga.es sin tener la app | Descargar el instalador correcto para su sistema e instalar Swayfi |

## 2. Requisitos funcionales

| ID | El sistema permite… | Rol | Prioridad |
|----|---------------------|-----|-----------|
| RF-01 | añadir archivos arrastrándolos a la ventana | Usuario/a | M |
| RF-02 | añadir archivos eligiéndolos con el explorador del sistema | Usuario/a | S |
| RF-03 | añadir varios archivos a la vez para convertirlos en lote | Usuario/a | S |
| RF-04 | elegir el formato de salida entre los compatibles con el archivo de entrada | Usuario/a | M |
| RF-05 | convertir el archivo al formato elegido y guardar el resultado | Usuario/a | M |
| RF-06 | elegir la carpeta de destino (por defecto, Descargas) | Usuario/a | S |
| RF-07 | ver el progreso de la conversión en porcentaje | Usuario/a | S |
| RF-08 | cancelar una conversión en curso | Usuario/a | S |
| RF-09 | abrir la carpeta donde se ha guardado el resultado | Usuario/a | C |
| RF-10 | recibir un aviso si falta el motor necesario para una conversión | Usuario/a | S |
| RF-11 | descargar el instalador de su sistema desde el README | Visitante | M |

## 3. Requisitos no funcionales

| ID | Tipo | Requisito medible | ¿Cómo lo compruebo? |
|----|------|-------------------|---------------------|
| RNF-01 | Compatibilidad | Funciona en Windows 10/11, macOS 12+ (Apple Silicon) y Ubuntu 22.04+ | Instalar cada instalador y hacer una conversión en cada sistema |
| RNF-02 | Usabilidad | Una conversión se completa en 4 clics o menos desde que se abre la app | Prueba con un compañero, contando clics |
| RNF-03 | Rendimiento | Convierte un archivo de vídeo de 4 GB sin cerrarse ni quedarse sin memoria | Convertir un MP4 de 4 GB a MKV y vigilar la RAM en el administrador de tareas |
| RNF-04 | Seguridad / privacidad | Durante una conversión no se hace ninguna conexión a internet | Desconectar la red y convertir; o revisar las conexiones con Wireshark |
