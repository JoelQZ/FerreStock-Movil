# Despliegue de FerreStock en un servidor

FerreStock son **tres aplicaciones** que comparten **una sola base de datos MySQL** y **un mismo inicio de sesión JWT**:

| Repositorio | Qué contiene | Tecnología |
|---|---|---|
| [FerreStock-Admin](https://github.com/JoelQZ/FerreStock-Admin) | Panel de administración y API principal (login) | Django 6.1 + DRF · React 19 + Vite |
| [FerreStock-POS](https://github.com/JoelQZ/FerreStock-POS) | Punto de venta para el cajero | Spring Boot 4.1 (Java 21) · React 19 + Vite |
| [FerreStock-Movil](https://github.com/JoelQZ/FerreStock-Movil) | App del administrador | Kotlin + Jetpack Compose |

Este documento explica cómo pasar de la PC (`localhost`) a un servidor en internet. **Este repositorio:** app móvil (Kotlin), pasos 6 a 8.

---

## 1. Diagrama de arquitectura

![Arquitectura de FerreStock](docs/arquitectura.png)

- Los **clientes** (panel, POS y app) hablan con los **servidores** por **REST + JWT**.
- **Django** emite el token en `/api/auth/login/`. **Spring Boot** lo valida con el **mismo secreto** (`JWT_SECRET` = `SECRET_KEY` de Django).
- Los dos servidores usan la misma base **MySQL `ferrestock_db`**. Django es el dueño del esquema (migraciones) y Spring Boot solo lo valida (`ddl-auto: validate`).

## 2. Modelo entidad-relación (MER)

![Modelo entidad-relación](docs/mer.png)

20 tablas en 7 módulos: usuarios y roles, catálogo (producto, categoría, marca, unidad), inventario (ingresos y kárdex), caja (turnos y movimientos), ventas (venta, detalle, pagos, comprobantes), configuración del negocio y predicción IA.

## 3. Diagrama de Gantt

![Diagrama de Gantt](docs/gantt.png)

4 sprints entre las semanas 7 y 15: 17 historias de usuario, 68 tareas y 162 horas.

---

## 4. Dónde se despliega cada parte

```
                Vercel                          Render / Railway                Aiven
  ┌───────────────────────────────┐   ┌──────────────────────────────┐   ┌──────────────┐
  │ Admin React  → admin.vercel   │──▶│ Django (gunicorn)  :443      │──▶│              │
  │ POS React    → pos.vercel     │──▶│ Spring Boot (Docker) :443    │──▶│ MySQL 8      │
  └───────────────────────────────┘   └──────────────────────────────┘   │ ferrestock_db│
  App móvil (APK) ─────────────────────▶ Django                           └──────────────┘
```

| Parte | Servicio | Por qué |
|---|---|---|
| Frontends (Admin y POS) | **Vercel** | Gratis para React + Vite, se conecta a GitHub y despliega en cada `push`. |
| Backends (Django y Spring Boot) | **Render** (o Railway) | Ejecuta Python y Docker, también se conecta a GitHub y da HTTPS. |
| Base de datos | **Aiven for MySQL** | MySQL 8 administrado, con plan gratuito. Supabase no sirve sin migrar, porque es PostgreSQL. |
| App móvil | **APK** firmado | Se instala en el celular apuntando al Django publicado. |

**Orden recomendado:** 1) base de datos → 2) Django → 3) Spring Boot → 4) frontends → 5) app móvil.

---

## 5. Paso 1: base de datos en Aiven (una sola vez)

1. Crear una cuenta en <https://aiven.io> → **Create service** → **MySQL** → plan *Free*.
2. Copiar los datos de conexión: **host, puerto, usuario `avnadmin`, contraseña**. Aiven exige **SSL**.
3. Crear la base `ferrestock_db` e importar los datos desde la PC:

```bash
mysql -h <HOST> -P <PUERTO> -u avnadmin -p --ssl-mode=REQUIRED -e "CREATE DATABASE ferrestock_db CHARACTER SET utf8mb4;"
mysql -h <HOST> -P <PUERTO> -u avnadmin -p --ssl-mode=REQUIRED ferrestock_db < ferrestock_db.sql
```

> `ferrestock_db.sql` es el respaldo generado con `mysqldump`. También se puede partir de cero y dejar que `python manage.py migrate` cree las tablas.

---
## 6. Paso 2: backend que consume la app

La app móvil **solo habla con Django**. Antes de compilarla, Django ya debe estar publicado (ver `DESPLIEGUE.md` del repo FerreStock-Admin), por ejemplo en `https://ferrestock-admin.onrender.com/`.

## 7. Paso 3: apuntar la app al servidor

En `app/src/main/java/pe/ferrestock/app/data/remote/RetrofitClient.kt` cambiar la URL base:

```kotlin
// Desarrollo (emulador):       "http://10.0.2.2:8000/"
// Desarrollo (celular por USB): "http://127.0.0.1:8000/"  + adb reverse tcp:8000 tcp:8000
// Producción:
private const val BASE_URL = "https://ferrestock-admin.onrender.com/"
```

Con **HTTPS** no hace falta permitir tráfico en texto plano (*cleartext*) en el `AndroidManifest`.

## 8. Paso 4: generar el APK

1. Android Studio → **Build → Generate Signed App Bundle / APK** → **APK**.
2. Crear un *keystore* (guardarlo fuera del repo, nunca se sube) → variante **release**.
3. El archivo queda en `app/release/app-release.apk`. Se instala en el celular (`minSdk 26`, Android 8 o superior) o se publica en Google Play con un **App Bundle (.aab)**.
4. Iniciar sesión con un usuario **ADMINISTRADOR**. La app rechaza a los cajeros.

> **Room** guarda la última información en el celular, así que la app sigue mostrando datos si se pierde la conexión con el servidor.

---

## Seguridad en producción (checklist)

- [ ] `DEBUG=False` en Django.
- [ ] `SECRET_KEY` / `JWT_SECRET` largos, iguales en Django y Spring Boot, y **solo** en variables de entorno.
- [ ] Ninguna contraseña en el código: `.env`, `application.yml` con credenciales y keystore fuera de Git.
- [ ] `CORS` y `ALLOWED_HOSTS` solo con los dominios reales (nada de `*`).
- [ ] Todo por **HTTPS** (Vercel y Render lo dan gratis).
- [ ] Base de datos con **SSL** y respaldo periódico (`mysqldump`).

## Problemas comunes

| Problema | Causa probable |
|---|---|
| El login funciona en el panel pero el POS dice 401 | `JWT_SECRET` distinto de la `SECRET_KEY` de Django |
| Error **CORS** en el navegador | Falta el dominio de Vercel en `CORS_ALLOWED_ORIGINS` / `FERRESTOCK_CORS_ORIGENES` |
| `404` al recargar una página en Vercel | Falta `vercel.json` con el *rewrite* a `index.html` |
| Spring Boot no arranca: `Schema-validation` | La base de Aiven no tiene todas las tablas |
| Django: `DisallowedHost` | El dominio de Render no está en `ALLOWED_HOSTS` |
| La primera petición tarda ~30 s | El plan gratis de Render "duerme" el servicio tras 15 min sin uso |

Desarrollo local: ver el `README.md` de cada repositorio.
