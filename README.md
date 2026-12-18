# ConSoft · Móvil

> 🇪🇸 Español · [🇬🇧 English](#english)

Apps móviles del sistema **ConSoft** para **Confort & Estilo**, una empresa familiar de Medellín de diseño, fabricación y reparación de muebles. Complementan la [versión web](https://github.com/samuelmora01/consoft-web).

Proyecto desarrollado en equipo.

## Qué incluye

| Carpeta | Para quién | Funciones |
|---|---|---|
| `consoft-admin/` | Equipo de la empresa | Citas y agenda, reservas, cotizaciones, chat en tiempo real, perfil, mapas |
| `consoft-customer/` | Clientes | Cuenta, chat con la empresa y seguimiento |

## Tecnologías

React Native con **Expo**, TypeScript, React Navigation (pestañas y pilas), **Zustand** para el estado, **Socket.IO** para el chat en tiempo real, `react-native-maps` / `expo-maps`, Expo Image Picker y React Native Web.

## Cómo correrlo en local

```bash
cd consoft-admin        # o consoft-customer
npm install
npx expo start          # abre en Expo Go, un emulador o el navegador
```

Hay una guía de trabajo con React Native en [`mobile-react-native-guide.md`](mobile-react-native-guide.md).

---

## English

Mobile apps of the **ConSoft** system for **Confort & Estilo**, a family furniture business in Medellín (Colombia). They complement the [web version](https://github.com/samuelmora01/consoft-web). Built as a team project.

- **`consoft-admin/`**: staff app (appointments, bookings, quotations, real-time chat, profile, maps).
- **`consoft-customer/`**: customer app (account, chat).

Stack: React Native with Expo, TypeScript, React Navigation, Zustand, Socket.IO, maps and image picker. Run with `npm install && npx expo start` inside each app folder.
