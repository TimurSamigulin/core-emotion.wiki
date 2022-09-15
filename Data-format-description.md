## MessageBase

```python
class MessageBase(BaseModel):
        message_id: UUID4 # message id
        text: str = ''” # Message text
        sender_id: UUID4 # sender id
    	sender_type: Optional[SenderType] # sender type
    	destination: Destination # message recipient description schema
    	timestamp: datetime # message sending time
```

## SenderType
```python
class SenderType(str, Enum):  # Sender type

    	USER = 'user',

    	AVATAR = 'avatar'
```

## Destination
```python
class Destination(BaseModel):  # recipient
    	destination_id: UUID4
    	type: DestinationType
```

## DestinationType
```python
class DestinationType(str, Enum):  # recipient type
    	USER = 'user',
    	CHANNEL = 'channel'
```

## MessageWithEmotions
```python
class MessageWithEmotions(MessageBase):
    	m_emotion: EmotionType = EmotionType.NEUTRAL # Message emotion
    	m_emotion_proba: float = 1.0 # probability of emotion
    	m_is_toxic: bool = False # Is the message toxic
    	m_have_filthy: bool = False # Does it contain profanity
    	emotions: List[EmotionSentBase] # psycho-emotional analysis of each sentence from the message
```

## EmotionSentBase
```python
class EmotionSentBase(BaseModel):
    	id: UUID4 = Field(default_factory=uuid4)
    	text: str
    	is_toxic: bool = False
    	have_filthy: bool = False
    	emotion: EmotionType = EmotionType.NEUTRAL
    	emotion_proba: float = 1.0
```

## EmotionType
```python
class EmotionType(int, Enum):
    	NEUTRAL = 0,
    	JOY = 1,
    	SADNESS = 2,
    	SURPRISE = 3,
    	FEAR = 4,
    	ANGER = 5
```