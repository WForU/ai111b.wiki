# 請呼叫 openai api 寫一個程式或系統

## Code : 

``` py
import openai

def translate_text(text, target_language):
    openai.api_key = 'YOUR_API_KEY'  # Replace with your OpenAI API key

    prompt = f'Translate the following English text to {target_language}: "{text}"'

    response = openai.Completion.create(
        engine='davinci-codex',
        prompt=prompt,
        max_tokens=100,
        temperature=0.7,
        top_p=1.0,
        frequency_penalty=0.0,
        n=1,
        stop=None
    )

    if 'choices' in response and len(response['choices']) > 0:
        translation = response['choices'][0]['text'].strip()
        return translation
    else:
        return None

# Example usage
text = "Hello, how are you?"
target_language = "es"  # Target language code ('es' for Spanish)

translated_text = translate_text(text, target_language)

if translated_text:
    print(f"Translation ({target_language}): {translated_text}")
else:
    print("Translation failed.")
```
