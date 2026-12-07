# Bitácora: Frecuencia gemela

## 2026-12-04
**Qué se hizo:** prototipo visual (datos inventados, nada se guarda) en una sola página HTML: `prototipo\index.html`. Publicado privado como artefacto: https://claude.ai/artifact/DfbUhye2zTjoHjdNQYKz56 (slug 66912cc0-c285-4eaf-b0f7-334ec5f17a51, versión 1796393695-61f8). Flujo actual: inicio bloqueado con fondo fluido que se mueve solo y dos flechas -> tarjeta -> datos (con consentimiento) -> búsqueda -> resultado con mundo (todas las coincidencias de 75% o más, con porcentaje junto al punto, línea punteada y km al elegido) o mundo "de noche" si el doble aún no sube su perfil (el correo de ejemplo lleva a la pantalla de coincidencias). Estilo liquid glass, barra de progreso tipo paquetería, mini mundo en el logo, imagen de perfil opcional, botones "Quiero conocerlo" / "Lo voy a pensar".

**Qué se decidió:** las 8 opciones de `revisiones\2026-12-04-limpieza-visual.html` quedaron en Sí:
1. Un paso por pantalla (formulario en 5 pasos cortos; barra de progreso a 5 puntos).
2. Campos de línea, sin cajas.
3. Un solo nivel de vidrio (sin tarjetas dentro de tarjetas, sin resplandores de color).
4. Encabezado mínimo (solo mini mundo; "Prototipo" pasa a una línea al final).
5. Privacidad en una línea con "Ver reglas"; consentimiento al final junto a "Buscar".
6. Resultado más corto (sin pastillas de leyenda; tabla como resumen "9 de 10" con "Ver detalle"; lista con ciudad y %).
7. Menos color: solo lima (#d8f27e) y lila (#cfc9ff) dentro de la app.
8. Menos texto de apoyo.

**Siguiente paso:** aplicar esas 8 en sesión nueva, probar de punta a punta y republicar en el mismo artefacto. Después: versión real (Supabase + Resend; Atsel crea las cuentas).

**Notas técnicas:** archivo único ~150 KB con TopoJSON del mundo embebido (`const TOPO=`). Mundo propio en canvas 2D, fluido en WebGL2 con respaldo en CSS. Sin git aún en esta carpeta; nada se sube sin «sube los cambios».

## 2026-12-04 (limpieza visual aplicada)
**Qué se hizo:** las 8 decisiones aplicadas en `prototipo\index.html` y republicadas en el mismo artefacto (versión 1796394370-fd22). Formulario en 4 pasos cortos + Resultado (barra de 5 puntos, fina); campos de línea; un solo panel de vidrio por pantalla, sin resplandores (negro con estrellas); encabezado solo con mini mundo; "Prototipo · nada se guarda" como línea chica al final; privacidad en una línea con "Ver reglas"; consentimiento junto a "Buscar a mi doble"; resultado sin leyenda, con "13 de 13 datos coinciden · Ver detalle" y lista solo con ciudad y %; solo lima y lila dentro de la app (también en el globo y las estrellas); menos textos de apoyo.
**Probado:** inicio -> 4 pasos -> búsqueda -> 4 dobles -> elegir -> "Quiero conocerlo" -> "Ya se pueden conocer"; sin match con mundo de noche, correo de ejemplo y "Lo voy a pensar"; sin errores de consola. Se probó en el navegador integrado con ancho de móvil.
**Qué quedó:** los pasos 1 y 3 siguen con 6 campos (el formulario tiene 20 campos en 4 pasos, no caben en 2-3 cada uno); si quieres más corto, se pueden dividir en más pasos. Copia previa en `prototipo\index.backup-pre-limpieza.html`.
**Siguiente paso:** que Atsel lo revise en el artefacto. Después: versión real (Supabase + Resend; Atsel crea las cuentas).

## 2026-12-06
**Qué se hizo:** ajustes sobre la limpieza visual: foto de perfil del doble antes de confirmar (de ejemplo); sin recuadros; texto lila; inicio con fondo de estrellas (adiós fluido) y estrellas con profundidad; título del inicio en Rubik Mono One y fuentes incrustadas (Poppins, Roboto); detalle de coincidencias en 3 columnas; aviso de "solo puedes subir tus datos una vez"; modo prueba (`#prueba` o 5 clics al logo) para "Simular que confirma". Subido a GitHub en repo privado `axelsaedya-web/frecuencia-gemela`.
**Qué se decidió:** la foto se ve desde el principio; nombre e Instagram solo cuando los dos confirman.
**Siguiente paso:** versión real (Supabase + Resend; Atsel crea las cuentas). Ahí va el bloqueo de duplicados (un registro por correo e Instagram, correo confirmado) y se quita el modo prueba.
