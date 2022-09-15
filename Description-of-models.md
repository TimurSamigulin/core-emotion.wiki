## Text Message Emotion Recognition Model
### Data set
The Russian-language data set was used to train the model – CEDR (https://huggingface.co/datasets/cedr).

CEDR – a data set for identifying emotions in Russian-language text sentences from various social sources. Contains 9410 comments categorized into 5 emotion categories.
* joy.
* sadness.
* surprise.
* fear.
* anger.
* no emotion.

### Model

RuBertTiny2 was used as a neural network model, which was further trained for the task of recognizing emotions in text.
RuBertTiny2 is a lightweight bert model for Russian (https://huggingface.co/cointegrated/rubert-tiny2). Model parameters:
* Vocab size – 83828 words.
* Length of supported sequences – 2048.
* Embedding size – 312.
* Number of layers – 3.
* Model weight – 45 mb.
* Speed per CPU – 6 ms.
* Speed per ПPU – 3 ms.

Learning Options
* Optimizer – Adam.
* Number of epochs – 40.
* batch size – 64.
* learning rate – 1e-5.

## Text Message Toxicity Recognition Model
### Data set
Model trained on datasets OK ML Cup and Babakov et.al..
Classes:
* non-toxic: the text does NOT contain insults, obscene language and threats, according to the OK ML Cup dataset
* insult
* obscenity
* threat
* dangerous: the text is inappropriate, according to the dataset of Babakov et.al., i.e. it can harm the speaker's reputation.

A text is considered non-toxic if it simultaneously belongs to the non-toxic class and does not belong to the dangerous class.

### Model

RuBertTiny2 was used as a neural network model, which was retrained for the task of recognizing toxicity from text. 

RuBertTiny2 is a lightweight Russian bert model (https://huggingface.co/cointegrated/rubert-tiny2). Model
options:
* Dictionary size – 83828 words.
* Length of supported sequences – 2048.
* Embedding size – 312.
* Number of layers – 3.
* Model weight – 45 mb.
* Speed per CPU – 6 ms.
* Speed per GPU – 3 ms.

### Learning Options

* Optimizer – Adam.
* learning rate – 1e-5.
* batch size – 64.
* Number of epochs – 15.
