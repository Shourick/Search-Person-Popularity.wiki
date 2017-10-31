**API веб-сервиса для администратора**
***
<table>
  <tr>
    <td><h2>Метод</h2></td>
    <td><h2>Действие</h2></td>  
    <td><h2>Пример</h2></td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение списка всех личностей</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение списка всех сайтов</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение списка всех Ключевых слов</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение списка всех Ключевых слов Личности PersonID</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение Личности по ее ID</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение Личности по ее Имени</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение Сайта по его ID</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение Ключевого слова по его ID</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение количества Личностей в БД</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение количества Сайтов в БД</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение количества Ключевых слов в БД</td>
    <td>...</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>Создание нового элемента в справочнике Личности</td>
    <td>...</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>Создание нового элемента в справочнике Ключевые слова для Личности PersonID</td>
    <td>...</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>Создание нового эдемента в справочнике Сайты</td>
    <td>...</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>Обновление элемента по ID в справочнике Личности</td>
    <td>...</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>Обновление элемента по ID в справочнике Ключевые слова</td>
    <td>...</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>Обновление элемента по ID в справочнике Сайты</td>
    <td>...</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>Удаление элемента по ID в справочнике Личности</td>
    <td>...</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>Удаление элемента по ID в справочнике Ключевые слова</td>
    <td>...</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>Удаление элемента по ID в справочнике Сайты</td>
    <td>...</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>Удаление всех элементов в справочнике Личности</td>
    <td>...</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>Удаление всех элементов в справочнике Ключевые слова</td>
    <td>...</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>Удаление всех элементов в справочнике Сайты</td>
    <td>...</td>
  </tr>
</table>

для справки привожу список методов реализации:

    public void AddPerson(Person person);       // добавляем Личность
    Person getPersonById(int id);               // получаем Личность по id
    Person getPersonByName(String name);        // получаем Личность по Имени
    List getAllPersons();                       // получаем список всех Личностей
    int getPersonsCount();                      // получаем количество Личностей в БД
    int updatePerson(Person person);            // обновляем данные по Личности
    void deletePerson(Person person);           // удаляем Личность
    void deleteAllPersons();                    // удаляем все Личности

    public void AddKeyword(Keyword keyword, int personId);  // добавляем Ключевое слово для Личности personId
    Keyword getKeyword(int id);                             // получаем Ключевое слово по его id
    List getPersonKeywords(int personId);                   // получаем ключевые слова Личности personId
    List getAllKeywords();                                  // получаем список всех Ключевых слов
    int getKeywordsCount();                                 // получаем количество Ключевых слов в БД
    int updateKeyword(Keyword keyword);                     // обновляем данные Ключеового слова
    void deleteKeyword(Keyword keyword);                    // удаляем Ключевое слово
    void deleteAllKeywords();                               // удаляем все Ключевые слова

    public void AddSite(Site site);         // добавляем Сайт
    Site getSite(int id);                   // получаем Сайт по его id
    List getAllSites();                     // получаем список всех Сайтов
    int getSitesCount();                    // получаем количество сайтов в БД
    int updateSite(Site site);              // обновляем Сайт
    void deleteSite(Site site);             // удаляем Сайт
    void deleteAllSites();                  // удаляем все Сайты
