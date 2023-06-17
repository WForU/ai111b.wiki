# Week 10

* Translate Language

```py
import openai
from langdetect import detect

openai.api_key = 'YOUR_API_KEY'

def translate_text(source_text, target_language):
    # Language detection
    source_language = detect(source_text)
    
    # Validate target language
    supported_languages = ['en', 'fr', 'es']  # Add more supported languages if needed
    if target_language not in supported_languages:
        return f"Translation to {target_language} is not supported."
    
    # Translate if source and target languages are different
    if source_language != target_language:
        prompt = f"Translate the following {source_language} text to {target_language}: \n{source_text}"
        response = openai.Completion.create(
            engine='text-davinci-003',
            prompt=prompt,
            max_tokens=100,
            temperature=0.7,
            n=1,
            stop=None,
            temperature=0.7,
            frequency_penalty=0.0,
            presence_penalty=0.0
        )
        translation = response.choices[0].text.strip()
        return translation
    
    return "Source and target languages are the same. No translation needed."

# Example usage
source_text = "Hello, how are you?"
target_language = "es"

translation = translate_text(source_text, target_language)
print(f"Translation ({target_language}): {translation}")

```

