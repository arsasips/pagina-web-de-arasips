---
tipo: pendientes
estado: vigente
creado: 2026-10-29
actualizado: 2026-12-14
tags: [pendientes]
fuentes: ["../src/data/mockData.ts", "[[documentos-y-activos]]"]
---

# Pendientes

- **Pendiente:** horarios, direcciones y WhatsApp de ambas sedes están confirmados. El propietario confirmó que psiquiatría, fisiatría, neuropediatría y neuropsicología se ofrecen en las dos sedes; falta la distribución de los demás servicios y aclarar condiciones EPS/particulares. Enlaces Maps y vigencia de correos también pendientes.
- **Pendiente:** revisar las imágenes y videos de `Docs/` individualmente y confirmar permisos de uso, especialmente si aparecen pacientes o menores.
- **Observado en móvil (390 × 844):** no se desborda horizontalmente, pero la cabecera se ve apretada; revisar espacio y legibilidad con el logo local integrado.
- **Pendiente:** revisar el DOCX de membrete para extraer identidad y datos empresariales sin divulgar información privada.
- **Resuelto (2026-11-19):** logo local integrado en el encabezado y el pie compartidos por ambas sedes; paleta modernizada desde los tonos del logo. Pendiente revisar cabecera móvil. Las fachadas propias de ambas sedes ya se integraron.
- **Resuelto para el repositorio (2026-10-29):** retirados de los datos iniciales los registros de cita con información identificable y los testimonios no verificados. También se retiraron las identificaciones de muestra del portal y se añadió una migración local que filtra únicamente las dos claves de citas demo (`rec-001`, `rec-002`) y cuatro IDs de testimonios demo (`test-1` a `test-4`).
- **Pendiente antes de usar funciones con datos reales:** las citas y testimonios se guardan en `localStorage` sin backend ni autenticación institucional. Mantener estas funciones solo para demostración hasta que exista un destino seguro y autorizado.
- **Implementado (2026-12-11):** después de completar el proceso de agendamiento, el paciente abre el WhatsApp de la sede elegida (Valledupar o Atánquez) desde la pantalla final y adjunta allí los soportes; la pantalla indica el número de destino y la página no los carga ni guarda. **Pendiente:** comprobar qué personas tienen acceso a las cuentas/dispositivos de WhatsApp para cumplir el requisito de que solo la trabajadora autorizada los vea.
- **Pendiente de aprobación:** elegir o ajustar una de las tres propuestas visuales para las tarjetas de “Nuestros Servicios”. Ninguna variante está montada en la landing.
- **Resuelto (2026-12-11):** dirección de Valledupar corregida en la tarjeta de sede del formulario de citas y vinculada a la fuente común de direcciones; las demás secciones ya usan esa misma dirección.
- **Resuelto (2026-12-11):** al abrir el formulario se sincroniza la sede seleccionada para dirigir la solicitud y los soportes al WhatsApp correspondiente de Valledupar o Atánquez.
- **Resuelto (2026-12-14):** el formulario muestra en los pasos de datos y confirmación los cinco soportes indicados por el propietario: autorización, orden de servicio, historia clínica, documento de identidad y ADRES actualizado; se adjuntan por WhatsApp.
- **Confirmado:** dependencias instaladas y `package-lock.json` creado. `npm run lint` y `npm run build` pasaron.
- **Confirmado:** el commit inicial ya está en el repositorio público `arsasips/pagina-web-de-arasips`, rama `main`.
- **Resuelto (2026-12-11; datos confirmados el 2026-11-06):** dirección y horarios de ambas sedes reflejados en la web; la tarjeta del formulario usa ahora la misma dirección confirmada de Valledupar que las demás secciones.
- **Resuelto (2026-11-11):** ambos números del volante reciben WhatsApp: 322 499 3463 Atánquez y 310 560 6873 Valledupar. Falta verificar recepción real si el usuario lo solicita.
- **Pendiente:** enlaces de Maps de ambas sedes y vigencia de los correos del volante.
- **Pendiente:** validar vigencia de los perfiles publicados en Atánquez y Valledupar; no se publicaron credenciales ni horarios no documentados. Distribución exacta de servicios por sede y condiciones para particulares también siguen pendientes.
- **Pendiente:** identificar sede/fecha y autorización de fotos y videos de `Docs/`, con atención a personas menores; confirmar enlaces Maps y redes oficiales.
- **Pendiente:** contestar las cinco preguntas de [[plan-de-mejora]] antes de implementar cambios empresariales.
- **Confirmado por el propietario (2026-11-06):** nombre de empresa, NIT, domicilio empresarial informado, lista general de servicios y datos de dirección/horarios por sede. El propietario confirmó el 2026-11-11 que ambos números reciben WhatsApp; los detalles están en [[empresa]].
- **Pendiente:** para usar imágenes de actividades, precisar el alcance del “sí” recibido: autorización por pieza y permisos de acudientes cuando aparecen menores; confirmar frecuencia y próxima fecha.
- **Pendiente:** correo de privacidad, dirección/sede y contacto de Valledupar, enlaces de Maps/redes y existencia de testimonios autorizados.
- **Resuelto (2026-11-19):** misión, visión y perfiles disponibles de Atánquez incorporados desde originales en Docs. El propietario confirmó que los retratos están autorizados. La visión de la placa menciona 2026 y el año se omitió en la página para mantener la formulación vigente.
- **Resuelto (2026-11-19):** directorio ampliado de Atánquez actualizado desde `2PROFESIONAL - SEDE ATANQUEZ.docx`; se agregaron Vanessa Judith Arias Arias y Carmen Cecilia Paso Maestre, con su foto autorizada, y se ampliaron las fichas existentes. Original preservado en Docs.
- **Preferencia/instrucción confirmada (2026-11-06):** recordar las preguntas pendientes 2–5 de [[plan-de-mejora]] al comenzar la Etapa 2; el propietario las responderá entonces.
- **Pendiente del Paso 1:** asignar fotos/videos de actividades a sede y fecha, y confirmar autorizaciones antes de publicarlos. Las fachadas de Valledupar y Atánquez están identificadas en `Docs/`.
- **Pendiente:** confirmar vigencia de teléfonos/correos hallados en el volante, si los números reciben WhatsApp y qué servicios del material gráfico corresponden a cada sede.
- **Pendiente:** confirmar vigencia y autorización del dato profesional visible en una imagen del membrete antes de crear un perfil público.
