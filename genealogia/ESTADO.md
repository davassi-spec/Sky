# Estado de la investigación (actualizado 2026-12-09)

**Punto de retoma:** fase 2 importada en `fase2/`. Ningún original nuevo leído.

## Verificación de integridad (hecha)
- CSV: 3.969 posiciones Sosa, 0 duplicados, 0 referencias a Sosa inexistentes. Generaciones 1–16.
- 26 posiciones anotadas con referencias Tudurí (Llufriu f. 7v/17v, Canet f. 51, Albertí f. 5), todas **categoría C** (genealogía ajena, original pendiente).
- Cola: 1.668 entradas (P1: 12, P2: 6, P3: 156, P4: 1.494).

## Bloqueos
- Proxy del entorno bloquea (403) arxiudigital.maioricasacra.org, arxiuregnemallorca.com, gw.geneanet.org, pares.cultura.gob.es, familysearch.org, ats.datalib.es, ibdigital.uib.es, gallica.bnf.fr. No es ausencia de documentos.
- Sin Chrome ni sesiones iniciadas en este contenedor.

## Siguiente paso
1. Permitir dominios en el entorno (o ejecutar desde el ordenador con Chrome).
2. Cotejar P1 (Sintes 1580/1598, Llufriu f. 7v/17v, Rosselló 1502) en origen.
3. Ver `documentos_presenciales_o_por_solicitar.csv`.

## Actualización 2026-12-10 (fase 3, en curso)
Red abierta para: Archivo Diocesano de Mallorca (200), Archivo del Reino (200), IBDigital (200), Dialnet (200), PARES/FamilySearch (302), ATS (429), Geneanet (403 anti-bot).
Hecho: leídos el estudio de Barceló sobre los protocolos de Aulí y la edición del Capbreu de Danús (originales descargados en `documentos/`). Resultados en `hallazgos_fase3.csv`.
- Margarita Sintes/Cintes y nieto Michel (1552 y 1553) confirmados en edición publicada (B); sin vínculo con Bernat Sintes (D). Comparten fincas (Torra Petxina, Linarix) con mn. Joanot Cintes, donzell.
- Llufriu en Pollença antes de 1558: Joan (1484), Bartomeu «del Madraba» (A-166 f. 93, 1523), Francesc «Matabous» (A-168 f. 89v, 1532). Folios nuevos a pedir. No demuestran parentesco (E/D).
- Buscador del Archivo Diocesano de Mallorca (matrimonios.php) NO consultado: la consulta fue interrumpida por el usuario; pendiente (hacerla desde Chrome).
- «Verídich manifest…» y «Marc Olives Totxó»: sin resultados en buscador web. Pendiente Torre-saura (ATS responde 429).

## Actualización 2026-12-10 (Torre-saura y PARES)
- **Torre-saura (ats.datalib.es):** responde 429 (nginx limita las peticiones desde esta IP) en `/`, `/index.php/curniola`. Un solo reintento tras unos minutos dio lo mismo. Sin acceso; no es ausencia de documentos. Pendiente: probar desde Chrome o más tarde.
- **PARES (búsqueda GET `.../catalogo/find?texto=`):** consultas «Rosselló Mallorca 1528», «Rosselló privilegio», «Rosselló Mallorca privilegio caballería», «Rosselló 1327 Mallorca». Sin ficha del privilegio de 1528 ni del antepasado de 1327. Único resultado cercano descartado: ACA, GENERALITAT, Serie V, 260, 19 (privilegio de 1519 a la familia Oms; no es Rosselló). Los filtros de fecha de la URL no funcionaron. Los privilegios de Cancillería suelen estar descritos por serie/registro, no por beneficiario. Pendiente: buscar por registro (Cancillería, Registros) y por «Rossello» sin tilde, desde Chrome.
- **Verídich manifest / Marc Olives Totxó:** sigue sin aparecer en abierto.
