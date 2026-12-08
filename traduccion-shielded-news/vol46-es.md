# Zcash Shielded News | Vol.46

### Gemini habilita los depósitos de ZEC blindados, Zakura revisa el futuro de Sapling, Tachyon entra en una importante auditoría de seguridad y nuevos avances impulsan el rendimiento de la red, la gobernanza y la preparación post-cuántica de Zcash

*ZecHub · 2 de diciembre de 2026* · [Original en inglés](https://zechub.substack.com/p/zcash-shielded-news-vol46-0fe)

![](https://substackcdn.com/image/fetch/$s_!n6Xc!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4f48b084-14d7-4909-a021-c46783e9727f_4800x2700.jpeg)

---

#### 💡 **Dato de la semana**

> ¿Sabías que un retraso de 12 segundos en la retransmisión de bloques equivale a casi la mitad del intervalo de bloque objetivo de Zcash, que es de 25 segundos?
>
> Zakura 1.9.0 aborda estos retrasos mejorando la programación de los anuncios de bloques, lo que permite una propagación más rápida y reduce el riesgo de bloques huérfanos.

---

#### 📩 **En la edición de hoy**

- 🏦 Gemini habilita los depósitos y retiros de ZEC blindados
- 🛡️ Zakura pide acelerar la retirada progresiva de Sapling
- ⚡ Tachyon entra en una importante auditoría de seguridad
- 🌸 Zakura 1.9.0 trae grandes mejoras en el rendimiento de la red
- 📱 ZODL presenta servidores de billetera que preservan la privacidad
- 🧬 Epoch: preparando a Zcash para un futuro post-cuántico
- 🗳️ Shielded Labs lanza el Zcash Governance Portal
- 🏛️ ZCG revisa 40 propuestas de subvención en su última reunión

---

![](https://substackcdn.com/image/fetch/$s_!A_S6!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7ab2d3ba-3c8b-471d-b474-dd4f82728878_4800x1920.jpeg)

Hasta hace poco, los usuarios podían retirar ZEC de Gemini a una dirección blindada, pero para volver a depositarlo necesitaban una dirección transparente. **Esa brecha ya se ha cerrado.**

El 24 de noviembre, Gemini introdujo los depósitos de ZEC blindados y se convirtió, según la propia empresa, en el primer gran exchange en admitir transferencias blindadas en ambos sentidos. Los clientes reciben una Unified Address cuyo receptor de Orchard dirige los nuevos pagos blindados al pool Ironwood.

Los depósitos blindados son ahora la opción predeterminada, aunque las direcciones transparentes siguen disponibles. La integración protege los detalles de las transacciones en la cadena de bloques pública sin modificar los requisitos de verificación de cuentas ni de cumplimiento normativo de Gemini.

[Lee el anuncio oficial](https://www.gemini.com/blog/shielded-zcash-deposits-are-now-available-on-gemini)

---

![](https://substackcdn.com/image/fetch/$s_!Ht9y!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd46e9aef-f4f4-468e-a171-332d481b5656_4800x1920.jpeg)

El equipo de Zakura ha recomendado acelerar la retirada progresiva prevista de **Sapling**, el pool blindado heredado de Zcash, como medida de precaución ante posibles avances en el criptoanálisis. A diferencia de Ironwood, Sapling se basa en criptografía de emparejamientos (*pairing-based*) en su sistema de pruebas de conocimiento cero.

La recomendación consiste en deshabilitar los nuevos pagos hacia Sapling mediante una futura actualización de la red, permitiendo al mismo tiempo retirar los fondos existentes. Los ataques prácticos contra la criptografía de emparejamientos siguen siendo especulativos, y el cambio propuesto aún no se ha implementado.

[Lee el artículo de Zakura](https://forum.zcashcommunity.com/t/riemann-is-solved-zcash-adapts/59672) | [Únete a la discusión](https://forum.zcashcommunity.com/t/sapling-withdraw-only-discussion-kickoff/55223)

---

![](https://substackcdn.com/image/fetch/$s_!nCmo!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd16ad5e0-f611-467d-8e23-f8c394517b0c_4800x1920.jpeg)

**El protocolo central de Tachyon ha entrado en una auditoría de seguridad en la que participan varias organizaciones**, lo que marca un nuevo hito en el desarrollo del proyecto. La iniciativa busca mejorar la escalabilidad de Zcash preservando las propiedades de privacidad de las transacciones blindadas.

En la auditoría participan zkSecurity, Sherlock, ZODL y otros revisores independientes, y hay componentes criptográficos adicionales cuya revisión está prevista para principios de diciembre con la ayuda de Zellic y Shielded Labs. También continúan la verificación formal y las optimizaciones de rendimiento.

[Lee el anuncio](https://x.com/TachyonZcash/status/2124869455952187594)

---

![](https://substackcdn.com/image/fetch/$s_!EgbJ!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1b355d8d-806a-40d5-b785-5542120b8585_4800x1920.jpeg)

Cuando el intervalo de bloque objetivo es de solo 25 segundos, cada segundo cuenta.

Publicada el 28 de noviembre, **Zakura 1.9.0** introduce mejoras de rendimiento en la red y en la minería destinadas a reducir los retrasos en la propagación de bloques y la tasa de bloques huérfanos tras la activación de NU7. La versión también reduce los tiempos de commit de los bloques hasta en un **52 % en pruebas de rendimiento**.

![](https://substackcdn.com/image/fetch/$s_!eDNT!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa64a297f-8c58-451d-8472-c4e7f58273c1.png)

La actualización mejora la forma en que los bloques se anuncian y se distribuyen entre los pares, al tiempo que prepara a Zakura para el despliegue de P2Pv2 en mainnet.

[Lee el anuncio completo de la versión](https://zakura.com/announcements/zakura-1-9-0/)

---

![](https://substackcdn.com/image/fetch/$s_!FnZf!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff7b2d601-ff8b-4d76-8de2-5e8f8f1bc97e_4800x1920.jpeg)

Shielded Labs ha publicado su primera actualización técnica sobre **Epoch**, un proyecto de investigación centrado en desarrollar un pool blindado post-cuántico de alto rendimiento para Zcash. Uno de sus principales retos es mantener la eficiencia de las pruebas de conocimiento cero sin comprometer la seguridad frente a ataques cuánticos.

Actualmente, el equipo está diseñando los circuitos fundamentales y evaluando dos enfoques: los STARK basados en hash y los SNARK basados en retículos (*lattice-based*). Su objetivo es elegir una dirección antes de finales de enero de 2027, según avance la investigación.

[Lee la actualización técnica completa](https://shieldedlabs.net/epoch-post-quantum-shielded-pool/)

---

![](https://substackcdn.com/image/fetch/$s_!V0JN!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe314449b-0606-4969-8749-827b69173077_4800x1920.jpeg)

**Shielded Labs ha presentado el Zcash Governance Portal**, una plataforma dedicada desarrollada inicialmente para la encuesta de gobernanza de NU7.1. Reúne las propuestas, las instrucciones de votación, las cifras de participación y los enlaces a fuentes públicas de cada panel de gobernanza.

Shielded Labs planea seguir desarrollando el portal a partir de futuros procesos de votación y de los comentarios de participantes y organizadores, para que la gobernanza de Zcash sea más fácil de seguir.

[Explora el Zcash Governance Portal](https://governance.shieldedlabs.net/) | [Lee el anuncio](https://forum.zcashcommunity.com/t/introducing-the-zcash-governance-portal/59602)

---

![](https://substackcdn.com/image/fetch/$s_!aTNm!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc64a9c73-c995-49b3-ab50-bd06de52dd96_4800x1920.jpeg)

Cuarenta propuestas. Una aprobación.

La reunión del 23 de noviembre del comité de **Zcash Community Grants (ZCG)** terminó con una propuesta aprobada, 32 rechazadas y siete que siguen abiertas a consideración.

El Bitcoin Takeover Podcast recibió la aprobación, mientras que se rechazaron las propuestas de interoperabilidad relacionadas con Axelar, Skyhook e IronLimb. Las solicitudes relacionadas con la divulgación de vulnerabilidades de seguridad, la verificación formal, las pruebas de rendimiento de minería, el rendimiento de la restauración de billeteras y la recuperación privada de memos siguen en evaluación.

[Lee el acta completa de la reunión](https://forum.zcashcommunity.com/t/zcash-community-grants-zcg-meeting-minutes-11-23-2026/59650)

---

## 🤝 Mantente conectado

X • Bluesky • Discord • YouTube
