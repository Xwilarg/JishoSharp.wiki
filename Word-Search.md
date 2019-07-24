Word search use Jisho official API.

You can use it calling
```cs
static async Task<Word[]> SearchClient.SearchWordAsync(string query);
```
There are a lot of things returned by this API so I'll only cover some of them.<br/>
For the others you can check [https://jisho.org/api/v1/search/words?keyword=red](https://jisho.org/api/v1/search/words?keyword=red).<br/>
Basically it returns an array of Word, each of them is a structure containing many elements, the one you will probably mostly use are:
 - japanese (Japanese[]): contains the word in kanji (word, string) and it's reading (reading, string), these elements can be null
 - senses (Sense[]): contains information about the meaning of the word. Their most interesting information are the meanings (englishDefinitions, string[]) and the parts of speech (partsOfSpeech, string[])