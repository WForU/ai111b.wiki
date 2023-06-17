# Week 11

* Generate Article

```py
import openai

openai.api_key = 'YOUR_API_KEY'

def generate_article(topic, introduction_prompt, length=500):
    prompt = f"{introduction_prompt}\n\nTopic: {topic}\n\n"
    response = openai.Completion.create(
        engine='text-davinci-003',
        prompt=prompt,
        max_tokens=length,
        temperature=0.7,
        n=1,
        stop=None,
        temperature=0.7,
        frequency_penalty=0.0,
        presence_penalty=0.0
    )
    article = response.choices[0].text.strip()
    return article

topic = "Artificial Intelligence"
introduction_prompt = "In recent years, there has been a significant advancement in the field of Artificial Intelligence (AI)."

generated_article = generate_article(topic, introduction_prompt)
print(generated_article)
```

