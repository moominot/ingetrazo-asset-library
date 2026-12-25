# Notes tècniques

Coses descobertes que no es dedueixen del codi. Són del moment en què es van apuntar (novembre de 2026): comproveu-les abans de fiar-vos-en. Les dels .skp i els components dinàmics són al repositori `ingetrazo-skp-dc-import`.

## Paranys que ja han costat caigudes

- No esborreu un `QLineEdit` mentre encara atén la tecla de retorn (`takeRow` + `deleteLater`, i apliqueu en diferit). Només petava amb l'IngeTrazo empaquetat, no des del codi font.
- Un .skp pot donar capes que no són text: filtreu-les, o el tauler de capes d'IngeTrazo peta mentre es pinta.
- `ExtensionApp.add_panel(name=…)` torna el tauler que **ja existeix**: canvieu-ne el contingut (`dock.setWidget`), no l'esborreu.
- Proves dins el programa: `QSettings.setDefaultFormat` i el nom d'organització afecten tot el procés; restaureu-los. Redirigir `APPDATA` **no** aïlla `QSettings` a Windows.

## Idea no començada: el *stand-in* al nucli

Ara és a l'extensió (`asset_manager/stand_in.py`): `ext["render_studio"]["hide_in_render"]`, la pintura anterior guardada i `group.material` translúcid.

1. Que `ReplaceComponentCommand.do()` restauri la pintura d'un *stand-in* en canviar-ne la definició (unes 5 línies).
2. Més net: un camp del nucli a `Group`, desat al `.igz`: la vista el dibuixa translúcid, substituir-lo el neteja i el **render intern d'IngeTrazo** també l'omet.

Mentrestant, «Substitueix-los tots…» de la Library desmarca abans de substituir.

## Models grans i congelacions

- Amb uns 600 000 cares hi ha uns 12 milions d'objectes de Python: una recollida de memòria completa (`gc.collect(2)`) tarda uns 8,5 s. `gc.freeze()` després de carregar el document la deixa en 1 ms. És candidat a PR al nucli; `tools/gc_tune/gc_tune.py`, al repositori `ingetrazo-skp-dc-import`, és l'extensió provisional.
- Altres causes trobades: triangular tota la selecció en Python a cada canvi (Dispersa), miniatures que aplanaven les còpies (corregit a la Library 0.3.1) i el desat automàtic (uns 12 s amb aquell model).
- A Render Studio, per sobre de 150 000 cares desplegades s'exporta amb jerarquia instanciada (si no, la vista prèvia no acaba mai).
- **No feu mai proves pesades dins la sessió oberta de l'usuari** sense demanar-ho: dues proves van congelar el programa uns minuts i van deixar 14 GB ocupats.
