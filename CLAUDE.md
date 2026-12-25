# Render Studio Library (Biblioteca) per a IngeTrazo

Una extensió d'IngeTrazo: `asset_manager/` (**Render Studio Library**; en català, «Biblioteca de Render Studio»). Render Studio és a `moominot/ingetrazo-render-studio`. Fins a la 0.10.0 la Biblioteca era a `moominot/ingetrazo-skp-dc-import`, que ara només guarda les extensions retirades `dc_tools` i `skp_dc_import`.

## Com treballar amb l'usuari

- Escriu en **català**; respon sempre en català.
- Sovint no és davant l'ordinador: **ensenya captures** del que fas i digues si són de dins o de fora del programa.
- Digues clarament què **no** has comprovat.
- **No treguis botons ni funcions sense consultar-ho.**
- Commit, push, versions i *pull requests* cap a altres repositoris: només quan ho demani (en una sessió al núvol, la feina va a la branca de la sessió).
- El repositori és **públic**: cap dada personal, nom de client, camí de l'ordinador ni model real de l'usuari.

## Abans de tocar res

1. Llegeix la **guia d'estil**: [docs/estil/GUIA.md](docs/estil/GUIA.md) (obligatòria per a qualsevol canvi d'interfície; no autoritza a redissenyar res que no s'hagi demanat).
2. Llegeix [docs/estat/PENDENT.md](docs/estat/PENDENT.md) i [docs/dev/NUVOL.md](docs/dev/NUVOL.md) (proves, captures i publicació).

## Proves

```bash
bash tools/run_offline_tests.sh <carpeta amb el codi d'IngeTrazo>
```

## Notes

- `skp_dc_import` surt al codi com a clau de dades (`group.ext["skp_dc_import"]`): és el format dels components dinàmics i no s'ha de canviar de nom.
- [docs/estat/NOTES-TECNIQUES.md](docs/estat/NOTES-TECNIQUES.md): caigudes, models grans i la idea del *stand-in* al nucli.
