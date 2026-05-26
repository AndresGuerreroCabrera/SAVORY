# Savory

Savory es una app móvil de descubrimiento, guardado y recomendación de restaurantes.

La idea principal es combinar una libreta personal de experiencias gastronómicas con funciones sociales: guardar restaurantes visitados, guardar restaurantes deseados, compartir recomendaciones, descubrir sitios nuevos y consultar la actividad de otros usuarios.

Este proyecto se está desarrollando con:

- React Native
- Expo
- TypeScript
- Supabase

---

## Objetivo del proyecto

Construir una aplicación móvil que permita a los usuarios:

- Guardar restaurantes visitados.
- Guardar restaurantes a los que quieren ir.
- Clasificar restaurantes por tipo de comida, ocasión, precio y puntuación.
- Decidir si una experiencia es pública o privada.
- Ver sus restaurantes en una lista y en un mapa.
- Descubrir restaurantes recomendados por otros usuarios.
- Seguir a otros usuarios y ver sus restaurantes públicos.
- Crear listas compartidas con amigos.

La visión final de Savory incluye cinco áreas principales:

1. Mapa
2. Listas
3. Recomendaciones
4. Feed
5. Perfil

---

## Importante para Codex

Este proyecto debe desarrollarse de forma incremental.

No se debe intentar construir toda la app de golpe.

Antes de implementar una funcionalidad nueva, hay que respetar el estado actual del MVP y evitar introducir complejidad innecesaria.

Prioridades:

1. Que la app funcione.
2. Que el código sea claro.
3. Que la estructura sea mantenible.
4. Que cada cambio sea pequeño y fácil de revisar.
5. Que no se añadan librerías innecesarias.
6. Que no se refactorice código sin motivo claro.
7. Que no se implementen funciones avanzadas antes de terminar el MVP.

---

## MVP actual

El primer MVP de Savory NO debe incluir toda la visión completa.

El objetivo inicial es construir una app simple que permita al usuario guardar y gestionar restaurantes.

### Funcionalidades del MVP

El MVP debe permitir:

- Crear cuenta.
- Iniciar sesión.
- Cerrar sesión.
- Crear perfil básico de usuario.
- Guardar un restaurante visitado.
- Guardar un restaurante deseado.
- Añadir datos básicos a una visita:
  - nombre del restaurante
  - dirección
  - puntuación
  - precio
  - tipo de comida
  - ocasión
  - comentario
  - visibilidad pública o privada
- Ver restaurantes guardados en una lista.
- Ver restaurantes deseados en una lista.
- Editar un restaurante guardado.
- Eliminar un restaurante guardado.
- Ver restaurantes en un mapa simple.

---

## Funcionalidades fuera del MVP inicial

Estas funcionalidades forman parte de la visión de Savory, pero NO deben implementarse todavía salvo que se indique explícitamente:

- Feed social.
- Recomendaciones tipo swipe.
- Sistema de puntuación de usuarios.
- Listas compartidas.
- Algoritmo de recomendaciones.
- Fotos de platos.
- Fotos del local.
- Comentarios agregados de otros usuarios.
- Notificaciones push.
- Chat.
- Pagos.
- Reservas.
- Panel de administración.
- Diseño visual avanzado.

---

## Stack técnico

### Frontend móvil

- React Native
- Expo
- TypeScript
- Expo Router
- React Hook Form
- Zod
- TanStack Query

### Backend / BaaS

- Supabase Auth
- Supabase Postgres
- Supabase Storage
- Supabase Row Level Security

### Mapas y geolocalización

Se usará una solución compatible con Expo.

La búsqueda avanzada de restaurantes mediante APIs externas puede añadirse más adelante. Para el MVP, se permite introducir restaurantes manualmente si simplifica el desarrollo.

---

## Estructura recomendada del proyecto

```txt
savory/
├── app/
│   ├── (auth)/
│   │   ├── login.tsx
│   │   └── register.tsx
│   ├── (tabs)/
│   │   ├── map.tsx
│   │   ├── lists.tsx
│   │   └── profile.tsx
│   ├── restaurant/
│   │   ├── new.tsx
│   │   ├── [id].tsx
│   │   └── edit/[id].tsx
│   └── _layout.tsx
│
├── components/
│   ├── ui/
│   ├── forms/
│   └── restaurants/
│
├── features/
│   ├── auth/
│   ├── restaurants/
│   ├── profiles/
│   └── map/
│
├── lib/
│   ├── supabase.ts
│   ├── queryClient.ts
│   └── constants.ts
│
├── types/
│   ├── database.ts
│   ├── restaurant.ts
│   └── user.ts
│
├── supabase/
│   └── migrations/
│
├── assets/
│
├── README.md
└── package.json