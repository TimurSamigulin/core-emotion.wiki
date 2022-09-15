## Example /psycho_text_analyze
Demonstration of requests to the software API (/psycho_text_analyze). We send a message with the text: “Привет, настроение не очень, я заболел”.

![image](https://user-images.githubusercontent.com/47005114/188860955-b641db69-d721-433c-a2ad-03432289b4d6.png)

The output is the MessageWithEmotions data model. Description of the output:
* message_id, text, sender_id, sender_type, destination, timestamp - describe the message itself
* The m_emotion field contains the emotion class, 2 means sadness (full decoding of emotion classes in the description of the EmotionType data format)
* m_emotion_proba - confidence of the model in this emotion (from 0 to 1)
* m_is_toxic - is the message toxic
* m_have_filthy - does the message contain profanity
* emotions - a list of message sentences containing emotion, confidence in emotion, the presence of obscene language and toxicity in each of the sentences.

## Request example /is_toxic
Request to /is_toxic, pass the text of the message, and get True if the message is toxic and False if not. 

In the figure below, we have passed the text “Либо ты завтра делаешь это, либо увольняешься”, and got the result that this message is toxic.

![image](https://user-images.githubusercontent.com/47005114/188861107-e3c205cf-151c-4323-9ec2-c265061a32f5.png)

## Request example /get_emotion
Request to /get_emotion, pass the text, and get two values at the output:
1. id emotions
2. confidence of the model in this emotion (from 0 to 1)

In this example, we passed the text “Рад был тебя повидать сегодня”, and got the result that the message belongs to the 1st emotion class (joy, decoding the values of emotion classes in the description of the EmotionType data format) and the confidence of the model in this ~0.99.

![image](https://user-images.githubusercontent.com/47005114/188861238-9b6c00d5-d513-4218-bc51-8e20ee9f0fc7.png)

