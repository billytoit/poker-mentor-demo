# Arte del juego

Copia aquí las imágenes con estos nombres exactos (formato .webp). Si falta alguna,
el juego muestra un fondo provisional, así que se pueden ir agregando de a una.

| Archivo | Qué es | Formato |
| --- | --- | --- |
| `exterior.webp` | Fachada del club de noche (pantalla de entrada) | vertical 9:16 |
| `lobby.webp` | El salón visto desde el balcón, con las tres mesas abajo | horizontal muy ancho, 3:1 |
| `table-1.webp` | Fondo de la Mesa del Salón | vertical 9:16 |
| `table-2.webp` | Fondo de la Mesa del Bar | vertical 9:16 |
| `table-3.webp` | Fondo de la Mesa Privada | vertical 9:16 |
| `rivals/{id}-{pose}.webp` | Retrato de cada rival en cada pose | vertical 3:4 |

Rivales (`id`): `lalo`, `viktor`, `carmelo`, `tito`.
Poses: `neutral`, `thinking`, `bluff`, `strong`, `fold`. Ejemplo: `rivals/tito-bluff.webp`.

En `lobby.webp`, las mesas deben quedar en estas posiciones (de izquierda a derecha y de
arriba a abajo, en % del ancho y del alto): Mesa del Salón 20% / 64%, Mesa del Bar 50% / 74%,
Mesa Privada 80% / 62%. Si quedan en otro lugar, se ajusta en `src/tables.ts`.
