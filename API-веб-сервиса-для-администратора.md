**API веб-сервиса для администратора**
***
<table>
  <tr>
    <td align="center" width="5%"><h2>Метод</h2></td>
    <td align="center" width="20%"><h2>Действие</h2></td>  
    <td align="center" width="75%"><h2>Пример</h2></td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение списка всех Личностей</td>
    <td>
        <em>http://< host >/persons</em><br>
        возвратит:<br>
        <em>[<br>
             {'id': < ID1 >, 'name': < Name_1 >}<br>
             {'id': < ID2 >, 'name': < Name_2 >}<br>
             ...<br>
             {'id': < IDn >, 'name': < Name_n >}<br>
            ]</em>
    </td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение имени Личности по ее ID</td>
    <td>
        <em>http://< host >/persons/< person_id ></em><br>
        возвратит:<br>
        <em>[{'id': < ID >, 'name': < Name >}]</em>
    </td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение ID Личности по ее Имени</td>
    <td>
        <em>http://< host >/persons/< name ></em><br>
        возвратит:<br>
        <em>[{'id': < ID >, 'name': < Name >}]</em>
    </td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение списка всех Сайтов</td>
    <td>
        <em>http://< host >/sites</em><br>
        возвратит:<br>
        <em>[<br>
             {'id': < ID1 >, 'name': < Name_1 >}<br>
             {'id': < ID2 >, 'name': < Name_2 >}<br>
             ...<br>
             {'id': < IDn >, 'name': < Name_n >}<br>
            ]</em>
    </td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение имени Сайта по его ID</td>
    <td>
        <em>http://< host >/sites/< ID ></em><br>
        возвратит:<br>
        <em>[{'id': < ID >, 'name': < Name >}]</em>
    </td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение списка всех Ключевых слов</td>
    <td>
        <em>http://< host >/keywords</em><br>
        возвратит:<br>
        <em>[<br>
              {'id': < ID1 >, 'name': < keyword_1 >, 'person_id': < PersonID_1 >},<br>
              {'id': < ID2 >, 'name': < keyword_2 >, 'person_id': < PersonID_2 >},<br>
              ...<br>
              {'id': < IDn >, 'name': < keyword_n >, 'person_id': < PersonID_n >},<br>
          ]</em>
    </td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение списка всех Ключевых слов Личности PersonID</td>
    <td>
        <em>http://< host >//keywords/person/< PersonID ></em><br>
        возвратит:<br>
        <em>[<br>
              {'id': < ID1 >, 'name': < keyword_1 >, 'person_id': < PersonID >},<br>
              {'id': < ID2 >, 'name': < keyword_2 >, 'person_id': < PersonID >},<br>
              ...<br>
              {'id': < IDn >, 'name': < keyword_n >, 'person_id': < PersonID >},<br>
          ]</em>
    </td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение Ключевого слова по его ID</td>
    <td>
        <em>http://< host >/keywords/< ID ></em><br>
        возвратит:<br>
        <em>[{'id': < ID >, 'name': < keyword >, 'person_id': < PersonID >}]</em>
    </td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение списка всех Пользователей</td>
    <td>
        <em>http://< host >/users/admin/0</em><br>
        возвратит:<br>
        <em>[<br>
              {'id': < ID_1 >, 'login': < Login_1 >, 'name': < name_1>}<br>
              {'id': < ID_2 >, 'login': < Login_2 >, 'name': < name_2>}<br>
              ...<br>
              {'id': < ID_n >, 'login': < Login_n >, 'name': < name_n>}
        </em>
    </td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение списка всех Админов</td>
    <td>
        <em>http://< host >/users/admin/1</em><br>
        возвратит:<br>
        <em>[<br>
              {'id': < ID_1 >, 'login': < Login_1 >, 'name': < name_1>}<br>
              {'id': < ID_2 >, 'login': < Login_2 >, 'name': < name_2>}<br>
              ...<br>
              {'id': < ID_n >, 'login': < Login_n >, 'name': < name_n>}<br>
            ]
        </em>
    </td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение Пользователя или Админа по его ID</td>
    <td>
        <em>http://< host >/users/< ID ></em><br>
        возвратит:<br>
        <em>[ {'id': < ID >, 'login': < Login >, 'name': < name>} ]</em>
    </td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение Пользователя или Админа по его Login</td>
    <td>
        <em>http://< host >/users/< Login ></em><br>
        возвратит:<br>
        <em>[ {'id': < ID >, 'login': < Login >, 'name': < name>} ]</em>
    </td>
  </tr>
  <tr>
    <td>Реализация на клиенте</td>
    <td>Получение количества Личностей в Репозитории</td>
    <td>Получаешь список Личностей, а потом вычисляешь его длину</td>
  </tr>
  <tr>
    <td>Реализация на клиенте</td>
    <td>Получение количества Ключевых слов в Репозитории</td>
    <td>Получаешь список Ключевых слов, а потом вычисляешь его длину</td>
  </tr>
  <tr>
    <td>Реализация на клиенте</td>
    <td>Получение количества Сайтов в Репозитории</td>
    <td>Получаешь список Сайтов, а потом вычисляешь его длину</td>
  </tr>
  <tr>
    <td>Реализация на клиенте</td>
    <td>Получение количества Пользователей в Репозитории</td>
    <td>Получаешь список Пользователей, а потом вычисляешь его длину</td>
  </tr>
  <tr>
    <td>Реализация на клиенте</td>
    <td>Получение количества Админов в Репозитории</td>
    <td>Получаешь список Админов, а потом вычисляешь его длину</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>Создание нового элемента в справочнике Личности</td>
    <td>
        <em>http://< host >/persons/< name ></em><br>
        возвратит:<br>
        <em>< ID ></em>
    </td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>Создание нового элемента в справочнике Ключевые слова для Личности PersonID</td>
    <td>
        <em>http://< host >/keywords/< PersonID >/< keyword ></em><br>
        возвратит:<br>
        <em>< keyword_ID ></em>
    </td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>Создание нового эдемента в справочнике Сайты</td>
    <td>
        <em>http://< host >/sites/< name ></em><br>
        возвратит:<br>
        <em>< ID ></em>
    </td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>Создание нового эдемента в справочнике Пользователи/Админы</td>
    <td>
        <em>http://< host >/users/< login >&< name >&< admin >&< password ></em><br>
        admin:<br>
          1 - админ;<br>
          0 - пользователь<br>
        возвратит:<br>
        <em>< ID ></em>
    </td>
  </tr>
  <tr>
    <td>POST</td>
    <td>Обновление элемента по ID в справочнике Личности</td>
    <td>
        <em>http://< host >/persons/< ID >/< name ></em><br> 
        возвратит:<br>
        <em>null</em>
    </td>
  </tr>
  <tr>
    <td>POST</td>
    <td>Обновление элемента по ID в справочнике Ключевые слова</td>
    <td>
        <em>http://< host >/keywords/< ID >/< PersonID >/< keyword ></em><br> 
        возвратит:<br>
        <em>null</em>
    </td>
  </tr>
  <tr>
    <td>POST</td>
    <td>Обновление элемента по ID в справочнике Сайты</td>
    <td>
        <em>http://< host >/sites/< ID >/< name ></em><br> 
        возвратит:<br>
        <em>null</em>
    </td>
  </tr>
  <tr>
    <td>POST</td>
    <td>Обновление элемента по ID в справочнике Пользователи/Админы</td>
    <td>
        <em>http://< host >/users/< ID >&< name >&< admin ></em><br>
        <em>http://< host >/users/< ID >&< name ></em><br>
        <em>http://< host >/users/< ID >&< admin ></em><br>
        admin:<br>
          1 - админ;<br>
          0 - пользователь<br>
        возвратит:<br>
        <em>null</em>
    </td>
  </tr>
  <tr>
    <td>POST</td>
    <td>Обновление пароля по ID для элемента в справочнике Пользователи/Админы</td>
    <td>
        <em>http://< host >/users/password/< ID >&< password ></em><br>
        возвратит:<br>
        <em>null</em>
    </td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>Удаление элемента по ID в справочнике Личности</td>
    <td>
        <em>http://< host >/persons/< ID ></em><br>
        возвратит:<br>
        <em>null</em>
    </td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>Удаление элемента по ID в справочнике Ключевые слова</td>
    <td>
        <em>http://< host >/keywords/< ID ></em><br>
        возвратит:<br>
        <em>null</em>
    </td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>Удаление элемента по ID в справочнике Сайты</td>
    <td>
        <em>http://< host >/sites/< ID ></em><br>
        возвратит:<br>
        <em>null</em>
    </td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>Удаление элемента по ID в справочнике Пользователи/Админы</td>
    <td>
        <em>http://< host >/users/< ID ></em><br>
        возвратит:<br>
        <em>null</em>
    </td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>Удаление элемента по Login в справочнике Пользователи/Админы</td>
    <td>
        <em>http://< host >/users/< Login ></em><br>
        возвратит:<br>
        <em>null</em>
    </td>
  </tr>
    <td>DELETE</td>
    <td>Удаление всех элементов в справочнике Личности</td>
    <td>
        <em>http://< host >/persons</em><br>
        возвратит:<br>
        <em>null</em>
    </td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>Удаление всех элементов в справочнике Ключевые слова</td>
    <td>
        <em>http://< host >/keywords</em><br>
        возвратит:<br>
        <em>null</em>
    </td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>Удаление всех элементов в справочнике Сайты</td>
    <td>
        <em>http://< host >/sites</em><br>
        возвратит:<br>
        <em>null</em>
    </td>
  </tr>
    <tr>
    <td>DELETE</td>
    <td>Удаление всех админов в справочнике Пользователи/Админы</td>
    <td>
        <em>http://< host >/users/1</em><br>
        возвратит:<br>
        <em>null</em>
    </td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>Удаление всех пользователей (не админов) в справочнике Пользователи/Админы</td>
    <td>
        <em>http://< host >/users/0</em><br>
        возвратит:<br>
        <em>null</em>
    </td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>Удаление всех элементов в справочнике Пользователи/Админы</td>
    <td>
        <em>http://< host >/users</em><br>
        возвратит:<br>
        <em>null</em>
    </td>
  </tr>
</table>

для справки привожу список методов реализации:

    public void AddPerson(Person person);       // добавляем Личность
    Person getPersonById(int id);               // получаем Личность по id
    Person getPersonByname(String name);        // получаем Личность по Имени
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

