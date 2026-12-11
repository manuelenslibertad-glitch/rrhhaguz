# RR. HH. y Nómina — Grupo Aguz

Sistema web: empleados, sucursales (Perfumes Factory, Miniso, New House Design), asistencia, permisos,
amonestaciones, comisiones y nómina quincenal, con dashboard, reportes PDF/Excel y usuarios con roles.

Stack: Next.js 16 + PostgreSQL + Tailwind. Se despliega en Vercel con una base Postgres (Neon).

## Publicar en Vercel (≈15 min)
1. **Base de datos**: crea un proyecto gratis en https://neon.tech (o usa Vercel → Storage → Neon) y copia la cadena de conexión (`postgres://...?sslmode=require`).
2. **Crear tablas y datos iniciales** (desde tu computadora, una sola vez):
   ```bash
   npm install
   DATABASE_URL="<tu cadena de Neon>" SEED_ADMIN_PASSWORD="<clave inicial fuerte>" npm run db:setup
   ```
   Crea las tablas, las sucursales, los parámetros de nómina, los feriados 2026 y el usuario
   `admin@grupoaguz.com` (te pedirá cambiar la clave al entrar). Para probar con empleados de ejemplo usa `npm run db:demo`.
3. **Subir el código a GitHub** y en https://vercel.com → *Add New → Project* → importa el repositorio.
4. En **Environment Variables** de Vercel agrega:
   - `DATABASE_URL` = la cadena de Neon
   - `AUTH_SECRET` = una cadena aleatoria de 32+ caracteres (`openssl rand -base64 32`)
5. *Deploy*. Entra con el administrador, cambia la clave y crea los demás usuarios en **Usuarios y roles**.

## Desarrollo local
```bash
cp .env.example .env.local   # completa DATABASE_URL y AUTH_SECRET
npm run db:demo              # tablas + datos de ejemplo
npm run dev                  # http://localhost:3000
npm test                     # pruebas de la lógica de asistencia y nómina
```

## Roles
admin · gerente · rrhh · nomina · supervisor (de una tienda) · encargado (de una tienda) · empleado.
Supervisor y encargado solo ven y modifican datos de su sucursal. Ver la matriz en *Usuarios y roles*.

## Reglas de nómina (configurables en Configuración)
- Sueldo quincenal = sueldo mensual / 2. Valor del día = sueldo mensual / 23.83.
- Ausencia injustificada o permiso sin goce descuenta un día; el sistema genera un aviso al empleado.
- Hora extra = valor hora × 1.35. Comisión por quincena (ventas × % del empleado).
- AFP/SFS y descuento por tardanza vienen **desactivados**; el ISR se carga como "otros descuentos".
- **Validar estos parámetros con el contador y el Ministerio de Trabajo antes de pagar nóminas reales.**

## Notas
- Importación del reloj de huellas: CSV en *Asistencia → Importar*.
- Los feriados cargados son los de 2026; actualízalos cada año en Configuración.
- Sucursal 5 de Perfumes Factory: cambia el nombre placeholder en *Sucursales*.
