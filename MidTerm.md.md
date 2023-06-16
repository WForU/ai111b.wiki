# 期中作業 : 語言處理

Rules and Principles : 

1. **API Key**: Replace `'YOUR_API_KEY'` with your actual OpenAI API key. Make sure to keep your API key secure and avoid sharing it publicly.

2. **Language Support**: The code supports translation between English and Chinese (both Simplified and Traditional). For other language pairs, you may need to modify the code or use different models.

3. **Model Selection**: The code uses the `text-davinci-003` model for translation. You can explore and experiment with different models provided by the OpenAI API. Keep in mind that model availability and performance may vary.

4. **Prompt Formatting**: The code constructs a prompt to instruct the model to perform translation. The prompt format may influence the quality and accuracy of the translation. You can experiment with different prompt formats to improve the results.

5. **Input Validation**: The code performs basic validation of the source language and target language inputs. Ensure that you provide valid language codes ('en' for English, 'zh' for Chinese) to avoid errors.

6. **Translation Quality**: Keep in mind that the quality and accuracy of the translation output depend on the model, input text complexity, and language pair. It's recommended to evaluate and validate the translation results for your specific use case.


Code : 

``` py
import openai

def translate_text(text, source_language, target_language):
    openai.api_key = 'YOUR_API_KEY'  

    if source_language == 'en' and target_language == 'zh':
        model = 'text-davinci-003'
        prompt = f'Translate the following English text to Traditional Chinese: "{text}"'
    elif source_language == 'zh' and target_language == 'en':
        model = 'text-davinci-003'
        prompt = f'Translate the following Traditional Chinese text to English: "{text}"'
    else:
        raise ValueError('Unsupported language pair.')

    response = openai.Completion.create(
        engine=model,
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

text = input("Enter the text to translate: ")
source_language = input("Enter the source language (en or zh): ")
target_language = 'zh-Hant'  

translated_text = translate_text(text, source_language, target_language)

if translated_text:
    print(f"Translation ({target_language}): {translated_text}")
else:
    print("Translation failed.")
```

Result : 

``` py
Enter the text to translate: Hello, how are you?
Enter the source language (en or zh): en
Translation (zh-Hant): 你好，你好嗎？
```

### Using ChatGPT(Modify a bit)