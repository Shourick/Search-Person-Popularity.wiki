**API веб-сервиса для пользователя**
***
<table>
  <tr>
    <td width="5%" align="center"><h2>Метод</h2></td>
    <td width="30%" align="center"><h2>Действие</h2></td>  
    <td width="65%" align="center"><h2>Пример</h2></td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение списка всех личностей</td>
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
    <td>Получение списка всех сайтов</td>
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
    <td>Получение количества упоминаний личности PersonID на сайте SiteID</td>
    <td>
        <em>http://< host >/rank/< PersonID >/< SiteID ></em><br>
        возвратит:<br>
        <em>
            [<br>
             {'person': < int:person_id >, 'site': < int:site_id >, 'rank': < int:rank >}<br>
            ]
        </em>
    </td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение количества упоминаний личности PersonID на всех сайтах</td>
    <td>
        <em>http://< host >/rank/< PersonID ></em><br>
        возвратит:<br>
        <em>
            [<br>
             {'person': < int:person_id >, 'site': < int:site_id_1 >, 'rank': < int:rank_1 >},<br>
             {'person': < int:person_id >, 'site': < int:site_id_2 >, 'rank': < int:rank_2 >},<br>
              ...
             {'person': < int:person_id >, 'site': < int:site_id_n >, 'rank': < int:rank_n >}<br>
            ]
        </em>
    </td>
  </tr> 
  <tr>
    <td>GET</td>
    <td>Получение количества упоминаний всех личностей на всех сайтах</td>
    <td>
        <em>http://< host >/rank</em><br>
        возвратит:<br>
        <em>
            [<br>
             {'person': < int:person_id_1 >, 'site': < int:site_id_1 >, 'rank': < int:rank_11 >},<br>
             {'person': < int:person_id_1 >, 'site': < int:site_id_2 >, 'rank': < int:rank_12 >},<br>
              ...
             {'person': < int:person_id_1 >, 'site': < int:site_id_n >, 'rank': < int:rank_1n >},<br>
             {'person': < int:person_id_2 >, 'site': < int:site_id_1 >, 'rank': < int:rank_21 >},<br>
             {'person': < int:person_id_2 >, 'site': < int:site_id_2 >, 'rank': < int:rank_22 >},<br>
              ...
             {'person': < int:person_id_2 >, 'site': < int:site_id_n >, 'rank': < int:rank_2n >},<br>
              ...
             {'person': < int:person_id_m >, 'site': < int:site_id_1 >, 'rank': < int:rank_m1 >},<br>
             {'person': < int:person_id_m >, 'site': < int:site_id_2 >, 'rank': < int:rank_m2 >},<br>
              ...
             {'person': < int:person_id_m >, 'site': < int:site_id_n >, 'rank': < int:rank_mn >}<br>
            ]
        </em>
    </td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение количества страниц, созданных за дату Date, с упоминанием личности PersonID на сайте SiteID</td>
    <td>
        <em>http://< host >/rank/< PersonID >/< SiteID >/< Date ></em><br>
        Date: yyyy-mm-dd<br>
        возвратит:<br>
        <em>
            [<br>
             {'person': < int:person_id >, 'site': < int:site_id >, 'rank': < int:rank >}<br>
            ]
        </em>
    </td>
  </tr>
  <tr>
    <td>GET</td>
    <td>Получение количества страниц, созданных начиная с даты StartDate по дату EndDate, с упоминанием личности PersonID на сайте SiteID</td>
    <td>
        <em>http://< host >/rank/< PersonID >/< SiteID >/< StartDate >&< EndDate ></em><br>
        StartDate, EndDate: yyyy-mm-dd<br>
        возвратит:<br>
        <em>
            [<br>
             {'person': < int:person_id >, 'site': < int:site_id >, 'rank': < int:rank >}<br>
            ]
        </em>
    </td>
  </tr>
</table>
