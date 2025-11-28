# Gestor de Logs - Aplicación de Auditoría

## Descripción

Aplicación web independiente para visualizar y auditar los logs de operaciones CRUD del sistema gestorModulos. Esta aplicación se conecta a la base de datos de Supabase para leer la tabla `public.audit_logs`.

## Características

- ✅ Autenticación con Supabase
- ✅ Visualización de logs categorizada por acción (CREATE, READ, UPDATE, DELETE)
- ✅ Filtrado por tipo de acción
- ✅ Filtrado por fecha
- ✅ Vista de timeline organizada por fechas
- ✅ Detalles expandibles con datos anteriores y nuevos
- ✅ Diseño moderno con gradientes y efectos glassmorphism

## Tecnologías

- **Next.js 15** - Framework de React
- **TypeScript** - Tipado estático
- **Tailwind CSS** - Estilos
- **Supabase** - Base de datos y autenticación
- **Lucide React** - Iconos

## Configuración

### 1. Variables de Entorno

Crear un archivo `.env.local` en la raíz del proyecto con las siguientes variables:

```env
NEXT_PUBLIC_SUPABASE_URL=https://nkredeqyyerivjecqtca.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Im5rcmVkZXF5eWVyaXZqZWNxdGNhIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjIxMTA5MjEsImV4cCI6MjA3NzY4NjkyMX0.BAZP6aKPkgk5g2Qy38prCYNAZQc4P84oHt_b8HC-ZgU
```

### 2. Instalación

```bash
npm install
```

### 3. Ejecutar en Desarrollo

```bash
npm run dev
```

La aplicación estará disponible en `http://localhost:3000`

### 4. Compilar para Producción

```bash
npm run build
npm start
```

## Uso

1. **Login**: Iniciar sesión con credenciales de Supabase
2. **Dashboard**: Ver todos los logs de auditoría
3. **Filtros**: 
   - Filtrar por tipo de acción (CREATE, READ, UPDATE, DELETE)
   - Filtrar por fecha específica
   - Limpiar filtros para ver todo
4. **Detalles**: Hacer clic en "Ver detalles" para expandir información completa del log

## Estructura del Proyecto

```
LogGestorModulos/
├── app/
│   ├── dashboard/
│   │   └── page.tsx       # Dashboard principal con logs
│   ├── layout.tsx         # Layout global
│   └── page.tsx           # Página de login
├── lib/
│   └── supabase.ts        # Cliente de Supabase
├── .env.local             # Variables de entorno (crear manualmente)
├── package.json
└── README.md
```

## Base de Datos

La aplicación lee de la tabla `public.audit_logs` que debe tener la siguiente estructura:

```sql
CREATE TABLE public.audit_logs (
  id SERIAL PRIMARY KEY,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  user_id TEXT,
  user_email TEXT,
  action TEXT, -- 'CREATE', 'READ', 'UPDATE', 'DELETE'
  table_name TEXT,
  record_id TEXT,
  old_data JSONB,
  new_data JSONB
);
```

## Independencia

Esta aplicación es completamente independiente del sistema gestorModulos principal:

- ✅ Se ejecuta en su propio puerto
- ✅ Tiene su propia configuración de entorno
- ✅ Comparte únicamente la base de datos de Supabase (solo lectura de logs)
- ✅ Puede desplegarse de forma separada

## Autor

Sistema Gestor de Módulos - 2025
