# Zcash Shielded News | Vol.43

[![](https://substackcdn.com/image/fetch/$s_!61NQ!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbbafcea2-0800-4fce-8cb8-b0096de3b728_4800x2700.jpeg)](https://substackcdn.com/image/fetch/$s_!61NQ!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbbafcea2-0800-4fce-8cb8-b0096de3b728_4800x2700.jpeg)

## **💡 Dato de la semana**

> **¿Sabías que Ironwood contiene aproximadamente el 85 % de todos los ZEC blindados?**
>
> Al 8 de noviembre, alrededor de **4,24 millones de ZEC** se encontraban en el pool Ironwood, de un total aproximado de **4,99 millones de ZEC** distribuidos en los pools blindados de Zcash.
>
> Introducido en 2026, Ironwood se ha convertido en el pool blindado más grande de Zcash por saldo, tras la transición desde Orchard.

---

### **📩 En la edición de hoy**

⚡ **Desarrolladores de Zcash proponen bloques de 20 segundos**

🔐 **Vizor Wallet añade compatibilidad con NU7 y mejora su integración con Ledger**

🛡️ **Cake Wallet añade compatibilidad con NU7 e integración con Ledger**

📜 **Nuevos borradores de ZIP exploran la mensajería privada entre wallets y la votación de los tenedores de monedas**

🏛️ **El Zcash Development Fund entra en su fase de consulta comunitaria**

🌍 **Zcash amplía su alcance entre desarrolladores en África**

🚀 **Project Tachyon presenta la visión de escalabilidad a largo plazo de Zcash**

---

[![](https://substackcdn.com/image/fetch/$s_!36g4!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fdc67535f-ec47-46a1-b18a-ff1f70d0a047_4800x1920.jpeg)](https://substackcdn.com/image/fetch/$s_!36g4!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fdc67535f-ec47-46a1-b18a-ff1f70d0a047_4800x1920.jpeg)

Apenas unos días después de que NU7 redujera el intervalo objetivo entre bloques de Zcash de 75 a 25 segundos, los desarrolladores Dev Ojha y Evan Forbes presentaron una **[nueva propuesta](https://github.com/zcash/zips/pull/1437)** para bajarlo a **20 segundos**. El cambio reduciría aún más los tiempos de confirmación y mejoraría la experiencia en pagos cotidianos, depósitos en exchanges y swaps entre cadenas.

La propuesta se apoya en mejoras recientes del rendimiento de la red: las pruebas de estrés muestran tasas de bloques huérfanos de entre **1,9 % y 3,3 %** con distintas configuraciones de nodos. Para no aumentar los requisitos de sincronización de las wallets, los cambios propuestos mantendrían la capacidad diaria actual de transacciones blindadas de Zcash, su calendario de emisión y el límite de suministro de 21 millones de ZEC. Se espera que el borrador se someta a las próximas encuestas comunitarias para su posible inclusión en **NU7.1**, aunque aún no se ha fijado una fecha de activación.

---

[![](https://substackcdn.com/image/fetch/$s_!CEpy!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff1f7b1dc-278e-4770-84ae-dc797fb1acd8_4800x1920.jpeg)](https://substackcdn.com/image/fetch/$s_!CEpy!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff1f7b1dc-278e-4770-84ae-dc797fb1acd8_4800x1920.jpeg)

En un **[episodio de Bankless](https://x.com/Bankless/status/2117240314100654158)** del 2 de noviembre, el cofundador de Zcash Sean Bowe y el desarrollador Dev Ojha conversaron sobre las tecnologías necesarias para escalar los pagos privados, incluida la ambición a largo plazo de alcanzar **50.000 transacciones por segundo**. La conversación abordó cómo Zcash podría superar sus limitaciones actuales en capacidad de transacciones, sincronización de wallets y almacenamiento de la blockchain sin renunciar a sus garantías de privacidad.

Una pieza clave de esta visión es **Project Tachyon**, que desarrolla pruebas de conocimiento cero recursivas para agregar transacciones blindadas, reduciendo los costos de verificación y la cantidad de datos que deben conservar los nodos. Los desarrolladores también hablaron de **Private Information Retrieval (PIR)** como una forma de que las wallets comprueben si han recibido pagos sin revelar sus consultas a los servidores. Tachyon sigue en desarrollo y requerirá más pruebas, revisiones de seguridad y la aprobación de la comunidad antes de cualquier activación en mainnet.

---

[![](https://substackcdn.com/image/fetch/$s_!_Y40!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F57b4e9fe-b928-4193-b673-839b4562b549_4800x1920.jpeg)](https://substackcdn.com/image/fetch/$s_!_Y40!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F57b4e9fe-b928-4193-b673-839b4562b549_4800x1920.jpeg)

Vizor Wallet lanzó la versión 0.0.63, con compatibilidad total con la Network Upgrade 7 (NU7) de Zcash en sus aplicaciones de escritorio y móviles. La actualización permite que la wallet funcione bajo las nuevas reglas de la red, incluidos los bloques de 25 segundos, e introduce la posibilidad de migrar fondos de Orchard a Ironwood usando wallets de hardware Ledger.

Esta versión se suma a mejoras recientes en la conectividad Bluetooth de Ledger, la recuperación de transacciones con Keystone y la sincronización de la wallet. Los usuarios de Ledger ya pueden migrar de inmediato a Ironwood con la app de Zcash actualizada, y Vizor ofrece indicaciones para completar las migraciones que hayan quedado interrumpidas por la actualización de la red. Estas mejoras facilitan la gestión de ZEC blindados manteniendo las claves privadas protegidas en dispositivos de hardware.

---

[![](https://substackcdn.com/image/fetch/$s_!PN84!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9f3f4fc8-738b-48d3-aba2-8b2f3ec54c22_4800x1920.jpeg)](https://substackcdn.com/image/fetch/$s_!PN84!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9f3f4fc8-738b-48d3-aba2-8b2f3ec54c22_4800x1920.jpeg)

Cake Wallet lanzó la versión 6.5.3 para iOS y Android, con compatibilidad con la Network Upgrade 7 (NU7) de Zcash y con wallets de hardware Ledger. La actualización permite a los usuarios seguir gestionando sus ZEC blindados bajo las nuevas reglas de consenso de la red, incluidos sus intervalos de bloque más rápidos de 25 segundos.

La versión también amplía las funciones para wallets de hardware, lo que permite gestionar fondos blindados de Zcash con la seguridad adicional de un dispositivo Ledger. Al llevar estas capacidades a una wallet multicadena, Cake Wallet acerca las últimas mejoras de Zcash a un público más amplio.

---

[![](https://substackcdn.com/image/fetch/$s_!ruTy!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F803e2d8e-71c1-4ac5-a66b-6166dfe8ff86_4800x1920.jpeg)](https://substackcdn.com/image/fetch/$s_!ruTy!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F803e2d8e-71c1-4ac5-a66b-6166dfe8ff86_4800x1920.jpeg)

El 3 de noviembre, Arya (ZF), desarrollador de Zcash, presentó dos borradores de Zcash Improvement Proposals (ZIPs) que exploran nuevas posibilidades para la comunicación privada y la gobernanza comunitaria.

* **[Private Wallet Messaging](https://github.com/zcash/zips/pull/1435):** Propone una comunicación cifrada de wallet a wallet mediante claves Orchard y redes de anonimato, para que los usuarios intercambien mensajes, solicitudes de pago e información relacionada con transacciones sin depender de canales de comunicación públicos.
* **[Lock-Weighted Coinholder Voting:](https://github.com/zcash/zips/pull/1433)** Introduce un modelo de votación en el que la influencia depende tanto de la cantidad de ZEC que se posee como del tiempo durante el cual los participantes comprometen sus fondos. La propuesta busca desincentivar la manipulación de votos a corto plazo, aunque plantea dudas sobre la privacidad y la influencia de los grandes tenedores.

Ambas propuestas se encuentran en una etapa temprana de desarrollo y están abiertas al debate comunitario, sin un calendario de implementación definido.

---

[![](https://substackcdn.com/image/fetch/$s_!ZKnu!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F810ad5b3-764f-46be-9b9a-9acf0b809f3d_4800x1920.jpeg)](https://substackcdn.com/image/fetch/$s_!ZKnu!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F810ad5b3-764f-46be-9b9a-9acf0b809f3d_4800x1920.jpeg)

El debate sobre el futuro de Zcash Community Grants (ZCG) entra en una nueva fase mientras la comunidad se prepara para evaluar las propuestas que compiten por su parte del Development Fund. Tras el plazo de presentación del 8 de noviembre, el proceso pasa ahora a la consulta pública, con la publicación de las preguntas de encuesta propuestas prevista para el 9 de noviembre.

Coordinado por **Project Tachyon, Shielded Labs, Valar Group, Zcash Foundation y ZODL**, el periodo de consulta se extiende hasta el 15 de noviembre y le seguirán las encuestas de tenedores de monedas y del panel comunitario del **16 al 30 de noviembre**. Los resultados ayudarán a determinar si alguna propuesta ha logrado el apoyo suficiente para seguir adelante. Si surge un amplio consenso, desarrolladores y mineros podrían coordinar una actualización de red posterior, **NU7.1**, para implementar los cambios.

---

[![](https://substackcdn.com/image/fetch/$s_!H4a1!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2cf82d61-93cf-4f50-8734-19183f2182eb_4800x1920.jpeg)](https://substackcdn.com/image/fetch/$s_!H4a1!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2cf82d61-93cf-4f50-8734-19183f2182eb_4800x1920.jpeg)

Las iniciativas de la comunidad de Zcash están llevando educación y oportunidades de desarrollo centradas en la privacidad a más participantes en África. Del 9 al 14 de noviembre, **[BlockchainUNN](https://x.com/BlockchainUNN/status/2117665743500132354)** [organiza talleres de Zcash](https://x.com/BlockchainUNN/status/2117665743500132354) y un track de hackathon dedicado en Nigeria, con el respaldo de una propuesta aprobada por ZecHub DAO. La iniciativa busca introducir a los participantes en el desarrollo con Zcash y animarlos a crear aplicaciones con tecnología que preserva la privacidad.

Por su parte, Zcash East Africa organiza un [meetup de desarrolladores el 11 de noviembre](https://x.com/ZcashEastAfrica/status/2120029384752926974) y ha propuesto un programa de desarrollo presencial de cuatro días en Nairobi, que combinará talleres técnicos, sesiones de construcción colaborativa y un demo day comunitario. En conjunto, estas iniciativas reflejan el creciente esfuerzo por conectar a los desarrolladores de la región con las herramientas y oportunidades que necesitan para contribuir al ecosistema de Zcash.

---

[![](https://substackcdn.com/image/fetch/$s_!h_2f!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F145d826e-f612-4604-8a9c-8984c24da84e_4800x1920.jpeg)](https://substackcdn.com/image/fetch/$s_!h_2f!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F145d826e-f612-4604-8a9c-8984c24da84e_4800x1920.jpeg)

#### **[1. A189 — Incorporar FIAB DAO de Terp Network a ZecHub DAO](https://daodao.zone/dao/juno1nktrulhakwm0n3wlyajpwxyg54n39xx4y8hdaqlty7mymf85vweq7m6t0y/proposals/A189)**

* **Solicitante / Organización:** Terp Network — FIAB DAO
* **Estado:** Aprobada / Ejecutada
* **Resultados de la votación:** 14 Sí · 0 No

**Descripción:**

* La propuesta incorpora FIAB DAO de Terp Network como miembro de ZecHub DAO, con el objetivo de operar un validador de Penumbra. La iniciativa amplía la colaboración entre ambas comunidades y apoya la participación en infraestructura blockchain centrada en la privacidad.

---

#### **[2. A188 — Operaciones de Zcash East Africa: noviembre–diciembre de 2026](https://daodao.zone/dao/juno1nktrulhakwm0n3wlyajpwxyg54n39xx4y8hdaqlty7mymf85vweq7m6t0y/proposals/A188)**

* **Solicitante / Organización:** Zcash East Africa
* **Estado:** Aprobada / Ejecutada
* **Resultados de la votación:** 10 Sí · 0 No

**Descripción:**

* La propuesta financia las operaciones de Zcash East Africa durante noviembre y diciembre de 2026, dando continuidad a sus iniciativas regionales de educación, participación comunitaria y adopción. Los fondos están destinados a sostener las actividades de divulgación y a fortalecer la participación en el ecosistema de Zcash.

---

#### **[3. A185 — Zcash × BlockchainUNN: patrocinio del track de hackathon](https://daodao.zone/dao/juno1nktrulhakwm0n3wlyajpwxyg54n39xx4y8hdaqlty7mymf85vweq7m6t0y/proposals/A185)**

* **Solicitante / Organización:** BlockchainUNN
* **Estado:** Aprobada / Ejecutada
* **Resultados de la votación:** 9 Sí · 2 No · 1 Abstención

**Descripción:**

* La propuesta apoya la participación de Zcash en BlockchainUNN Conference 5.0 en Nigeria, que se celebra del 9 al 14 de noviembre de 2026. La iniciativa incluye talleres para desarrolladores y un track de hackathon dedicado, pensados para introducir a los participantes en las tecnologías de Zcash y fomentar el desarrollo de aplicaciones centradas en la privacidad.

---

## **🤝 Mantente conectado**

[X](https://twitter.com/zechub) • [Bluesky](https://bsky.app/profile/zechub.bsky.social) • [Discord](https://discord.gg/zcash) • [Youtube](https://youtube.com/@zechub)
