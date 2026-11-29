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

El script usa rutas relativas: debe ejecutarse desde esta carpeta.

## Apertura de la ontología en Protégé

1. Abrir `ontologia_pokedex.owl` (File → Open).
2. Los datos declaran `owl:imports <http://ejemplo.org/pokedex>`; para ver
   individuos y ontología juntos, abrir también `datos_pokemon.ttl`
   (Protégé lo acepta como Turtle) o colocar ambos archivos en la misma
   carpeta y activar la resolución de import en
   `File → Preferences → New Projects → Resolve imports`.
3. En la vista *DL Query* o con el razonador (HermiT) puede comprobarse que
   `Recuperación`, `Aromaterapia` y `Respiro` quedan clasificados como
   `MovimientoDeCuracion`, y que las 7 clases base son consistentes entre sí
   (disjunción sin violaciones).

## Enlaces de GitHub

Los archivos se publicarán en el repositorio del equipo; los enlaces
correspondientes a cada entregable se añadirán en la entrega de la
asignatura.

## Notas de modelado

- La efectividad de tipos se modela entre clases de `Tipo`
  (`debilContra`, `resistenteContra`), no como atributos de la especie.
- `nombre` y `descripcion` no declaran dominio a propósito: aplican a
  cualquier recurso del dominio y están alineadas con `schema:name` y
  `schema:description`.
- Los enlaces `owl:sameAs` representan la misma **especie** (forma base),
  no ejemplares concretos de otras obras.
