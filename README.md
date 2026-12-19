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
| Quelle | [eigene Fotos / eigene Zeichnungen / …] |
| Auflösung / Format | [z. B. 1024×1024, zugeschnitten] |
| Trigger-Wort | [z. B. `mystyle`] |

**Auszug aus dem Dataset:**

![Dataset-Auszug](dataset/uebersicht.png)

**Captioning:** [Wie hast du die Bilder beschrieben – manuell, automatisch, gemischt? Ein bis zwei Beispiel-Captions.]

```text
[Beispiel-Caption]
```

**Kuratierung:** [Was hast du aussortiert und warum? Was macht dein Dataset konsistent?]

---

## 3. Training

> Die wichtigsten Einstellungen – kein vollständiger Config-Dump nötig. Die Config-Datei kannst du unter `training/` ablegen.

| Parameter | Wert |
|---|---|
| Basismodell | [ ] |
| Tool | [z. B. AI-Toolkit, Kohya, …] |
| Steps / Epochen | [ ] |
| Learning Rate | [ ] |
| Rank / Alpha | [ ] |
| Trainingsdauer | [ ] |

**Verlauf:** Testbilder über die Epochen hinweg

![Testbilder pro Epoche](training/epochen-vergleich.png)

---

## 4. Iterationen

> Der wichtigste Teil. Was hat nicht funktioniert, was hast du daraufhin geändert, und was hat es gebracht?

### Versuch 1
- **Setup:** [ ]
- **Beobachtung:** [ ]
- **Änderung für den nächsten Versuch:** [ ]

### Versuch 2
- **Setup:** [ ]
- **Beobachtung:** [ ]
- **Änderung für den nächsten Versuch:** [ ]

[… weitere Versuche nach Bedarf]

---

## 5. Resultate & Workflow

**Ausgewählte Outputs:**

![Resultat 1](outputs/resultat-1.png)
![Resultat 2](outputs/resultat-2.png)

**ComfyUI-Workflow:** [`workflows/workflow.json`](workflows/workflow.json)

![Screenshot des Workflows](workflows/workflow.png)

[Kurz: Wie ist der Workflow aufgebaut? Welche Prompts, Gewichtung des LoRA, besondere Nodes?]

**Modell-Datei:** [Link zum LoRA, z. B. Hugging Face oder SWITCHdrive]

> Die `.safetensors`-Datei gehört **nicht** ins Repo (GitHub blockt Dateien über 100 MB) – stattdessen hier verlinken.

---

## 6. Learnings

> 3–5 Punkte. Was würdest du beim nächsten Mal anders machen? Was hat dich überrascht?

- [ ]
- [ ]
- [ ]

---

## Rechte & Sichtbarkeit

> Das Repo ist **öffentlich**. Privat nur in begründeten Ausnahmen – nach Absprache mit den Dozierenden; dann lädst du sie als Collaborators ein.
> Begründete Ausnahmen sind z. B.: erkennbare Personen ohne Einverständnis zur Veröffentlichung, Material Dritter, Auftrags- oder NDA-Arbeiten.
> Alternativ: Repo öffentlich lassen und nur einen unkritischen Auszug des Datasets zeigen.

- Bildrechte am Dataset: [eigene Bilder / mit Einverständnis von … / …]
- Sichtbarkeit des Repos: [öffentlich / privat, weil …]
