---
title: "Auditoría de UI de Cuéntame"
nav_order: 3
description: Recorrido real pantalla por pantalla del build del 29 de noviembre de 2026, con capturas.
---

# Auditoría de UI de Cuéntame, pantalla por pantalla

Recorrido completo de la app con sesión iniciada y datos sembrados, tomado contra el build web servido en local con emuladores de Auth y Firestore (390x844, como un teléfono). Las capturas están en este sitio, en `assets/auditoria-ui/capturas/`.

Cada pantalla aparece una sola vez: al limpiar el manual se detectó que buena parte de las capturas era la misma pantalla repetida (la navegación web recargaba Inicio y devolvía la misma vista con otro nombre de archivo). Se conservó una imagen por estado real y se corrigió el pie de cada una.

Los hallazgos marcados "Expo Go" hay que confirmarlos en el dispositivo nativo: la web es solo una de las tres metas (nativo, Android, web).

## Hallazgos (resumen)

1. **Montos ocultos inconsistente.** Al activar "Ocultar montos", algunas cifras siguen visibles en pantalla. Comparar `pantalla010-inicio.png` (visibles) con `pantalla071-inicio-montos-ocultos.png` (ocultos). Re-verificado el 29 nov: el Balance total sigue visible con el ojito activo (`pantalla010-inicio-corregida.png`); el resto de cifras se oculta. Expo Go.
2. **Tres formatos para el mismo saldo negativo.** El saldo -$4471.78 de Tarjeta se muestra como "$ -4471.78" en rojo en Inicio, como "-$4471.78" en gris en Mis carteras y como "-$ 4471.78" en gris en el selector de cartera. Evidencia: `pantalla010-inicio.png`, `pantalla031-carteras.png`, `pantalla077-transacciones-selector-cartera.png`. Corregido en `auditoria-ui-fixes` con el módulo nuevo `src/datos/dinero.ts` (`formatoSaldo`), que usan Inicio, Mis carteras y el selector; en Inicio ya se lee "-$ 3716.98" (`pantalla010-inicio-corregida.png`).
3. **Agente sin respuesta útil.** La pregunta del agente queda enviada sin respuesta visible. Evidencia: `pantalla078-agente-respuesta.png` (pregunta enviada, conversación vacía). Expo Go.
4. **Porcentaje pegado al monto en el desglose por categoría.** Se leía "$ 211.7933%", "$ 164.4926%", etc.: faltaba separación entre monto y porcentaje. Corregido en `auditoria-ui-fixes` con un margen de 8 px; ahora se lee "$ 169.69 42%" (`pantalla0111-inicio-desglose-corregida.png`).
5. **Color del monto en el editor de transacción.** Un gasto se muestra con monto verde en el editor (`pantalla041-editar-transaccion.png`) y en rojo en la lista de Inicio (`pantalla010-inicio.png`). Corregido en `auditoria-ui-fixes`: el monto del editor usa rojo para gasto y azul para ingreso. Retomar `pantalla041-editar-transaccion.png` en la próxima pasada.
6. **"Ver informes" y "Ver detalles" no navegan: muestran el toast "En desarrollo".** El diagnóstico anterior ("recargan Inicio") era una lectura equivocada: no hay recarga, la pantalla se queda en Inicio y aparece el toast. Evidencia: `pantalla0120-informes-toast.png`. Los accesos que sí navegan son los de Transacciones (días del gráfico y categorías del desglose). Queda abierta la decisión de producto: no hay pantalla de informes todavía.
7. **El calendario solo muestra la semana corriente.** El día 22 (con movimientos) no se alcanza tocando; habría que avanzar semanas. Evidencia: `pantalla075-transacciones-calendario.png`, `pantalla0108-calendario-dia23.png`.

## 1. Entrada y onboarding

Splash y seis pasos de onboarding, en el orden del carrusel: Presentación, Gastos por mes, Balance de todo, Metas de ahorro, Agente y Privacidad. Textos legibles, ritmo correcto, nada cortado. Controles: botón SALTAR en todos los pasos, y "INICIAR SESIÓN". El salto funciona y lleva directo a login.

![Carrusel de onboarding: splash, Presentación, Gastos por mes, Balance de todo, Metas de ahorro, Agente y Privacidad]({{ '/assets/auditoria-ui/capturas/onboarding-collage.png' | relative_url }})

## 2. Login y bienvenida

Botón "Continuar con Google" claro y centrado. Tras el popup de Auth, la app aterriza en la pantalla de bienvenida, que ofrece empezar con datos vacíos o con datos de ejemplo.

![login y bienvenida]({{ '/assets/auditoria-ui/capturas/login-bienvenida-collage.png' | relative_url }})

Observación: entre el cierre del popup y el primer contenido hay una espera sin indicador de carga (web). Verificar en Expo Go si aparece el spinner nativo.

## 3. Inicio

Resumen del mes, totales, desglose por categoría, transacciones recientes y accesos rápidos.

![inicio]({{ '/assets/auditoria-ui/capturas/pantalla010-inicio.png' | relative_url }})

### 3.1 Montos ocultos

El toggle "Ocultar montos" oculta seguro, carteras y delta, pero deja el Balance total visible (hallazgo 1, re-verificado el 29 nov en el build corregido).

![montos ocultos]({{ '/assets/auditoria-ui/capturas/pantalla071-inicio-montos-ocultos.png' | relative_url }})

### 3.2 Toggle Mes / Semana

Ambos estados se pintan bien y los totales cambian de ventana.

![toggle mes]({{ '/assets/auditoria-ui/capturas/pantalla053-inicio-toggle-mes.png' | relative_url }})

### 3.3 Desglose por categoría

El desglose con barras es correcto; la separación entre monto y porcentaje quedó corregida (hallazgo 4, `auditoria-ui-fixes`):

En el collage, a la izquierda el estado original con el porcentaje pegado al monto y a la derecha el corregido:

![desglose antes y despues]({{ '/assets/auditoria-ui/capturas/desglose-antes-despues-collage.png' | relative_url }})

La lista de transacciones recientes usa rojo para gastos y verde para ingresos; el editor ahora coincide en el gasto (hallazgo 5 corregido en `auditoria-ui-fixes`).


## 4. Transacciones

Lista del día con filtros, calendario semanal y selector de cartera.

![transacciones]({{ '/assets/auditoria-ui/capturas/pantalla072-transacciones-base.png' | relative_url }})

Sin captura válida: la ayuda "?" y el avance de día con "»»". En el recorrido, esos toques recargaban Inicio (hallazgo 6), así que las capturas correspondientes eran repeticiones y se quitaron. Pendiente en Expo Go.

**Estado de las correcciones (29 nov).** Los hallazgos 2, 4 y 5 tienen corrección aplicada en la rama `auditoria-ui-fixes` del monorepo (sin fusionar ni subir); las capturas marcadas *corregida* se tomaron del build local con esa rama aplicada, con los mismos emuladores y semilla de siempre. El hallazgo 6 se re-diagnosticó: no hay recarga, es el toast "En desarrollo" (captura nueva en la sección 7). El hallazgo 1 sigue abierto: el Balance total queda visible con el ojito activo. El 3 (agente) y el 7 (calendario) siguen abiertos; el 3 tiene arreglo en curso por el equipo.

### 4.1 Calendario y día seleccionado

El calendario marca con puntos los días con movimientos. Ver hallazgo 7.

![calendario y dia 23]({{ '/assets/auditoria-ui/capturas/calendario-collage.png' | relative_url }})

### 4.2 Selector de cartera

Modal con el total y las carteras incluidas. Aquí también se ve el saldo negativo de Tarjeta en su tercer formato (hallazgo 2).

![selector cartera]({{ '/assets/auditoria-ui/capturas/pantalla077-transacciones-selector-cartera.png' | relative_url }})

## 5. Editor y formulario de transacción

El modal de edición carga categoría, cartera, nota y fecha de la transacción. En el formulario nuevo, los campos obligatorios quedan claros. El botón "Guardar" es grande y alcanzable con el pulgar.

![editor de transaccion]({{ '/assets/auditoria-ui/capturas/editor-transaccion-collage.png' | relative_url }})

Observación: color del monto inconsistente con la lista de Inicio (hallazgo 5).

## 6. Carteras y categorías

Formulario de nueva cartera y pantalla de categorías (pestaña GASTO con sus categorías sembradas).

![cartera nueva y categorias]({{ '/assets/auditoria-ui/capturas/carteras-categorias-collage.png' | relative_url }})

Sin captura válida: el formulario de nueva categoría y la lista de carteras fuera de Cuenta (la lista de carteras vive en Cuenta > Mis carteras, sección 10).

## 7. Informes

Tocar "Ver informes" o "Ver detalles" lanza el toast "En desarrollo" y no navega a ninguna pantalla (hallazgo 6 re-diagnosticado: nunca hubo recarga). Los accesos a Transacciones desde Inicio sí navegan. Captura válida del toast:

![toast ver informes]({{ '/assets/auditoria-ui/capturas/pantalla0120-informes-toast.png' | relative_url }})

## 8. Agente

El chip del agente abre la conversación con preguntas de ejemplo. Al enviar una, queda sin respuesta visible (hallazgo 3).

![agente]({{ '/assets/auditoria-ui/capturas/agente-collage.png' | relative_url }})

## 9. Deudas y préstamos

Pantalla vacía con el texto guía "Anotalos desde el + con «Deuda/Préstamo»".

![deudas y prestamos]({{ '/assets/auditoria-ui/capturas/pantalla0103-cuenta-deudasyprestamos.png' | relative_url }})

## 10. Cuenta

Perfil de la sesión y los seis acordeones: Mis carteras, Deudas y préstamos, Categorías, Soporte, Configuraciones y Acerca. Todos abren y cierran bien; el contenido coincide con lo esperado.

![cuenta]({{ '/assets/auditoria-ui/capturas/cuenta-collage.png' | relative_url }})

## 11. Navegación inferior

Los cuatro destinos del tab bar (Inicio, Transacciones, Agente, Cuenta) más el botón central "+", que abre el formulario de transacción. El tab bar es visible en todas las capturas anteriores; las capturas dedicadas a Inicio, Transacciones y Agente eran copias de esas pantallas y se quitaron.
