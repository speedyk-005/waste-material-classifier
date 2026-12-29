<div align="center">
  <h1><b>♻️ waste-material-classifier</b></h1>
</div>

<p align="center">
  <img src="https://raw.githubusercontent.com/speedyk-005/waste-material-classifier/main/banner.jpg" alt="Three clear recycling bins labeled glass, paper, and plastic" width="720"/>
  <br/>
  <sub>Photo by <a href="https://www.pexels.com/es-es/foto/gente-vaso-cristal-vidrio-6591427/">cottonbro studio</a> on Pexels (optional attribution; free to use under Pexels license)</sub>
</p>

## The Problem

Manual waste sorting breaks down when items are ambiguous, worn, damaged, or mixed; such as food-soiled cardboard, tinted or broken glass, crushed cans, layered packaging, or thin `trash`. Even people who genuinely want to recycle often hesitate at the bin because material rules vary by municipality and real-world items rarely look like textbook samples.

At higher volumes, human-only sorting becomes slow, expensive, and inconsistent. Contamination spreads across entire batches when a few misidentified items slip through, turning recoverable materials into rejected loads and reducing the value of downstream recycling streams.

Everyday images carry strong visual cues (texture, sheen, translucency, deformation, and packaging context); yet without automated material recognition, those signals rarely translate into fast, repeatable triage decisions.

## The Machine Learning Solution

`waste-material-classifier` addresses this by providing an automated image classification pipeline trained to categorize waste photos into six material classes: `cardboard`, `glass`, `metal`, `paper`, `plastic`, and `trash`. Rather than treating sorting as a one-off static guess, the system is built to turn raw item photos into structured category predictions with confidence signals that downstream workflows can act on.

This model is designed to be integrated into:

- **Smart Recycling Bins & Kiosks:** Assisting users at drop-off points by flagging likely material categories before items are tossed, reducing guesswork and bin-level contamination.
- **Sorting Pre-Checks & Audits:** Screening batches of waste photos to estimate contamination rates, spot recurring mislabeled items, and prioritize loads for closer inspection.
- **Educational & Collection Tools:** Helping households, schools, and community programs learn how borderline items map to material categories in practice.

## Dataset

This project uses the Kaggle Garbage Classification dataset ([Kaggle Dataset](https://www.kaggle.com/datasets/asdasdasasdas/garbage-classification/data)) across `cardboard`, `glass`, `metal`, `paper`, `plastic`, and `trash` (with skewed counts across classes, especially fewer `trash` samples).
