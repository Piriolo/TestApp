# Brief: Kostea App (Calculadora de Costos y Rentabilidad — PWA / Móvil)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.
This brief defines the exact End-to-End journeys to validate on **Kostea App** (`cl.kostea.app` / `kostea.app`).

## Scope & Rules
- Test the app in Spanish (`es-CL`) with Chilean Pesos (CLP) formatted with thousands separator (e.g. `$15,500`).
- Do **not** complete real payment checkouts; only test the Free plan limits and the in-app Plan Switcher if needed.
- Verify mobile usability: no clipped labels, no horizontal overflow on tables, and bottom navigation bar (`Catálogo`, `Proyección`, `Insumos`, `Perfil`) must never block action buttons.

## Required End-to-End Flows

### Flow 1: Registro, Onboarding e Inicio de Sesión
1. On the **Kostea App** welcome screen, create a free account using Email + Password (e.g. `camila@kostea.cl` / `clave1234`).
2. Complete the 4-step Onboarding wizard:
   - Business name (e.g. `Taller Kostea`).
   - Industry: `Manufactura / Artesanía` (confirm cost blocks appear active).
   - Currency `$` (no decimals), hourly rate `6000`, `kWh` value `200`.
   - Tax regime: `Precios Netos + Impuesto (IVA)` at `19%`.
3. Confirm you land on **Catálogo de Productos y Servicios** with 3 starter items (`3 de 3` in Plan Emprendedor).
4. If visible on your screen size, sign out and log back in via **Iniciar sesión**, confirming onboarding is skipped and data persisted.

### Flow 2: Insumo con Conversión de Unidades (`metros` → `cm`)
1. Open the **Insumos** tab and tap **Nuevo Insumo**.
2. Create `"Lona Impermeable E2E"`, unit `metros`, purchase cost `10000`, and save. Confirm `$10,000` appears in the table.
3. Return to **Catálogo**, tap **Editar y Costear** on any item, go to the **Insumos** step, and tap **Elegir del Catálogo**.
4. Select `"Lona Impermeable E2E"`, switch its usage unit from `metros` to `cm`, and enter quantity `50`.
5. Verify the row shows **"Conversión automática: comprado en metros"** and calculates subtotal **`$5,000`**.

### Flow 3: Cálculo Completo de Producto (Costeo + Margen + IVA)
1. In **Catálogo**, delete one starter item so you have a free slot (2/3), then tap **Nuevo Ítem**.
2. Name it `"Bolso E2E Completo"` and complete all cost steps:
   - **Insumos:** `"Lona Impermeable E2E"`, `50 cm` (`$5,000`) + **Merma `10%`** (`$500`) → Subtotal Insumos **`$5,500`**.
   - **Energía y Equipos:** Global kWh `200`, add 1 machine with `1000` Watts for `30` `Min` (`$100`) + fixed wear cost `200` → Subtotal Equipos **`$300`**.
   - **Mano de Obra:** Global rate `6000`/h, stages `15` min + `30` min + `15` min (`60 min`) → Costo Mano de Obra **`$6,000`**.
   - **Contingencia y Venta:** Contingencia **`10%`** (`$1,180`) + extra cost `"Empaque E2E"` `500` × `1` (`$500`).
   - **Precio y Ganancia:** Markup **`50%`** + enable **IVA `19%`**.
3. Verify the live summary and saved catalog card show:
   - **Costo Unitario Total:** `$13,480`
   - **Ganancia Neta / unidad:** `$6,740`
   - **Precio Final al Público (c/IVA):** `$24,062`
4. Tap **Guardar Ítem y Costos** and confirm the card appears in **Catálogo** with those exact figures.

### Flow 4: Bloqueo de Límites en Plan Emprendedor (Gratis)
1. With 3 active items in **Catálogo** (`3 de 3`), tap **Nuevo Ítem**.
2. Verify the upgrade dialog opens displaying **"Límite del Plan Emprendedor alcanzado"** and showing **Plan Taller / Pro** (`$6,990 CLP / mes`) and **Plan Pyme / Equipo** (`$14,990 CLP / mes`).
3. Close the dialog, navigate to **Proyección**, tap **Exportar PDF**, and verify the upgrade dialog blocks export with **"Exportación a Excel y PDF (Plan Pro)"**.
