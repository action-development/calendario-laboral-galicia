# Calendario laboral de Galicia 2027: los 313 concellos en CSV, JSON e iCal

Los festivos de 2027 de cada concello de Galicia (12 comunes y dos locales) y los diez domingos y festivos en que puede abrir el comercio.

**Para verlo en pantalla, imprimirlo en PDF con el nombre de tu empresa o pasarlo al móvil: [actiondev.es/galicia/calendario-laboral](https://actiondev.es/galicia/calendario-laboral).**

## Archivos

| Archivo | Qué es |
|:--|:--|
| [`2027/festivos-locales-galicia-2027.csv`](2027/festivos-locales-galicia-2027.csv) | Una fila por concello: código INE, sus dos festivos locales con el nombre y los días de apertura del comercio |
| [`2027/calendario-laboral-galicia-2027.json`](2027/calendario-laboral-galicia-2027.json) | Lo mismo, más los 12 festivos comunes |
| [`2027/ics/`](2027/ics) | 313 calendarios, uno por concello, para Google Calendar, Apple Calendar u Outlook |

## Para ponerlo en una web

Los festivos de cualquier concello, con los días en que puede abrir el comercio, en una línea de HTML. Sin cookies ni scripts:

```html
<iframe src="https://actiondev.es/galicia/calendario-laboral/vigo.html" title="Festivos de Vigo" width="100%" height="700" style="border:0" loading="lazy"></iframe>
```

Cambia `vigo` por otro concello (`a-coruna`, `redondela`…): es el nombre de su archivo en [`2027/ics/`](2027/ics). El buscador de [la página](https://actiondev.es/galicia/calendario-laboral) te da la línea ya hecha.

## Festivos locales de las ciudades

| Concello | Primer festivo local | Segundo festivo local |
|:--|:--|:--|
| [Vigo](2027/ics/vigo.ics) | lunes 29 de marzo (Traslado de la Reconquista) | lunes 16 de agosto (San Roque) |
| [A Coruña](2027/ics/a-coruna.ics) | martes 9 de febrero (Martes de Carnaval) | jueves 24 de junio (San Juan) |
| [Ourense](2027/ics/ourense.ics) | martes 9 de febrero (Martes de Carnaval) | jueves 11 de noviembre (San Martín) |
| [Santiago de Compostela](2027/ics/santiago-de-compostela.ics) | jueves 6 de mayo (Día de la Ascensión) | lunes 16 de agosto (San Roque) |
| [Lugo](2027/ics/lugo.ics) | martes 9 de febrero (Martes de Carnaval) | martes 5 de octubre (San Froilán) |
| [Pontevedra](2027/ics/pontevedra.ics) | miércoles 10 de febrero (Miércoles de Ceniza) | lunes 29 de marzo (San Cibrán) |
| [Ferrol](2027/ics/ferrol.ics) | jueves 7 de enero (San Xiao) | lunes 29 de marzo (Nuestra Señora de Chamorro) |

La fecha que más concellos eligen es el martes de Carnaval, 9 de febrero: 153 de 313.

## Festivos de toda Galicia

1 y 6 de enero, 19 de marzo (San José), 25 y 26 de marzo (Jueves y Viernes Santo), 1 de mayo, 17 de mayo (Letras Gallegas), 12 de octubre, 1 de noviembre y 6, 8 y 25 de diciembre.

## Domingos y festivos en que puede abrir el comercio

3 y 10 de enero, 25 de marzo, 27 de junio, 31 de octubre, 28 de noviembre y 5, 12, 19 y 26 de diciembre.

Cuatro concellos han cambiado alguno: Curtis abre el 26 de marzo en vez del 27 de junio; Ferrol, el 7 de enero en vez del 10; Lalín, el 20 de septiembre en vez del 27 de junio; y Sanxenxo, el 1 y el 16 de agosto en vez del 10 de enero y el 28 de noviembre. En los archivos ya está hecho el cambio.

## Fuentes y licencia

- Festivos comunes: [Decreto 68/2026](https://www.xunta.gal/dog/Publicados/2026/20260702/AnuncioG0767-250626-0001_es.html).
- Festivos locales: [resolución de 15 de octubre de 2026](https://www.xunta.gal/dog/Publicados/2026/20261026/AnuncioG0767-161026-0001_es.html), con su [corrección del 9 de diciembre](https://www.xunta.gal/dog/Publicados/2026/20261209/AnuncioG0767-021226-0002_es.html), que cambió un festivo en Cabanas, Cangas y Mañón.
- Apertura del comercio: [orden de 10 de septiembre de 2026](https://www.xunta.gal/dog/Publicados/2026/20260923/AnuncioG0767-110926-0004_es.html) y [resolución de 20 de noviembre](https://www.xunta.gal/dog/Publicados/2026/20261201/AnuncioG0767-231126-0001_es.html), con los cambios de los cuatro concellos.
- Cotejado con [Abert@s](https://abertos.xunta.gal/es/catalogo/economia-empresa-emprego/-/dataset/0699/calendario-laboral-2027), el portal de datos abiertos de la Xunta de Galicia.

Se puede reutilizar con licencia [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.es), la misma de los datos de la Xunta, citando la fuente y a Action Development. La Xunta no participa en este trabajo. Si una fecha es importante para ti, compruébala en el Diario Oficial de Galicia.

**Cómo citar:** Action Development, «Calendario laboral y comercial de Galicia 2027, concello a concello», https://actiondev.es/galicia/calendario-laboral (DOI [10.5281/zenodo.25778448](https://doi.org/10.5281/zenodo.25778448))

---

Lo publica [Action Development](https://actiondev.es), estudio de [desarrollo de aplicaciones](https://actiondev.es/desarrollo-de-aplicaciones-vigo), webs y software a medida, en Vigo.
