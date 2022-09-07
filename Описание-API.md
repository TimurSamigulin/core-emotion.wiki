## /is_toxic 
Это сообщение токсично или нет.

**params**:

text: str - текст сообщения

**return**: 

bool - True, если да, False, если нет

## /mat_detected
Проверяет наличие нецензурной лексики в сообщении

**param**: 

text: str - Текст который нужно проанализировать. Может быть любой длины

**return**: 

tuple - Возвращает кортеж. В первой ячейке которого содержится количество матерных слов, второй - процент матерных слов в текста и в третьей - множество матерных слов.

## /get_emotion

Оценка эмоций в тексте

**params**:

text: str - текст

**return**: 

tuple - кортеж. Первое значение id эмоции, второе значение уверенность модели в этой эмоции. 

## /psycho_text_analyze
Психоэмоциональный анализ сообщения

**params**:

message: MessageBase - схема данных для сообщений ([Описание схемы данныз](https://github.com/TimurSamigulin/core-emotion/wiki/%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%82%D0%B0-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85#messagebase))

**return**: 

MessageWithEmotions - схема данных для сообщений с определенной эмоцией и токсичностью ([Описание схемы данных](https://github.com/TimurSamigulin/core-emotion/wiki/%D0%9E%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%82%D0%B0-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85#messagewithemotions))
