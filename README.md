# Mi Ciclo 🩵

Aplicación web gratuita de seguimiento menstrual, preparada para GitHub Pages.

## Funciones incluidas
- Registro, edición y eliminación de periodos, síntomas, emociones y notas.
- Calendario mensual con periodos registrados y estimaciones diferenciadas.
- Cálculo del promedio de intervalos entre inicios de menstruación (hasta 6 intervalos válidos), duración del sangrado, próxima fecha orientativa y ventana fértil estimada.
- Historial, estadísticas, exportación e importación JSON.
- Perfil local, mensajes positivos y resumen de pareja con consentimiento manual.
- PWA instalable y caché offline de los archivos principales.

## Publicar en GitHub Pages
1. Abre **Settings → Pages** en este repositorio.
2. En **Build and deployment**, selecciona **Deploy from a branch**.
3. Elige la rama **main** y la carpeta **/(root)** y guarda.
4. Espera a que GitHub Pages termine el despliegue. La URL esperada es `https://junior162009.github.io/mi-ciclo/`.

## Privacidad
Los registros se guardan en `localStorage` del navegador/dispositivo. No se envían a un servidor ni se sincronizan entre dispositivos. El almacenamiento local no está cifrado por esta aplicación. No guardes datos en un dispositivo compartido sin protección. Exportar genera un archivo JSON que puede contener información íntima. El modo pareja solo prepara un texto que la usuaria revisa y comparte manualmente; no crea cuentas, enlaces de acceso ni permisos remotos.

## Limitaciones importantes
- Las estimaciones no son anticoncepción, no confirman ovulación y pueden fallar, especialmente con ciclos irregulares, pocos registros, adolescencia, posparto, lactancia o uso de anticonceptivos hormonales.
- Se requieren más datos para calcular patrones personales; con menos de 2 intervalos válidos se usa la duración configurada como referencia.
- No hay notificaciones push, sincronización, cifrado local ni acceso compartido autenticado.
- La aplicación es educativa y no diagnostica ni reemplaza atención médica.

## Desarrollo local
Abre el repositorio con un servidor estático local para probar PWA y Service Worker. No es necesario instalar dependencias externas.
