Ogni figura è rappresentata da un gruppo di immagini che si muovono indipendentemente l'una dall'altra; questi movimenti sono definiti nel file **move.js**, così strutturato:

	movements = {
		"steps" 	: 60, // Duration in frames
		"interval" 	: 100, // Time interval between frames (e.g. animation speed)
		"images" 	:
			[
				{ // Image n.1 (imgnum=1); // Each image is split into many "areas", each one indepdendently moved
					"id" : 	"selva_oscura",
					"canto":    "01", // Location in Divina commedia; two digits number in txt format.
					"cantica":  "01",
					"verso":    "01",
					"text": "",
					"areas" : [  // Areas composing the image
						{ /* area 1 */},
						{ /* area 2 */},
						{ /* area 3 */},
					] // End of areas of this image
				},
				{ /* Image n.2 */ },
				{ /* Image n.3 */ },
				{ /* Image n.4 */ },
			] // End of images
	} // End of whole object

### Ordine di visualizzazione
L'ordine di visualizzazione è (al momento, v.1.0.1) quello di comparizione nel file, ma il file è predisposto con la variabile **layerOrder** in modo da poter in futuro definire il layer di ogni immagine. L'ordine di visualizzazione determina ovviamente quali immagini vengono coperte da altre.

Attualmente (v.1.0.1) l'unico tipo di movimento implementato è rettilineo a velocità costante: è possibile definire solo punto di partenza, velocità di spostamento e durata dello spostamento.

### Spostamento
Il file però è predisposto con la variabile **images[x].areas[y].move.type** , che definisce se il movimento deve essere lineare o segmentato, e con la variabile  variabile **images[x].areas[y].move.points[]** , che definisce i punti della traiettoria da seguire.

### Salvataggio gif animata

L'esportazione in formato gif è possibile solo su server, perchè in locale la canvas risulta "tainted", cioè "modificata all'insaputa dell'utente" e quindi potenzialmente dannosa.

-------------

Esempio di file:

	movements = {
		"steps" 	: 60, // Duration in frames
		"interval" 	: 100, // Time interval between frames (e.g. animation speed)
		"images" 	:
			[
				{ // Image n.1 (imgnum=1); // Each image is split into many "areas", each one indepdendently moved
					"id" : 		"selva_oscura",
					"canto":    "01", // Location in Divina commedia; two digits number in txt format.
					"cantica":  "01",
					"verso":    "01",
					"text": "",
					"areas" : [  // Areas composing the image
						{
							"id" : 		"buio",
							"name" : 	"buio",
							"class" : 	"buio",
							"src" : 	"buiod.png", // filename
							"layerOrder" : 0, // 0 = background
							"move" : {
								"type" : "simple", // ="path" if  multiple points (to be implemented)
								"points" : [], // empty if type is "simple"
								"xstart" : 0, // Start position
								"ystart" : 0,
								"xinc" : -0.6, // Speed and direction of movement
								"yinc" : 0
							}
						},
						{ /* area */},
						{ /* area */},
						{ /* area */},
					] // End of areas of this image
				},

				{ },
				{ },
				{ },
			] // End of images
	} // End of whole object


