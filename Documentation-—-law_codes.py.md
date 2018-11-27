## _get_cookie

* Получение куки из ответа с сервера.

#### Объявление

* `def _get_cookie(response: <class http.client.HTTPResponse> urllib.request.urlopen(urllib.request.Request(url, headers=reqHeaders)))`

#### Параметры

1. response — ответ с сервера.

#### Возвращает

1. str — куки, полученные с сайта.

## _get_page

* Получение данных со страницы.

#### Объявление

* `def _get_page(url: str, reqHeaders: dict['User-Agent','Host','Accept-Charset','Accept'], prevResponse: url lib.request.urlopen(req), referer: str, raw: bool)`

#### Параметры

1. url — url страницы, которую надо получить;
2. reqHeaders — словарь с заголовками POST-запроса;
3. prevResponse — это второй элемент кортежа результата, возвращаемого самой _get_page, по умолчанию = None;
4. referer — строка с URL страницы, с которой якобы будет сделан переход, по умолчанию = None;
5. raw — обработанные ли данные, по умолчанию = false.

#### Возвращает

1. `tuple(url lib.request.urlopen(urllib.request.Request(url, headers=reqHeaders)).read(), url lib.request.urlopen(req))` — данные со страницы.

## _decode_json_from_str

* Парсим JSON.

#### Объявление

* `_decode_json_from_str(content: str)`

#### Параметры

1. content — строка в формате JSON.

#### Возвращает

1. list or dict сколь угодной вложенности распарсенных данных из JSON'а.

***

## class _BaseCode

* Класс, описывающий .

## get_document_redactions

* Получение редакций документов.

#### Объявление

* `def get_document_redactions(cls, url: str, reqHeaders: dict['User-Agent','Host','Accept-Charset','Accept'], prevResponse: url lib.request.urlopen(req), referer: str)`

#### Параметры

1. cls — представление класса;
2. url — url страницы, которую надо получить;
3. reqHeaders — словарь с заголовками POST-запроса;
4. prevResponse — это второй элемент кортежа результата, возвращаемого самой _get_page, по умолчанию = None;
5. referer — строка с URL страницы, с которой якобы будет сделан переход, по умолчанию = None;

#### Возвращает

1. `jsonRedactions['editions']['list'], response` — list и объект класса <class http.client.HTTPResponse>

***

## class _Ukrf(_BaseCode)

* Класс, описывающий .

***

## class _Koaprf(_BaseCode)

* Класс, описывающий .

***

## class _Nkrf(_BaseCode)

* Класс, описывающий .

***

## class _Gkrf(_BaseCode)

* Класс, описывающий .

***

## get_content

* Получение контента из распарсенных данных.

#### Объявление

* `def get_content(
        codes: set,
        pathToResultJsonLinesFile: str,
        pathToFileForKeysThathWereDownloadedYet: str)`

#### Параметры

1. codes — сет с префиксами наших кодексов, по умолчанию = `_ALL_CODES=frozenset(_codesParsers.keys())`;
2. pathToResultJsonLinesFile — путь к файлу с JSON строками из результата, по умолчанию = `codeHeaders.jsonlines`;
3. pathToFileForKeysThathWereDownloadedYet — путь к файлу для ключей, который мы только что скачали, по умолчанию = `processedYet.keys`.

#### Возвращает

1. None, но вызывает `_codesParsers[code].get_code_content(pathToResultJsonLinesFile, pathToFileForKeysThathWereDownloadedYet)`, передавая тем самым данные туда.