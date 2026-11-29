---
title: "ADR-0001: Arquitectura base de la demo"
nav_order: 3
description: App Expo para Android y web, libro en Firebase y agente con Gemini vía Firebase AI Logic dentro de la app.
---

# ADR-0001: Arquitectura base de la demo

Las observaciones a esta decisión se registran en el [issue #12](https://github.com/kodigo-grupo-12/documentacion/issues/12). El acuerdo del producto está en el [PRD](/documentacion/prd/prd-finanzas-personales/).

- **Fecha:** 2026-11-22
- **Estado:** Aceptada
- **Revisión:** 29 de noviembre de 2026: actualizada para reflejar la implementación (el agente corre en la aplicación con Firebase AI Logic; ya no hay proceso Ruby en Render).

## Contexto

En esta etapa la aplicación se llama Cuéntame. El nombre puede cambiar. La entrega del 29 de noviembre de 2026 es una demo, no un producto que se publique. Una persona lleva el libro de sus ingresos y sus gastos. Quien evalúa descarga una APK y la ejecuta en su propia computadora, sin usar la máquina del grupo y sin pagar una cuenta de nube.

El agente tiene que responder sobre el libro sin pedir una cuenta de cobro y sin exponer la clave del modelo dentro del paquete.

## Decisión

- Una sola aplicación Expo sirve Android y web. El repositorio es un monorepo con pnpm y Turborepo. La APK sale de Expo Build, en el plan gratis.
- El libro y la sesión viven en Firebase, plan Spark: Authentication y Cloud Firestore. El saldo no se guarda. Se calcula al mostrarlo y al responder el agente.
- La aplicación inicia sesión con Google. Tras el login, la bienvenida ofrece empezar con datos vacíos o con datos de ejemplo. Las reglas de Firestore dejan a cada sesión tocar solo su propio uid.
- El agente corre dentro de la aplicación. Consulta a Gemini mediante Firebase AI Logic (SDK `firebase/ai` con el backend GoogleAI, plan Spark). Un orquestador en la app ejecuta las llamadas de función: el agente solo lee el libro en Firestore y no escribe movimientos ni categorías.
- La conversación del agente vive en la memoria de la aplicación. El libro vive en Firestore.

## Alternativas consideradas

- **Capacitor, una web empaquetada como APK.** Cubre Android con una sola interfaz web. Se descartó porque el diseño del grupo ya era un monorepo Expo, y una app Expo también publica la web.
- **Un proceso Ruby con RubyLLM en Render.** Sacaría el agente a un servicio aparte. Se descartó porque suma un despliegue extra con arranque en frío a una demo que ya vive en planes gratis, cuando Firebase AI Logic llama al modelo desde la propia app.
- **Poner la clave de Gemini dentro de la APK.** Funciona en la computadora de quien evalúa, y cualquiera que abra el paquete puede leer la clave.
- **Cloud Run o Cloud Functions.** Ejecutan un proceso en Google y piden tarjeta. Esta demo no usa cuenta de cobro.
- **Usar la suscripción de un editor o de un asistente de programación como API del agente.** Esas cuentas no autorizan a un tercero a consumirlas desde la aplicación, y no son la API de este chat.

## Consecuencias

- **Positivas:** una sola interfaz para Android y web. Quien evalúa instala la APK y ve el libro sin depender del grupo. La clave del modelo no viaja en el paquete. El costo de la demo cabe en planes gratis.
- **Negativas / Trade-offs:** la conversación del chat no se conserva entre aperturas. La cuota gratis de Gemini puede limitar la velocidad, y la primera respuesta depende de que el proyecto de Firebase tenga habilitada la API de Gemini. Las reglas de Firestore dejan a cada sesión tocar solo su propio uid.
