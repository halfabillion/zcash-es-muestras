# El plan de Zcash frente a la computación cuántica: Ironwood, Bonsai y Tachyon

*Artículo educativo · Información al 8 de diciembre de 2026 · No es asesoría financiera*

## En resumen

- **Hoy Zcash no es resistente a la computación cuántica**, ni siquiera con Ironwood. Lo que Ironwood sí hace es crear notas **diseñadas para poder recuperarse** mediante un protocolo futuro.
- **Bonsai** (una firma post-cuántica para direcciones transparentes) y los cambios de **Tachyon** son **propuestas o trabajo en curso**, todavía no activos.
- Sprout ya está retirado, desde Orchard ya no se puede pagar a otras direcciones y un borrador de ZIP propone dejar Sapling en «solo retiro» a partir de NU8. **No hay una fecha límite oficial** para mover tus fondos.

## 1. ¿Cuál es el problema?

La seguridad de Zcash se apoya en la criptografía de curvas elípticas, que a su vez descansa en un problema matemático: calcular un *logaritmo discreto*. Con las computadoras actuales es inviable resolverlo; con una computadora cuántica lo bastante potente (o con otro avance matemático o algorítmico) podría dejar de serlo.

![Diagrama: claves de Zcash hoy frente a un atacante que rompe logaritmos discretos](02-amenaza-clasica-vs-cuantica.png)

Según el [ZIP 2005](https://zips.z.cash/zip-2005), un adversario capaz de calcular logaritmos discretos podría **robar fondos o falsificar notas**, es decir, crear dinero de la nada. Además, los compromisos de nota de Sapling y Orchard no son «vinculantes» frente a un atacante post-cuántico: aunque se cambiara el sistema de pruebas, ese atacante podría fabricar notas que no están en el árbol de compromisos.

Dos aclaraciones para no alarmarse de más:

1. **La amenaza todavía no está confirmada en público.** El 2 de diciembre de 2026, la [Agencia de Seguridad Nacional de EE. UU. (NSA)](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) pidió acelerar de inmediato la transición a la criptografía post-cuántica y mencionó «descubrimientos recientes» de empresas de IA que afectan a algunos sistemas criptográficos en uso, sin nombrar cuáles. Ese mismo día, [Project Tachyon](https://x.com/TachyonZcash/status/2128189434667634772) afirmó que la comunidad de Zcash «no puede aceptar nuevos pools blindados que no sean plausiblemente sólidos frente a la computación post-cuántica», y [Sean Bowe](https://x.com/ebfull/status/2128190621542498480), cofundador de Zcash, lo resumió así (traducción nuestra): «dados los avances recientes, Zcash no puede lanzar nuevos pools blindados que no sean sólidos frente a lo cuántico».
2. **Preparar la transición lleva tiempo**, y por eso el trabajo empezó mucho antes: el ZIP 2005 se creó en marzo de 2025.

## 2. Ironwood: «recuperable» no significa «seguro frente a lo cuántico»

El 28 de julio de 2026, en el bloque 3 428 143, se activó la actualización **NU6.3**, que creó el pool **Ironwood**. Su motivo inmediato fue responder a la vulnerabilidad de solidez descubierta en Orchard a finales de mayo y hacer verificable la oferta circulante. Además, Ironwood incorpora el [ZIP 2005](https://zips.z.cash/zip-2005) (estado: *Final*), que hace que sus notas sean **recuperables frente a lo cuántico**.

¿Cómo funciona, en pocas palabras? En Ironwood, la aleatoriedad del compromiso de cada nota se deriva **de todo el contenido de la nota** (destinatario, valor, etc.). Así, un futuro *protocolo de recuperación* podría demostrar que una nota recuperada es auténtica y no inventada ([The Ironwood Book](https://zcash.github.io/ironwood/concepts/quantum-recoverability.html)).

Lo que **sí** logra:

- Si algún día hubiera que desactivar los protocolos actuales, los fondos en notas de Ironwood tendrían un camino para **recuperarse** en un protocolo futuro.
- No obliga a regenerar tus claves ni tus direcciones actuales (salvo en algunos casos de multifirma).

Lo que **no** logra (y conviene decirlo con claridad):

- No hace que los gastos actuales sean post-cuánticos.
- **El protocolo de recuperación aún no existe**: el ZIP solo lo describe a grandes rasgos.
- Los fondos que sigan en Sprout, Sapling u Orchard **no serían recuperables**: según el ZIP, quedarían inaccesibles cuando se desactiven esos protocolos.

## 3. El retiro gradual de los pools antiguos

Esta es la parte de «limpieza» del plan: reducir la superficie de ataque y llevar los fondos hacia donde sean recuperables.

![Cronología de hitos: lo ya activado y lo propuesto](01-cronologia-zcash-cuantica.png)

- **Orchard:** desde NU6.3 no puede entrar valor nuevo en el pool. Se puede seguir gastando desde él, incluso cruzando el «torniquete» (*turnstile*) hacia Ironwood, pero cada acción de Orchard debe enviar su salida al mismo receptor que la nota gastada, así que **ya no sirve para pagar a otra persona** ([ZIP 258](https://zips.z.cash/zip-0258), [ZIP 2006](https://zips.z.cash/zip-2006)). El [ZIP 318](https://zips.z.cash/zip-0318) orienta a las billeteras para migrar a Ironwood cuidando la privacidad.
- **Sprout:** con **NU7** (bloque 3 543 405, 6 de noviembre de 2026) se prohibieron las transacciones v4, la única forma de mover fondos de Sprout. Quedan unos 12 224 ZEC **inmovilizados, pero no quemados**. El [ZIP 2003](https://zips.z.cash/zip-2003) deja abierta la posibilidad de un mecanismo futuro, aunque advierte que podría no llegar nunca. Sean Bowe propuso un protocolo de recuperación, pero al activarse NU7 no había ninguno aprobado.
- **Sapling:** un [borrador de ZIP](https://github.com/zcash/zips/pull/1415) incorporado al repositorio de ZIPs el 1 de diciembre propone que, **a partir de NU8**, no pueda entrar valor nuevo en Sapling y solo se pueda retirar. **No está activado** y NU8 aún no tiene fecha. El ZIP 2005 no hizo recuperable a Sapling para limitar la complejidad del protocolo; sus fondos pueden migrarse a Ironwood.
- **Congelar lo «no cuántico»:** en el foro (abril de 2026), el desarrollador ValarDragon planteó que habría que **congelar los pools que no sean sólidos frente a lo cuántico** antes de que existan computadoras cuánticas relevantes. Es una postura individual, no una decisión del protocolo.

![Estado actual de cada grupo de fondos](03-estado-de-cada-pool.png)

Como referencia, el sitio no oficial [zec.guide](https://zec.guide/is-zcash-quantum-safe) registraba el 3 de diciembre (bloque 3 638 111) unos 4,28 millones de ZEC en Ironwood, 313 000 en Orchard, 256 000 en Sapling, 12 000 en Sprout y 12,1 millones en direcciones transparentes. Son cifras de un tercero y solo orientativas.

## 4. Bonsai: firmas post-cuánticas para las direcciones transparentes

Las direcciones **transparentes** usan firmas ECDSA, y la clave pública queda expuesta en la cadena cuando se gasta desde ellas. Ahí entra **Bonsai**, una firma **basada en funciones hash** que Zakura (el nodo completo mantenido por Project Tachyon y Valar Group) presentó el 3 de diciembre, con el objetivo declarado de «llevarla a Zcash en cuestión de semanas».

Datos verificables del [repositorio](https://github.com/valargroup/bonsai) y del [borrador de ZIP](https://github.com/zcash/zips/pull/1520):

- Sigue la estructura del estándar SLH-DSA (FIPS 205), con claves públicas de **40 bytes** y firmas de **7 812 bytes**: mucho más grandes que las actuales.
- Busca que una **billetera de hardware** pueda firmar en segundos, y contempla un perfil de firmante normal y otro de alto volumen para exchanges y pools de minería.
- Lo acompaña un borrador de [«protocolo transparente post-cuántico»](https://github.com/zcash/zips/pull/1518), previsto para **NU8**, que permitiría guardar fondos en salidas post-cuánticas.

Lo que falta: el README de Bonsai indica que parte del diseño **requiere revisión**; el borrador de ZIP aclara que **no ha tenido una revisión de seguridad independiente**, y el borrador del protocolo transparente dice que su despliegue depende de esa revisión. No hay altura de activación. En paralelo, otro borrador, [«Amber»](https://github.com/zcash/zips/pull/1508), propone cómo recuperar fondos transparentes cuyas claves nunca se revelaron en la cadena si algún día se rompe ECDSA; también es solo un borrador.

## 5. Tachyon y Epoch: los pools del futuro

**Tachyon** es un proyecto de escalabilidad para los pagos blindados. El 2 de diciembre, su equipo anunció que un componente interno de su sistema de pruebas (el esquema de compromiso polinómico, PCS), basado en curvas elípticas, **tendrá que sustituirse por un esquema basado en hash**, algo para lo que Tachyon fue diseñado. También dijo que ayudará a reforzar Ironwood y el pool transparente. Todavía no hay un pool Tachyon activo ni una fecha de activación.

**Epoch**, de Shielded Labs, es otra línea de trabajo: un pool blindado post-cuántico. Su primera actualización técnica (25 de noviembre) compara un STARK basado en hash con un SNARK basado en retículos; el equipo prevé elegir entre ambos a finales de enero de 2027 y, según su anuncio del 1 de octubre, apunta a una implementación lista para producción a finales de 2027, que podría servir de base para una futura actualización de Zcash. Es investigación, no un producto terminado.

## 6. ¿Qué significa esto para ti?

- **Nada de esto es una alerta de robo en curso;** es preparación.
- **En Ironwood**, tus fondos ya tienen el formato recuperable, pero no están a salvo de un atacante cuántico hasta que exista y se active un protocolo de recuperación.
- **En Orchard o Sapling**, tus fondos no son recuperables. No hay una fecha límite oficial, pero el ZIP 2005 recomienda que las billeteras muevan todos los fondos que controlan a notas de Ironwood «tan pronto como sea prácticamente posible».
- **En direcciones transparentes**, la exposición es mayor si ya gastaste desde ellas, porque la clave pública queda en la cadena. Las soluciones post-cuánticas son, por ahora, borradores.
- **En Sprout**, hoy no se pueden gastar los fondos. Conserva tu respaldo y sigue la discusión de la comunidad; no des por hecho que se perdieron, pero tampoco que habrá una solución.
- **Mover fondos entre pools tiene un costo de privacidad:** cruzar de un pool a otro revela el monto (ZIP 318). Por eso las billeteras ofrecen migraciones escalonadas.

## 7. Recomendaciones prácticas

- [ ] **Actualiza tu billetera** a una versión compatible con NU6.3/NU7 e Ironwood, y revisa en ella cuánto tienes en cada pool.
- [ ] **Migra de Orchard a Ironwood** con el flujo de tu billetera. Si te ofrece migrar cuidando la privacidad (en lotes y de forma escalonada en el tiempo), considera esa opción en lugar de mover todo de golpe.
- [ ] **Valora mover de Sapling a Ironwood** si quieres que ese saldo sea recuperable. Es una decisión personal: no hay una urgencia oficial.
- [ ] **Si guardas ZEC a largo plazo, evita dejarlos en direcciones transparentes** y no reutilices direcciones transparentes.
- [ ] **Respalda tu frase semilla** y guárdala sin conexión. Con la derivación jerárquica de ZIP 32, la clave de recuperación se puede volver a derivar de la frase semilla, así que ese respaldo es lo esencial. Si usas una billetera de hardware o multifirma (FROST), sigue las indicaciones de tu proveedor.
- [ ] **No uses Bonsai ni otros esquemas nuevos para proteger fondos reales** hasta que estén revisados y activados en la red.
- [ ] **Desconfía de las «migraciones cuánticas» de terceros:** ninguna billetera legítima te pedirá tu frase semilla ni que envíes fondos a una dirección «segura» que alguien te pase por mensaje.
- [ ] **Sigue las fuentes oficiales** (z.cash, el foro de la comunidad y los ZIPs) antes de actuar ante cualquier rumor.

## 8. ¿Por qué Zcash ya está trabajando en esto?

Porque en criptografía conviene migrar **antes** de que exista el problema. El ZIP 2005 nació en 2025, la comunidad lo discutió en sesiones abiertas de ingeniería y hoy hay equipos distintos trabajando en capas distintas: Ironwood (recuperación de notas), Bonsai y los borradores transparentes (firmas), y Tachyon y Epoch (pools futuros).

La clave está en distinguir lo que ya está **activo**, lo que está en **borrador** y lo que sigue en **investigación**: es la mejor defensa contra los titulares alarmistas… o demasiado optimistas.

## Fuentes

- [ZIP 2005: Ironwood Quantum Recoverability](https://zips.z.cash/zip-2005)
- [ZIP 258: NU6.3](https://zips.z.cash/zip-0258) · [ZIP 2006: restricciones de Orchard](https://zips.z.cash/zip-2006) · [ZIP 318: migración de Orchard a Ironwood](https://zips.z.cash/zip-0318)
- [Zcash NU6.3 (z.cash)](https://z.cash/upgrade/nu6-3/) · [The Ironwood Book: Quantum Recoverability](https://zcash.github.io/ironwood/concepts/quantum-recoverability.html)
- [ZIP 259: NU7](https://zips.z.cash/zip-0259) · [ZIP 2003: prohibición de transacciones v4](https://zips.z.cash/zip-2003) · [CoinDesk sobre NU7](https://www.coindesk.com/tech/2026/11/06/zcash-s-landmark-nu7-upgrade-goes-live-speeding-up-private-payments) · [Sean Bowe: Disabling Sprout the Right Way](https://seanbowe.com/blog/disabling-sprout-the-right-way/)
- [Borrador: Sapling solo retiro (PR #1415)](https://github.com/zcash/zips/pull/1415) · [Foro: Sapling withdraw-only](https://forum.zcashcommunity.com/t/sapling-withdraw-only-discussion-kickoff/55223)
- [Bonsai (repositorio)](https://github.com/valargroup/bonsai) · [Borrador de Bonsai (PR #1520)](https://github.com/zcash/zips/pull/1520) · [Borrador del protocolo transparente post-cuántico (PR #1518)](https://github.com/zcash/zips/pull/1518) · [Borrador Amber (PR #1508)](https://github.com/zcash/zips/pull/1508)
- [NSA, 2 dic 2026: transición inmediata a la criptografía post-cuántica](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- [Project Tachyon, 2 dic 2026](https://x.com/TachyonZcash/status/2128189434667634772) · [Sean Bowe en X, 2 dic 2026](https://x.com/ebfull/status/2128190621542498480)
- [Shielded Labs: Epoch](https://shieldedlabs.net/epoch-future-proof-cryptography-for-zcash/) · [Epoch: actualización técnica](https://shieldedlabs.net/epoch-post-quantum-shielded-pool/)
- [zec.guide: ¿Es Zcash seguro frente a lo cuántico?](https://zec.guide/is-zcash-quantum-safe) (sitio no oficial)

*Imágenes: diagramas originales, sin logotipos de terceros.*
