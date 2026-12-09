---
title: 'Dos modelos, una GPU y ninguna pelea: Gufo vuelve a mi Strix Halo'
description: 'Hace un mes eché a Gufo de mi servidor. Hoy sirve Qwen4 e Inkling a la vez, los dos con visión, y Qwen4 encuentra un dato escondido en 165.000 tokens. Lo que cambié para que convivan sin pisarse.'
lang: 'es'
translationKey: 'halostrix-gufo-qwen4-inkling'
slug: 'gufo-qwen4-inkling-strix-halo'
pubDate: '2026-12-09T10:00:00+01:00'
tags: ['experiment', 'local-ai', 'amd', 'strix-halo', 'gufo', 'halogen', 'npu', 'llama-swap', 'docker', 'qwen', 'inference', 'vision']
category: 'ai'
kind: 'Experimento · Inferencia'
experimentCategory: 'inference'
draft: false
---

Esta mañana le he pasado a Qwen4 un texto de **165.000 tokens**, lo que ocupa una novela larga, con un dato escondido en la primera página. Lo ha encontrado. Lo ha leído a unos 3.000 tokens por segundo, en un mini PC que tengo encima de la mesa, con otro modelo distinto cargado a su lado en la misma GPU.

Lo gracioso es que hace un mes, en el [post sobre Halogen 0.20](/es/blog/halogen-020-npu-mantenimiento-strix-halo/), escribí muy serio que había echado a Gufo del servidor: «en producción, menos variedad de juguete y más estabilidad para el caballo de batalla». Pues Gufo ha vuelto. Y con dos modelos.

Esta es la historia de cómo me desdije en cuatro semanas sin que el servidor lo notase.

## El problema nunca fue Gufo

Lo que me molestaba en noviembre no era el motor, era la convivencia. Gufo y Halogen compartían la GPU sin reglas, y una petición despistada podía desalojar a Flash-Next de la memoria para cargar un modelo que ya ni usaba. Eso, en un servidor que mis agentes usan todo el día, es inaceptable.

En diciembre pasaron dos cosas. Salieron dos modelos que tenía muchas ganas de probar en local, **Qwen4-35B-A3B** e **Inkling 2 Mini**. Y me di cuenta de que lo que necesitaba no era menos modelos, sino reglas de tráfico.

## Las reglas de convivencia

Todo pasa por el mismo gateway, llama-swap, y ahora tiene cuatro inquilinos con normas claras:

- **Qwen4 e Inkling viven juntos en la GPU.** Se cargan solos al arrancar el servidor. Qwen4 con 256k de contexto y seis sesiones; Inkling con 128k y dos.
- **Halogen es exclusivo.** Flash-Next sigue siendo mi caballo de batalla, pero ahora lo enciendo a propósito desde el panel. Cuando entra, salen los otros dos. Cuando vuelven ellos, sale él. Nunca por accidente.
- **El autocompletado vive en la CPU.** Un Qwen2.5-Coder diminuto, de 0,5B parámetros, que no toca la GPU, así que el editor no se entera de qué modelo grande está cargado en cada momento.
- **El NPU sigue con el trabajo sucio**: embeddings, reranking, decisiones rápidas y, desde noviembre, un pequeño Qwen3.5-2B para sugerencias.

El panel de control (Halo Control, en Cockpit) tiene ahora un botón de cargar y otro de descargar por modelo, y cada uno comprueba con una inferencia real que el cambio ha funcionado. Que un modelo aparezca en la lista no significa que esté listo; eso lo aprendí a base de sustos.

## Hicieron falta 35 GiB más

En el post anterior presumí de que Halogen no necesitaba que el modelo cupiera en el GTT, la memoria que Linux deja usar a la GPU. Con dos Gufo a la vez, sí hace falta: Qwen4 ocupa unos 39 GiB e Inkling unos 33, y juntos no caben en los 61 GiB que tenía.

Así que subí el límite a **96 GiB**. Es un parámetro del kernel y un reinicio; lo interesante es el plan de vuelta atrás, que tiene un orden que importa. Primero se deja el gateway con un solo modelo en GPU, y después se baja el límite. Al revés, el servidor arrancaría intentando meter dos modelos donde ya no caben.

Con los dos cargados y atendiendo ocho peticiones a la vez, todavía quedaban unos 47 GiB de RAM libres para el sistema.

## Ahora también ven

Hasta hoy, si un agente le mandaba una captura a Qwen4 o a Inkling, la respuesta era un educado *model does not support image input*. Los proyectores de visión estaban descargados, pero nadie se los pasaba al motor. Un flag después, los dos describen imágenes.

Un aviso si lo montas en casa: Gufo no acepta URLs de tu red local, solo URLs públicas o la imagen incrustada en base64. Mándala en base64 y listo.

## La prueba que me dejó tranquilo

También he actualizado a **Gufo 0.41.0**, y no por capricho: la versión anterior tenía un fallo justo alrededor de los 125.000 tokens. Con un modelo configurado para 256k, eso no era un detalle menor.

De ahí la prueba de la novela. Por encima de 125k, con la versión nueva, recuperó el dato escondido al principio. Además, Qwen4 usa ahora un pequeño modelo borrador (DFlash2) que adelanta tokens para que el grande solo tenga que confirmarlos. Las respuestas son las mismas; solo llegan antes.

Como siempre, las imágenes de Docker y los pesos están fijados por versión exacta. El sistema se actualiza solo los domingos; los motores de inferencia, nunca sin que yo lo decida.

## Lo que todavía no sé

Para no venderte más de lo que he medido:

- No he probado carga sostenida con agentes reales, solo ráfagas cortas.
- No he llenado los contextos al máximo en todas las sesiones a la vez.
- No he medido si el borrador DFlash2 compensa frente al MTP integrado con mis propios prompts.
- No sé todavía si el Qwen3.5-2B del NPU sugiere cosas útiles.

## Moraleja

En noviembre quité modelos para ganar estabilidad. En diciembre los he vuelto a poner, pero con reglas. Resulta que el problema casi nunca es tener demasiadas cosas en el servidor. El problema es que cualquiera pueda echar a cualquiera.

Ahora mismo el Strix Halo tiene dos modelos con visión listos para mis agentes, uno con 256k de contexto, un autocompletado que vive en su propio mundo y Flash-Next a un clic. El caballo de batalla sigue en la cuadra; solo que ahora comparte establo, y cada uno tiene su puerta.

Los números completos, las pruebas y el procedimiento de vuelta atrás están en el [repositorio HalostrixLab](https://github.com/jmanuelcorral/halostrixlab), en `docs/despliegue-gufo-qwen4-inkling.md`.
