# SPID / GSRPI V2 · Backend

## Procedencia y cambios

La versión inicial parte de https://github.com/mfcaicedo/gsrpi-api en el commit `08f2967`. El equipo exportó los archivos sin importar el historial. De 194 archivos originales, 192 conservan su contenido. Se ampliaron las exclusiones de Git y se sustituyeron los datos de conexión en `application.properties` por SPRING_DATASOURCE_URL, SPRING_DATASOURCE_USERNAME y SPRING_DATASOURCE_PASSWORD. Se retiró un comentario con una referencia a la conexión. El índice registra `mvnw` como ejecutable (100755).

## Compilación del 19 de diciembre de 2026

El árbol Git `3fe45bb2cc21e55b4d17d987e766ac706dd40083` incluía PROCEDENCIA.md y precede a este informe. En Docker Linux amd64 se ejecutó `mvn -B -ntp clean package -DskipTests` con Maven 3.9.6, Java 17.0.11 y Spring Boot 3.4.1. Maven compiló 183 fuentes, informó de 21 advertencias de MapStruct y terminó con código 0. Queda por comprobar si las propiedades omitidas requieren mapeo.

El JAR `gsrpi-api-0.0.1-SNAPSHOT.jar` ocupó 55,81 MiB. Su SHA-256 fue `AA83938CDCF89FF66444798324F974CD9E8F6C69A30C8C6D068846A18BC20F75`.

## Alcance de la validación

Gitleaks 8.30.1 terminó sin hallazgos en el índice revisado. Las búsquedas textuales cubrieron patrones concretos. Estas comprobaciones no descartan toda posible exposición. La validación se limitó a la compilación y los artefactos. Quedan pendientes las pruebas unitarias, funcionales y de integración, la auditoría de dependencias y el despliegue en Hostinger.
