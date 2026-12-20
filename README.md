# AgendaTurnos

Portal web estatico para visualizar especialidades, horarios y una maqueta de solicitud de turnos medicos.

## Ejecutar con Docker Compose

Requisitos: Docker Desktop.

```powershell
docker compose up --build
```

Abre:

- Portal: http://localhost:8080
- Verificacion: http://localhost:8080/verificacion.html

Para detener el servicio:

```powershell
docker compose down
```

## Construir la imagen directamente

```powershell
docker build -t agendaturnos .
docker run --rm -p 8080:8080 agendaturnos
```

Actualización para validar el flujo de Pull Request.
