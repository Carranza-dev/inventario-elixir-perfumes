# Inventario Elixir Perfumes · PWA

Aplicación web instalable que **convierte el celular en un lector de códigos de barras** para controlar el inventario y las ventas de Elixir Perfumes, mi negocio de perfumería en Honduras. La uso a diario.

> El código es privado porque es de un negocio en operación. Este repositorio muestra el proyecto: qué hace y cómo está construido.

---

## Qué hace

- **Escanear con la cámara:** el celular lee el código de barras del perfume para vender, agregar stock o buscarlo. Funciona también en iPhone (Safari).
- **Ventas:** registro de cada venta con descuento automático del inventario e historial de ventas.
- **Inventario y catálogo:** stock, precios, costos y estado de cada perfume, con búsqueda y filtros.
- **Importación desde Excel:** carga la lista de precios del proveedor sin duplicar perfumes. Actualiza precios y costos sin tocar el stock ni los códigos de barras, y encuentra los encabezados aunque el archivo traiga notas arriba.
- **Exportación** del inventario.
- **Bitácora** de cada cambio: quién hizo qué y cuándo.
- **App instalable (PWA):** se agrega a la pantalla de inicio, abre a pantalla completa y muestra una página propia cuando no hay conexión.

## Seguridad

- Acceso solo para cuentas autorizadas como dueño. Cualquier otra cuenta ve todo vacío, porque la base de datos lo bloquea con **Row Level Security**.
- Registro de usuarios cerrado y llaves secretas solo en el servidor.
- API con clave propia, lista para conectar un bot.

## Stack

**Next.js 16** (App Router) · **React 19** · **TypeScript** · Tailwind CSS 4 · **Supabase** (PostgreSQL con RLS y Auth) · **ZXing** (lectura de códigos de barras) · SheetJS (Excel) · Service Worker · Vercel

## En números

| | |
|---|---|
| Pantallas | 7 (vender, ventas, agregar, inventario, catálogo, bitácora, login) |
| Migraciones SQL | 7 |
| Perfumes importados del catálogo del proveedor | 120 |

---

Desarrollado por **Isaac Carranza** · [LinkedIn](https://www.linkedin.com/in/isaac-carranza-dev) · [GitHub](https://github.com/Carranza-dev)
