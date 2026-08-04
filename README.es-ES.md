# README

Este código corresponde al artículo ["A Sequence-to-Set Network for Nested Named Entity Recognition"](https://arxiv.org/abs/2105.08901), aceptado en [IJCAI 2021](https://ijcai-21.org/).

![](./img/overview.png)

## Configuración

### Requisitos

```bash
conda create --name seq2set python=3.8
conda activate seq2set
pip install -r requirements.txt
```

### Inicio rápido

El conjunto de datos preprocesado de GENIA está [disponible](https://drive.google.com/file/d/13Lf_pQ1-QNI94EHlvtcFhUcQeQeUDq8l/view?usp=sharing) y lo utilizamos como ejemplo.

```bash
cd ssn
mkdir -p data/datasets
cd data/datasets
unzip genia.zip
```

### Entrenamiento
```bash
python ssn.py train --config configs/example.conf
```

### Evaluación
```bash
vim configs/eval.conf
# Cambia model_path a la ruta del modelo entrenado.
# Por ejemplo: model_path = data/genia/main/genia_train/time/final_model
python ssn.py eval --config configs/eval.conf
```

### Puntos de control

También puedes descargar nuestros [puntos de control](https://drive.google.com/drive/folders/1Bc5L2Iw58Y7KtkNH9pYEd6xhFBjicKVQ?usp=sharing) para realizar evaluaciones.

```bash
cd data/
unzip checkpoints.zip
cd ../
python ssn.py eval --config configs/eval.conf
```

Si evalúas los puntos de control que proporcionamos, los resultados son los siguientes:

+ ACE05:
```
--- Entidades (reconocimiento de entidades nombradas - NER) ---
Una entidad se considera correcta si su tipo y su extensión (span) se predicen correctamente.

                tipo   precisión   recuperación   f1-score    soporte
                 WEA        84.00      84.00        84.00         50
                 FAC        84.43      75.74        79.84        136
                 VEH        86.67      77.23        81.68        101
                 ORG        85.03      78.20        81.47        523
                 GPE        86.53      85.68        86.10        405
                 LOC        62.71      69.81        66.07         53
                 PER        89.46      92.58        90.99       1724

               micro        87.45      87.30        87.37        2992
               macro        82.69      80.46        81.45        2992
```

+ GENIA:
```
--- Entidades (reconocimiento de entidades nombradas - NER) ---
Una entidad se considera correcta si su tipo y su extensión (span) se predicen correctamente.

                tipo   precisión   recuperación   f1-score    soporte
             proteína        83.84      83.27        83.55        3084
                 ADN        75.91      77.42        76.66        1262
                 ARN        89.11      82.57        85.71         109
           línea celular        81.63      69.89        75.30        445
           tipo celular        78.04      75.08        76.53        606

               micro        81.27      79.93        80.60        5506
               macro        81.71      77.64        79.55        5506
```

+ ACE04:
```
--- Entidades (reconocimiento de entidades nombradas - NER) ---
Una entidad se considera correcta si su tipo y su extensión (span) se predicen correctamente.

                tipo   precisión   recuperación   f1-score    soporte
                 WEA        80.95      53.12        64.15         32
                 FAC        75.56      60.71        67.33        112
                 PER        90.68      90.92        90.80        1498
                 ORG        84.56      83.33        83.94        552
                 VEH        94.12      94.12        94.12         17
                 GPE        88.34      87.48        87.91        719
                 LOC        73.45      79.05        76.15        105

               micro        87.86      86.82        87.34        3035
               macro        83.95      78.39        80.63        3035
```

### Conjuntos de datos

Los conjuntos de datos utilizados en nuestros experimentos son:

+ ACE04: https://catalog.ldc.upenn.edu/LDC2005T09
+ ACE05: https://catalog.ldc.upenn.edu/LDC2006T06
+ KBP17: https://catalog.ldc.upenn.edu/LDC2017D55
+ GENIA: http://www.geniaproject.org/genia-corpus

Formato de los datos:
```json
 {
       "tokens": ["2004-12-20T15:37:00", "Microscopic", "microcap", "Everlast", ",", "mainly", "a", "maker", "of", "boxing", "equipment", ",", "has", "soared", "over", "the", "last", "several", "days", "thanks", "to", "a", "licensing", "deal", "with", "Jacques", "Moret", "allowing", "Moret", "to", "buy", "out", "their", "women", "'s", "apparel", "license", "for", "$", "30", "million", ",", "on", "top", "of", "a", "$", "12.5", "million", "payment", "now", "."], 
       "pos": ["JJ", "JJ", "NN", "NNP", ",", "RB", "DT", "NN", "IN", "NN", "NN", ",", "VBZ", "VBN", "IN", "DT", "JJ", "JJ", "NNS", "NNS", "TO", "DT", "NN", "NN", "IN", "NNP", "NNP", "VBG", "NNP", "TO", "VB", "RP", "PRP$", "NNS", "POS", "NN", "NN", "IN", "$", "CD", "CD", ",", "IN", "NN", "IN", "DT", "$", "CD", "CD", "NN", "RB", "."], 
       "entities": [{"type": "ORG", "start": 1, "end": 4}, {"type": "ORG", "start": 5, "end": 11}, {"type": "ORG", "start": 25, "end": 27}, {"type": "ORG", "start": 28, "end": 29}, {"type": "ORG", "start": 32, "end": 33}, {"type": "PER", "start": 33, "end": 34}], 
       "ltokens": ["Everlast", "'s", "Rally", "Just", "Might", "Live", "up", "to", "the", "Name", "."], 
       "rtokens": ["In", "other", "words", ",", "a", "competitor", "has", "decided", "that", "one", "segment", "of", "the", "company", "'s", "business", "is", "potentially", "worth", "$", "42.5", "million", "."],
       "org_id": "MARKETVIEW_20041220.1537"
}
```
Debido a la licencia de LDC, no podemos publicar directamente nuestros conjuntos de datos preprocesados de ACE04, ACE05 y KBP17. Solo publicamos el conjunto de datos preprocesado de GENIA, junto con los vectores de palabras correspondientes y el diccionario.

Si necesitas otros conjuntos de datos, por favor envía un correo electrónico a `zqtan@zju.edu.cn`. Debes proporcionar tu identidad y demostrar que has obtenido la licencia de LDC.

### Vectores de palabras preentrenados

Los vectores de palabras utilizados en nuestros experimentos son:

+ BioWord2Vec para GENIA: https://github.com/cambridgeltl/BioNLP-2016
+ GloVe para otros conjuntos de datos: http://nlp.stanford.edu/data/glove.6B.zip

Descarga y extrae los vectores de palabras de los enlaces anteriores, guarda GloVe en `../glove` y BioWord2Vec en `../biovec`.

```bash
mkdir ../glove
mkdir ../biovec
mv glove.6B.100d.txt ../glove
mv PubMed-shuffle-win-30.txt ../biovec
```

Nota: BioWord2Vec debe ser convertido de formato binario a formato de texto. El siguiente código realiza esta conversión:

```python
from gensim.models.keyedvectors import KeyedVectors
model = KeyedVectors.load_word2vec_format('PubMed-shuffle-win-30.bin', binary=True)
model.save_word2vec_format('./PubMed-shuffle-win-30.txt', binary=False)

```

## Cita
Si tienes alguna pregunta, no dudes en enviar un correo electrónico a `zqtan@zju.edu.cn`.

```bibtex
@inproceedings{tan2021sequencetoset,
    title={A Sequence-to-Set Network for Nested Named Entity Recognition}, 
    author={Zeqi Tan and Yongliang Shen and Shuai Zhang and Weiming Lu and Yueting Zhuang},
    url = {https://arxiv.org/abs/2105.08901},
    booktitle = {Proceedings of the 30th International Joint Conference on
                 Artificial Intelligence, {IJCAI-21}},
    year = {2021},
}
```
