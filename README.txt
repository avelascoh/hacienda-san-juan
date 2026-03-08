# Hacienda San Juan — Beta v7

## Fixes de interacción
- Los dropdowns ya no disparan selección/zoom.
- El mapa solo hace zoom/centrado si haces clic en el TÍTULO del potrero.

## Nuevo: Rebaños
- Crea/edita/elimina rebaños (cantidad, especie, grupo etario, nota).
- Asigna un rebaño a un potrero.
- Mueve un rebaño de un potrero a otro.
- Ocupación/consumo se calculan usando la cantidad del rebaño asignado.

## Abrir
1) `python -m http.server 8000`
2) http://localhost:8000


## v7-mapupdate
- Mapa actualizado desde Hacienda San Juan9.kmz (doc.kml)
- Zonas: 2 | Potreros: 60
- Colindancias recalculadas (tolerancia 5e-06).


## v7.1 (modelo pastoreo)
- Potreros: pasto dropdown (Brachiaria/Guinea/Natural/Humidicola), producción por ciclo=1000, utilización=0.75, recuperación lluvia=21, sequía=40.
- Rebaños: agrega peso vivo, consumo %PV y objetivo.
- Estado: consumo y recuperación ahora dependen del rebaño (peso+%PV) y forraje disponible por ciclo.
- Historial básico de entradas/salidas por potrero.
