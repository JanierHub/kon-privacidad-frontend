![Kon-Privacidad: publicaciones y horario en el celular](https://raw.githubusercontent.com/JanierHub/JanierHub/main/assets/tarjeta-kon-privacidad.svg)

# Kon-Privacidad

App móvil de Kon-Privacidad, red social privada para la comunidad de la Universidad Konrad Lorenz. Construida con React Native + Expo y Supabase.

| Publicaciones | Horario |
|:---:|:---:|
| <img src="docs/publicaciones.jpg" width="260" alt="Pantalla de inicio con publicaciones"> | <img src="docs/horario.jpg" width="260" alt="Pantalla de horario semanal"> |

Las capturas usan datos de ejemplo.

## Qué tiene

| Sección | Para qué sirve |
|---|---|
| Inicio y Publicaciones | Ver y crear publicaciones con foto o video |
| Noticias | Novedades de la comunidad |
| Calendario | Próximos eventos |
| Horario | Clases de cada usuario por día, con imagen del horario |
| Tutorías | Horarios de tutorías |
| Alertas | Avisos por prioridad |
| Perfil | Datos de la cuenta |

El registro solo acepta correos institucionales.

## Dónde está cada cosa

| Carpeta | Qué hay |
|---|---|
| [`src/screens/`](src/screens) | Pantallas |
| [`src/navigation/`](src/navigation) | Menú inferior, rutas y colores |
| [`src/services/`](src/services) | Conexión con Supabase |
| [`supabase/functions/`](supabase/functions) | Funciones del servidor |
| `supabase-*.sql` | Base de datos y datos de ejemplo |

## Ejecutar

```bash
npm install
cp .env.example .env
npm start
```

Después se abre en el celular con Expo Go o en un emulador.
