# Zeichenstil

> ** AIGUW – Dein Stil, dein Bildmodell (HSLU)**


**Name:** Zoia Stronchynska  
**Modul:** AIGUW · HSLU · HS26  
**Modell-Typ:** LoRA auf FLUX1_Turbo und Zoya_Z_Image_Turbo 


[![Titelbild](outputs/Best/Pilatus_Image_to_Image_LORA/Best_Result.png)](outputs/Best/Pilatus_Image_to_Image_LORA/Best_Result.png)

---

## 1. Idee & Kontext

Die Idee dieses Projekts war es, ein KI-Modell darauf zu trainieren, in einem bestimmten künstlerischen Stil zu malen. Das Ziel war, dass das Modell diesen Stil nicht nur auf frei erfundene Motive anwendet, sondern auch konkrete, real existierende Orte in der Schweiz erkennbar darstellen kann, zum Beispiel den Pilatus in Luzern oder Grindelwald. Dazu kombiniere ich das trainierte Modell mit Referenzfotos, damit Komposition und Proportionen des echten Ortes erhalten bleiben und nur die Darstellung im erlernten Stil erfolgt. So entsteht eine Verbindung aus einem eigenen Malstil und realen Schweizer Landschaften.


---

## 2. Dataset

Dafür habe ich einen Datensatz mit Werken verschiedener Künstler zusammengestellt, die einen gemeinsamen Stil teilen.

| | |
|---|---|
| Anzahl Bilder | 30 |
| Quelle | verschiedener Künstler |
| Trigger-Wort | chupapimynyanya |

**Auszug aus dem Dataset:**

![Dataset-Auszug](dataset/Datasets/2d39c58622f083c32add4072f2cf5bfc.jpg)

**Captioning:** Die Beschreibungen (Captions) zu jedem Bild habe ich automatisch im AI Toolkit erstellen lassen und anschliessend lediglich mein eigenes Triggerwort ergänzt.

```text
In style chupapimynyanya:A vibrant pastel drawing of three people lying on a blanket in a sunlit park near a body of water, surrounded by lush green trees and dappled sunlight casting long shadows across the grassy field, with a clear blue sky and distant horizon line visible beyond the foliage.

In style chupapimynyanya:A vibrant digital painting of a mountainous landscape featuring towering peaks with warm orange, pink, and purple hues under a clear light blue sky. A winding golden path cuts through lush green meadows dotted with rocks and dense clusters of dark green trees framing the foreground. The mountains display sharp ridges and patches of snow near their summits, with layered rock faces showing deep blues and purples contrasting against the bright upper slopes. The scene is bathed in soft, natural light, emphasizing the vivid color palette and stylized brushstrokes typical of modern illustrative art.
```

**Kuratierung:** Bei der Auswahl der Bilder habe ich besonders auf den Zeichenstil geachtet: Er sollte zwischen allen Bildern sehr ähnlich sein, und nur geringfügige Abweichungen habe ich zugelassen.

---

## 3. Training

> Die wichtigsten Einstellungen – kein vollständiger Config-Dump nötig. Die Config-Datei kannst du unter `training/` ablegen.

| Parameter | Wert |
|---|---|
| Basismodell | Z_Image_Turbo und FLUX1 |
| Tool | AI-Toolkit |
| Steps / Epochen | 3000 |
| Trainingsdauer |ca 40 min |


---

## 4. Iterationen

> Der wichtigste Teil. Was hat nicht funktioniert, was hast du daraufhin geändert, und was hat es gebracht?

### Versuch 1
- **Setup:** Ich habe mein Modell auf Z-Image Turbo trainiert und damit anhand eines Referenzbildes eine Landschaft mit dem Pilatus generiert.
- **Beobachtung:** Das Ergebnis war nicht präzise genug. Der Stil wurde zwar übernommen, aber der Pilatus war als konkreter Berg nicht genug für mich erkennbar.
- **Änderung für den nächsten Versuch:** ch wollte ein bereits existierendes Modell nutzen, das speziell auf Fotos des Pilatus trainiert wurde, und es mit meinem Stil kombinieren.

### Versuch 2
- **Setup:** Das vorhandene Pilatus-Modell basiert auf FLUX.1 und lässt sich deshalb nicht mit meinem Z-Image-Turbo-Modell kombinieren. Darum habe ich mein Modell mit demselben Datensatz noch einmal auf FLUX.1 trainiert, sodass beide Modelle zusammen verwendet werden konnten.
- **Beobachtung:** Das Ergebnis sah dem echten Pilatus deutlich ähnlicher, während der erlernte Zeichenstil erhalten blieb.



---

## 5. Resultate & Workflow

**Ausgewählte Outputs:**

![Resultat 1](outputs/Best/Pilatus_Image_to_Image_LORA/Resultat_1.png)
![Resultat 2](outputs/Best/Pilatus_Image_to_image_2LORaS/Resultat_2.png)

**ComfyUI-Workflow:** [`workflows/Workflows/Image_to_Image_Pilatus_2_LORAs/Image_to_Image_Pilatus_2_LORAs.json`](workflows/Workflows/Image_to_Image_Pilatus_2_LORAs/Image_to_Image_Pilatus_2_LORAs.json)

![Screenshot des Workflows](workflows/Workflows/Image_to_Image_Pilatus_2_LORAs/Image_to_Image_Pilatus_2_LORAs.png)

Die genaue Beschreibung des Prinzips findest du in der Workflow-Datei. Der wichtigste Punkt ist: Beide Modelle (mein Stil-Modell und das Pilatus-Modell) müssen auf demselben Basismodell trainiert sein, in diesem Fall FLUX.1. Nur dann lassen sie sich kombinieren, weil sie auf dieselbe Architektur und dieselben Gewichte aufbauen.

Zusätzlich kann man mit den Steps experimentieren. Über die Anzahl der Steps lässt sich steuern, ob das Bild eher realistisch wirkt (näher an den Pilatus-Fotos) oder ob stärker der gezeichnete Stil übernommen wird.

**Modell-Datei:** [[Link zum FLUX1_LoRA](https://huggingface.co/zoyeka/swiss-style-lora-flux/tree/main)]. 
**Modell-Datei:** [[Link zum Z_Image_Turbo_LoRA](https://huggingface.co/zoyeka/swiss-style-lora-Z_Image_Turbo/tree/main)]



---

## 6. Learnings

> 3–5 Punkte. Was würdest du beim nächsten Mal anders machen? Was hat dich überrascht?

- [ Modelltraining: Ich habe gelernt, wie man ein Modell auf einen bestimmten Stil trainiert, wie man einen passenden Datensatz zusammenstellt (einheitlicher Stil, nur geringfügige Abweichungen) und wie man im AI Toolkit den ersten Job startet.]
- [Workflows: Ich habe verschiedene Arten von Workflows kennengelernt, weiss, wo man sie finden kann, und wie man sie an den eigenen Bedarf anpasst. ]
- [Parameter: Ich habe mit verschiedenen Parametern im Workflow experimentiert, zum Beispiel mit der Anzahl der Steps und den LoRA-Stärken, um das gewünschte Ergebnis zu erreichen ]  
- [Modelle kombinieren: Ich habe gelernt, mehrere Modelle (z. B. Stil-LoRA und Pilatus-LoRA) zu kombinieren, um genauere Ergebnisse zu erzielen. ]  
- [ Eigener Stil und KI: Ich habe gelernt, den eigenen Stil so mit KI zu verbinden, dass das Ergebnis kein beliebiger „AI Slop“ ist, sondern eine sinnvolle Optimierung menschlicher Arbeit, bei der meine Auswahl, mein Datensatz und meine Entscheidungen den Ausschlag geben.]

---

## Rechte & Sichtbarkeit


- Bildrechte am Dataset: öffentlich
- Sichtbarkeit des Repos: öffentlich
