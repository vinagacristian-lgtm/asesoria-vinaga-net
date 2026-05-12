# ESTADO APP VINAGA  21 Abril 2026

## Archivo principal
/var/www/asesoria.vinaga.net/index.html (115694 bytes)

## Backups disponibles
- index.backup.20260421_162908.html (backup limpio pre-sesion)
- index.backup.20260421_fixes.html (backup pre-fixes sesion 3)

## Flujos activos
- Trajes: S0 -> S1(ocasion) -> S1(color) -> S4(catalogo filtrado por color) -> S5(resumen) -> WhatsApp
- Blazer y combinados: S0 -> S1 -> S4
- Gabanes: S0 -> S1 -> S4
- Camisas y Buzos: S0 -> S4
- Accesorios: S0 -> S4 directo
- Zapatos: S0 -> S-zapatos -> S4
- Buzos capota: S0 -> S4

## S4 Trajes - VARIANTES (6 cards por color)
| key Sheet (ocasion) | Label card         | Detalle                        | Precio   |
|---------------------|--------------------|--------------------------------|----------|
| hero                | Solo traje         | Blazer + Pantalon              | $420.000 |
| hero                | Traje + Camisa     | Blazer + Pantalon + Camisa     | $530.000 |
| chaleco             | Traje + Chaleco    | Blazer + Pantalon + Chaleco    | $500.000 |
| grado               | Look Grado         | Blazer + Pantalon + Buzo       | $530.000 |
| ejecutivo           | Look Ejecutivo     | Blazer + Pantalon + Zapatos    | $670.000 |
| boda                | Look Boda          | Blazer+Pantalon+Camisa+Zap+Acc | $840.000 |

NOTA: key 'boda' (no 'matrimonio') - corregido sesion 3.
El Sheet tiene ocasion=boda para Look Boda.

## Fixes aplicados sesion 3 (21/04/2026)
1. FILTRO COLOR: s4BuildTrajes ahora filtra por window.state.color
   - Antes: mostraba todas las variantes de TODOS los colores
   - Ahora: solo muestra las 6 variantes del color seleccionado
2. COTIZAR -> S5: showScreen() expuesta al window global
   - Causa: showScreen estaba en IIFE scope, no era global
   - Fix: window.showScreen = function showScreen(id){...}
   - Resultado: COTIZAR navega correctamente a S5
3. LOOK BODA key: key:'matrimonio' -> key:'boda'
   - Para hacer match con ocasion=boda del Sheet

## Sheet Google Sheets
- ID: 1PfD7x4dZpUNTHyVU0zf1qX704rTscI1YX1d-80biwf8
- Hoja: VINAGA_Catalogo_Bot
- Columnas: tipo / color / ocasion / url_foto / precio / disponible

## Integracion WhatsApp
- Numero: 573014073086
- Tag obligatorio: #VINAGA-APP (para ruteo en Kommo via n8n)
- Funcion cotizar: s4Cotizar() -> showScreen('s5') -> s5Render()
- Funcion asesor: s4IrAsesor()

## Back navigation BLINDADO
S4->S5->back devuelve a S4
S4->back va segun cat:
  trajes: S4->S2(clima)->S1->S0
  gabanes/otros: S4->S1->S0
