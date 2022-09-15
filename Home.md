# Description of the project structure
## General scheme of the project
### Structural scheme
![image](https://user-images.githubusercontent.com/47005114/188856666-e862c212-0066-4b20-ac92-ccc5deb5b592.png)

### Description
This scheme contains a schematic, abstract representation of the relationship of software elements.

* **EmotionRoutes** contains routes for working with the software.
* **PsychoAnalyze** - contains the logic for processing and analyzing the incoming message.
* **models** - contains classes for working with neural network models. 
* **mongo** - stores files for working with the database.
* **schemas** contain data schemas.

## Message analysis pipeline
### Scheme
![image](https://user-images.githubusercontent.com/47005114/188856788-cfb0d306-48e0-44e5-aeef-e9a7baddb54a.png)
### Description
This scheme represents the sequence of actions in the psycho-emotional analysis of the message.
* message_get_psycho_metrics - determination of emotion and toxicity of the message text.
* get_text_sents - splitting the message into sentences.
* sents_get_psycho_metrics - determining the emotions and toxicity of each sentence in the message.
* calculate_coef - calculation of the final result of the emotion of the message.
* save_emotion_message - saving results to database.
