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
    <td>Получение списка всех Личностей</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение списка всех Ключевых слов</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение списка всех Сайтов</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение списка всех Пользователей</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение списка всех Админов</td>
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
    <td>Получение Ключевого слова по его ID</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение Сайта по его ID</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение Пользователя по его ID</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение Админа по его ID</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение количества Личностей в Репозитории</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение количества Ключевых слов в Репозитории</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение количества Сайтов в Репозитории</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение количества Пользователей в Репозитории</td>
    <td>...</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение количества Админов в Репозитории</td>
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
    <td>POST</td>
    <td>Создание нового эдемента в справочнике Пользователи</td>
    <td>...</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>Создание нового эдемента в справочнике Админы</td>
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
    <td>PUT</td>
    <td>Обновление элемента по ID в справочнике Пользователи</td>
    <td>...</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>Обновление элемента по ID в справочнике Админы</td>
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
    <td>Удаление элемента по ID в справочнике Пользователи</td>
    <td>...</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>Удаление элемента по ID в справочнике Админы</td>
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
  <tr>
    <td>DELETE</td>
    <td>Удаление всех элементов в справочнике Пользователи</td>
    <td>...</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>Удаление всех элементов в справочнике Админы</td>
    <td>...</td>
  </tr>
</table>

для справки привожу список методов реализации:

    public void AddPerson(Person person);       // добавляем Личность
    Person getPersonById(int id);               // получаем Личность по id
    Person getPersonByName(String name);        // получаем Личность по Имени
    List getAllPersons();                       // получаем список всех Личностей
    int getPersonsCount();                      // получаем количество Личностей в Репозитории
    int updatePerson(Person person);            // обновляем данные по Личности
    void deletePerson(Person person);           // удаляем Личность
    void deleteAllPersons();                    // удаляем все Личности

    public void AddKeyword(Keyword keyword, int personId);  // добавляем Ключевое слово для Личности personId
    Keyword getKeyword(int id);                             // получаем Ключевое слово по его id
    List getPersonKeywords(int personId);                   // получаем ключевые слова Личности personId
    List getAllKeywords();                                  // получаем список всех Ключевых слов
    int getKeywordsCount();                                 // получаем количество Ключевых слов в Репозитории
    int updateKeyword(Keyword keyword);                     // обновляем данные Ключеового слова
    void deleteKeyword(Keyword keyword);                    // удаляем Ключевое слово
    void deleteAllKeywords();                               // удаляем все Ключевые слова

    public void AddSite(Site site);         // добавляем Сайт
    Site getSite(int id);                   // получаем Сайт по его id
    List getAllSites();                     // получаем список всех Сайтов
    int getSitesCount();                    // получаем количество сайтов в Репозитории
    int updateSite(Site site);              // обновляем Сайт
    void deleteSite(Site site);             // удаляем Сайт
    void deleteAllSites();                  // удаляем все Сайты

    public void addUser( User user );         // добавляем Поьзователя
    User getUser( int id );                   // получаем Поьзователя по его id
    List getAllUsers();                     // получаем список всех Поьзователей
    int getUsersCount();                    // получаем количество Поьзователей в Репозитории
    int updateUser( User user );              // обновляем Поьзователя
    void deleteUser( User user );             // удаляем Поьзователя
    void deleteAllUsers();                  // удаляем всех Пользователей

    public void addAdmin( Admin admin );         // добавляем Администратора
    Admin getAdmin( int id );                   // получаем Администратора по его id
    List getAllAdmins();                     // получаем список всех Администраторов
    int getAdminsCount();                    // получаем количество Администраторов в Репозитории
    int updateAdmin( Admin admin );              // обновляем Администратора
    void deleteAdmin( Admin admin );             // удаляем Администратора
    void deleteAllAdmins();                  // удаляем всех Администраторов

