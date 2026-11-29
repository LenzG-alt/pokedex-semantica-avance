# Avance 1 — Ontología y datos RDF del dominio Pokémon

**Web Semántica y Ontologías · Proyecto final**
Continuación directa de la propuesta de la semana 13 (espacio de nombres
`http://ejemplo.org/pokedex#`).

## Contenido del repositorio

| Archivo | Formato | Entregable del enunciado |
|---|---|---|
| `ontologia_pokedex.owl` | RDF/XML (Protégé) | **Actividad 1** — Ontología: 8 clases, 10 propiedades de objeto, 9 de datos, clases disjuntas, clase definida `MovimientoDeCuracion`, `evolucionaA` transitiva, `idNacional` y `anioLanzamiento` funcionales. |
| `datos_pokemon.ttl` | Turtle | **Actividades 2 y 3** — 58 recursos / 354 triples: 15 especies, 11 tipos, 16 movimientos, 10 habilidades, 2 regiones, 2 generaciones, 1 entrenadora. |
| `prueba_rdflib.py` | Python | **Actividad 4** — Carga, recorrido del grafo, 3 consultas SPARQL, razonamiento OWL RL y verificación de la alineación. |
| `alineamiento_pokemon.ttl` | Turtle | **Actividad 5** — 4 `owl:equivalentProperty` (schema.org), 2 `rdfs:subClassOf` deliberados, 5 `owl:sameAs` (DBpedia + PokeAPI), cada axioma justificado en comentarios. |
| `Avance1_Ontologia_RDF_Pokemon.pdf` | PDF | Documento breve: descripción de la ontología, explicación de clases/propiedades/individuos, prueba con RDFLib y justificación de las correspondencias, con capturas. |
| `capturas/` | PNG | Capturas de la salida real de `prueba_rdflib.py` y de la jerarquía de clases (incluidas en el PDF). |

## Requisitos

```bash
pip install rdflib owlrl
```

## Ejecución de la prueba

```bash
python3 prueba_rdflib.py
```
