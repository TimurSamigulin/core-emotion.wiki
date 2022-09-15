## /is_toxic 
This message is toxic or not.

**params**:

text: str - Message text

**return**: 

bool - True if yes, False if not

## /mat_detected
Checks for obscene language in a message

**param**: 

text: str - The text to be analyzed. Can be any length

**return**: 

tuple - Returns a tuple. The first cell of which contains the number of swear words, the second - the percentage of swear words in the text and the third - a lot of swear words.

## /get_emotion

Estimation of emotions in the text

**params**:

text: str - text

**return**: 

tuple - tuple. The first value is the id of the emotion, the second value is the confidence of the model in this emotion. 

## /psycho_text_analyze
Psycho-emotional analysis of the message

**params**:

message: MessageBase - data schema for messages ([Data schema description](https://github.com/TimurSamigulin/core-emotion/wiki/%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%82%D0%B0-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85#messagebase))

**return**: 

MessageWithEmotions - data schema for messages with specific emotion and toxicity ([Data schema description](https://github.com/TimurSamigulin/core-emotion/wiki/%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%82%D0%B0-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85#messagewithemotions))
