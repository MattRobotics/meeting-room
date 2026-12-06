# MattRobotics Meeting Room · contenitore con microfono

Pagina statica unica (`index.html`): barra del microfono (Web Speech API, it-IT) e, in un riquadro, la Meeting Room
MattRobotics (web app Google Apps Script privata, accesso «Solo io»). Nessun dato, nessuna credenziale, nessun server.

Il testo dettato viene passato alla Meeting Room con `postMessage` verso l'origine Apps Script verificata e messo nel
campo Intervento; l'invio resta manuale. La web app accetta scritture solo dall'accesso diretto o da origini registrate
lato server (`MR_EMBED_ORIGINS`). Se il browser blocca i cookie di terze parti di Google, la pagina indica l'accesso diretto.
