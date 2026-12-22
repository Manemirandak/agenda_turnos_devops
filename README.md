# Agenda Turnos DevOps

Aplicación web estática para registrar solicitudes de turnos. El proyecto incluye una imagen Docker basada en Nginx y un flujo de integración continua en GitHub Actions.

## Estructura

```text
agenda-turnos-devops/
??? .github/workflows/ci-cd.yml
??? evidencias/
??? src/
?   ??? index.html
?   ??? styles.css
?   ??? verificacion.html
??? Dockerfile
??? docker-compose.yml
??? .gitignore
??? README.md
```

## Ejecución local

Con Docker Compose:

```bash
docker compose up --build
```

Luego, abrir `http://localhost:8080` en el navegador. Para detener el servicio:

```bash
docker compose down
```

## CI/CD

El flujo definido en `.github/workflows/ci-cd.yml` valida los archivos de la aplicación, construye la imagen Docker y comprueba que el sitio responda correctamente.
