
***
# Дисклеймер

Описанное справедливо для Manticore Search версии 5.0.2, в других версиях поведение может отличаться, а может и нет.

Для описанного ниже, есть альтернативный способ, он выглядит несколько проще.

> Сделать один real-time индекс:
> - без дублирования полей
> - без хлопот с синхронизацией документов между индексами
> - без проблем с удалением и обновлением документов
> - с возможностью бэкапа: _[Backup and restore](https://manual.manticoresearch.com/dev/Securing_and_compacting_a_table/Backup_and_restore#Backup-and-restore)_ (в версии 5.0.2 вроде ещё нет, но на текущий момент доступно в dev сборках)
> - с возможностью репликации: _[Setting up replication](https://manual.manticoresearch.com/Creating_a_cluster/Setting_up_replication/Setting_up_replication#Setting-up-replication)_

Необходимо:
1. Записывать в real-time индекс тогда же, когда пишете в БД
1. Написать скрипт, который будет вместо стандартного `indexer` наполнять real-time индекс с нуля. 

Однако, **если вы привязаны к необходимости использовать plain индексы**, текст ниже для вас.

***

Ситуация такова: есть база данных чего-то, необходимо реализовать полнотекстовый поиск по этим данным. Для полнотекстового поиска есть готовые движки, Manticore Search, например, воспользуемся: индексируем данные, - поисковик готов.

Конец.

> - Данные постоянно меняются и нужно чтобы попадали в поисковую выдачу сразу.
> - Хорошо, меняем время индексации, не раз в сутки, допустим, а раз в полчаса, если скорость индексации позволяет (она очень шустрая), хоть раз в 10 минут.

Теперь конец.

> - Прям совсем сразу! А то пользователи волнуются, данные внесли аж 5 секунд назад, а в поиске они до сих пор не доступны, они думают что что-то недосохранили.
> - Сразу - сразу? Что же, ожидать индексатора когда он проснётся и изволит проиндексировать - нельзя, надо как-то выкручиваться!

Значит это ещё не конец.

***

# Подготовка 

Начнём издалека, с воспроизведения “исходной ситуации”. Если в двух словах: здесь создаётся база данных и CRUD контроллер для работы с ней.

## Источник данных для индексирования

У нас есть БД, например, PostgreSQL - возьмём [Docker контейнер](https://hub.docker.com/_/postgres):

<details>
  <summary>docker-compose.yaml (postgres)</summary>

```yaml
version: '3.1'

services:

  db:
    image: postgres
    restart: always
    environment:
      POSTGRES_DB: searchdb
      POSTGRES_USER: searchuser
      POSTGRES_PASSWORD: search
    ports:
      - 5432:5432
```
</details>

Если что, на Хабре есть статья на эту тему “[Запускаем PostgreSQL в Docker](https://habr.com/ru/post/578744/)”.

У нас есть какие-то данные. Создадим таблицу:

<details>
  <summary>CREATE TABLE</summary>

```SQL
CREATE TABLE public.news (
    id bigserial NOT NULL,
    post_date date NULL,
    content_text text NULL,
    headline text NULL,
    CONSTRAINT news_pkey PRIMARY KEY (id)
);
```
</details>

Что-то сложное и “продуманное” городить не будем, пусть пример будет максимально простым, нам он нужен лишь потому, что надо с чем-то работать. Пусть это будет одна таблица, с какими-то новостями: с датой публикации, текстом новости и заголовком.

Закинем в таблицу старых новостей:

<details>
  <summary>INSERT</summary>

```SQL
INSERT INTO public.news (id, post_date, content_text, headline)
VALUES(
  nextval('news_id_seq'), 
  '2014-07-29', 
  'В Нижневартовске возбуждено уголовное дело по факту стрельбы пенсионера из костыля. В начале апреля 61-летний мужчина отправился в пенсионный фонд, чтобы оформить документ на оказание социальной помощи. На входе в здание он попытался костылем сбить наледь. После нескольких ударов предмет внезапно выстрелил 13 раз.', 
  'Старик расстрелял пенсионный фонд из костыля'
);
```
</details>

База для примера готова!

## API для управления данными

У нас должен быть CRUD для манипулирования этими данными, создадим контроллер, используем Java, но язык не принципиален:

<details>
  <summary>NewsController</summary>

```Java
@CrossOrigin
@RequestMapping(value = "news")
@RestController
@RequiredArgsConstructor
@FieldDefaults(level = AccessLevel.PRIVATE, makeFinal = true)
public class NewsController {

    NewsService service;

    @GetMapping
    public Page<News> getAllNews(Pageable pageable) {
        return service.getAll(pageable);
    }

    @GetMapping(value = "/{id}")
    public Optional<News> getNews(@PathVariable Long id) {
        return service.getNews(id);
    }

    @PostMapping
    public News addNews(@RequestBody News news) {
        return service.addNews(news);
    }

    @PutMapping(value = "/{id}")
    public News updateNews(
            @PathVariable Long id,
            @RequestBody News news) throws Exception {
        return service.updateNews(id, news);
    }

    @DeleteMapping(value = "/{id}")
    public void deleteNews(@PathVariable Long id) throws Exception {
        service.deleteNews(id);
    }
}
```
</details>

Контроллер просто получает запрос клиента, и передаёт его на выполнение сервису:

<details>
  <summary>NewsService</summary>

```Java
@RequiredArgsConstructor
@FieldDefaults(level = AccessLevel.PRIVATE, makeFinal = true)
@Service("NewsService")
public class NewsService {

    NewsRepository newsRepository;

    public Page<News> getAll(Pageable pageable) {
        return newsRepository.findAll(pageable);
    }

    public Optional<News> getNews(Long id) {
        return newsRepository.findById(id);
    }

    public News addNews(News news) {
        return newsRepository.save(news);
    }

    public News updateNews(Long id, News news) {
        news.setId(id);
        return newsRepository.save(news);
    }

    public void deleteNews(Long id) {
        newsRepository.deleteById(id);
    }
}
```
</details>

Сейчас сервис не делает больше ничего кроме вызова JPA-репозитория:

<details>
  <summary>NewsRepository</summary>

```Java
@Repository("NewsRepository")
public interface NewsRepository extends JpaRepository<News, Long> {
}
```

</details>

Всё это позволяет читать/писать/изменять/удалять сущности соответствующие новости:

<details>
  <summary>News</summary>

```Java
@NoArgsConstructor
@Data
@FieldDefaults(level = AccessLevel.PRIVATE)
@Entity(name = "news")
public class News implements Serializable {

    @Id
    @SequenceGenerator(name = "news_id_seq", sequenceName = "news_id_seq", allocationSize = 1)
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "news_id_seq")
    @Column(name = "id", nullable = false)
    Long id;

    @Column(name = "headline", columnDefinition="text")
    String headline;

    @Column(name = "content_text", columnDefinition="text")
    String content;

    @Column(name = "post_date")
    LocalDate postDate;
}
```
</details>

Всё по классике: Сущность - Репозиторий для взаимодействия с данными базы - Сервис для реализации бизнес логики, которой ещё нет - Контроллер для работы с клиентами.

Сейчас нет ничего связанного с поиском, код из примера есть на GitHub под тегом `crud`: [newsseacher/tree/crud](https://github.com/Tkachenko-Ivan/newsseacher/tree/crud).

Прикрутим поисковик.

# Поиск

Для поиска нам нужен поисковый движок, поставим Manticore.

## Установка Manticore Search

_Подробнее об установке можно прочитать в руководстве [install](https://manticoresearch.com/install)._

Ставить будем из [контейнера](https://hub.docker.com/r/manticoresearch/manticore/), дополним `docker.compose`:

<details>
  <summary>docker-compose.yaml (postgres и manticore)</summary>

```yaml
version: '3.1'

services:

  db:
    image: postgres
    restart: always
    environment:
      POSTGRES_DB: searchdb
      POSTGRES_USER: searchuser
      POSTGRES_PASSWORD: search
    ports:
      - 5432:5432
      
  manticore:
    container_name: manticore
    image: manticoresearch/manticore
    restart: always
    ports:
      - 127.0.0.1:9306:9306
      - 127.0.0.1:9308:9308
    ulimits:
      nproc: 65535
      nofile:
         soft: 65535
         hard: 65535
      memlock:
        soft: -1
        hard: -1  
    volumes:
      - ./manticore:/var/lib/manticore
      - ./manticore.conf:/etc/manticoresearch/manticore.conf
```
</details>

Контейнер запускать ещё рано. Сначала натравим мантикору на наши данные.

## Конфигурация Manticore Search и индексирование данных

Для этого нужно указать параметры подключения в файле `manticore.conf` (обратите внимание на соответствующую строку в `docker.compose` этот файл присутствует в блоке `volumes`). В конфигурации необходим SQL-запрос для получения индексируемых данных - источник, и индекс:

<details>
  <summary>manticore.conf (создание индекса news_sql)</summary>

```
source news_db
{
	type = pgsql
	sql_host = db
	sql_port = 5432
	sql_db = searchdb
	sql_user = searchuser
	sql_pass = search
}

source news_sql: news_db
{	  
	sql_field_string = headline
	sql_field_string = content_text
	
	sql_attr_timestamp = post_date
	
	sql_query = select id, headline, content_text, extract(epoch from post_date) as post_date from news
}

index news_sql 
{
	min_prefix_len = 2
    
	html_index_attrs = img=alt,title; a=title;
	html_strip = 1
	
	source = news_sql
	path = /var/lib/manticore/data/news_sql
	morphology = lemmatize_ru_all
}
```
</details>

Весь файл конфигурации можно посмотреть на GitHub Gist: [manticore-simple.conf](https://gist.github.com/Tkachenko-Ivan/9c8f8b5f98c80f902905b618878486ad#file-manticore-simple-conf)

_Подробнее смотрите руководство:_
* _о индексах: [Plain Index](https://manual.manticoresearch.com/Creating_an_index/Local_indexes/Plain_index)_
* _о подключении к БД: [Fetching from databases](https://manual.manticoresearch.com/Fetching%20from%20databases)_
* _о настройке индекса: [Indexing fetched data](https://manual.manticoresearch.com/Adding_data_from_external_storages/Fetching_from_databases/Indexing_fetched_data)_
* _о индексировании: [Plain indexes creation](https://manual.manticoresearch.com/Adding_data_from_external_storages/Plain_indexes_creation)_

Обратите внимание на работу с датой, её надо хранить как целое число _(см. [sql_attr_timestamp](https://manual.manticoresearch.com/Adding_data_from_external_storages/Fetching_from_databases/Indexing_fetched_data#sql_attr_timestamp))_.

В конфигурации присутствует строка `html_index_attrs = img=alt,title; a=title;` это позволяет индексировать html страницы, _подробнее смотрите в руководстве [Advanced HTML tokenization](https://manual.manticoresearch.com/Creating_an_index/NLP_and_tokenization/Advanced_HTML_tokenization)_.

Теперь контейнер можно запускать. После запуска начните индексирование, например командой:

```
docker exec manticore gosu manticore indexer --all --rotate
```

<details>
  <summary>indexer --all --rotate</summary>

Если всё прошло без ошибок, то мы увидим что-то наподобии:

```
Manticore 5.0.2 348514c86@220530 dev
Copyright (c) 2001-2016, Andrew Aksyonoff
Copyright (c) 2008-2016, Sphinx Technologies Inc (http://sphinxsearch.com)
Copyright (c) 2017-2022, Manticore Software LTD (https://manticoresearch.com)

using config file '/etc/manticoresearch/manticore.conf'...
indexing index 'news_sql'...
WARNING: index 'news_sql': dict=keywords and prefixes and morphology enabled, forcing index_exact_words=1
collected 1 docs, 0.0 MB
creating lookup: 0.0 Kdocs, 100.0% done
sorted 0.0 Mhits, 100.0% done
total 1 docs, 660 bytes
total 0.110 sec, 5955 bytes/sec, 9.02 docs/sec
total 80 reads, 0.002 sec, 120.1 kb/call avg, 0.0 msec/call avg
total 17 writes, 0.004 sec, 0.4 kb/call avg, 0.2 msec/call avg
rotating indices: successfully sent SIGHUP to searchd (pid=1).
```

В папке `./manticore/data` должны появиться файлы индекса, если они имеют постфикс `.new` - перезапустите контейнер с помощью команды `docker restart manticore`.

</details>

Мы можем обратиться прямо к мантикоре по http _(см. [HTTP](https://manual.manticoresearch.com/Connecting_to_the_server/HTTP))_, для этого в конфигурационном файле должен присутствовать `listen = 9308:http`. Сейчас у нас есть только один индекс `news_sql` давайте выполним в нём поиск по слову "костыль", чтобы убедиться что всё работает. Для этого достаточно выполнить GET запрос:

```bash
curl --location --request GET 'localhost:9308/sql?query=select * from news_sql where match('\''костыль'\'')'
```

<details>
  <summary>Response (поиск по индексу news_sql)</summary>

```json
{
    "took": 0,
    "timed_out": false,
    "hits": {
        "total": 1,
        "total_relation": "eq",
        "hits": [
            {
                "_id": "1",
                "_score": 2500,
                "_source": {
                    "headline": "Старик расстрелял пенсионный фонд из костыля",
                    "content_text": "В Нижневартовске возбуждено уголовное дело по факту стрельбы пенсионера из костыля. В начале апреля 61-летний мужчина отправился в пенсионный фонд, чтобы оформить документ на оказание социальной помощи. На входе в здание он попытался костылем сбить наледь. После нескольких ударов предмет внезапно выстрелил 13 раз.",
                    "post_date": 1406592000
                }
            }
        ]
    }
}
```
</details>

Поиск работает!

## API для поиска

Если открыт соответствующий порт, а у нас в `manticore.conf` он открыт: `listen = 9308:http`, то клиентское приложение может само обращаться к мантикоре для поиска. Но мы этого не хотим, пусть клиент взаимодействует с API, а уже API решает как и куда следует обращаться.

В контроллере будем реализовывать метод поиска.

### Подключение к Manticore Search

В первую очередь создадим из java приложения подключение к поисковому движку, помимо http мы можем работать с движком как с MySQL базой _(см. [MySQL protocol](https://manual.manticoresearch.com/Connecting_to_the_server/MySQL_protocol))_, для этого в `manticore.conf` присутствует строка `listen = 9306:mysql41`. То есть, ничего не мешает нам работать с мантикорой, через `JdbcTemplate`.

Для начала подключим в _pom.xml_ соответствующую зависимость.

<details>
  <summary>dependency в pom.xml</summary>

```xml
<dependency>
  <groupId>mysql</groupId>
  <artifactId>mysql-connector-java</artifactId>
  <version>8.0.23</version>
</dependency>
```
</details>

Если вы пишите на Java то можете обратить внимание на библиотеку [manticoresearch-java](https://github.com/manticoresoftware/manticoresearch-java).

Теперь зададим в `application.properties` параметры подключения к Manticore, как в MySQL базе:


<details>
  <summary>application.properties</summary>

```properties
manticore.url=jdbc:mysql://localhost:9306/?characterEncoding=utf8
manticore.driver-class-name=com.mysql.cj.jdbc.Driver
```
</details>

Создадим bean для `JdbcTemplate`:

<details>
  <summary>Bean JdbcTemplate для подключения к Manticore</summary>

```Java
@Bean
@Qualifier("manticore")
public JdbcTemplate manticoreJdbcTemplate(
            @Value("${manticore.url}") String url,
            @Value("${manticore.driver-class-name}") String driver) {
    DriverManagerDataSource ds = new DriverManagerDataSource();
    ds.setUrl(url);
    ds.setDriverClassName(driver);

    return new JdbcTemplate(ds);
}
```
</details>

### Использование Manticore Search в приложении

`JdbcTemplate` у нас есть, применим его в сервисе `NewsService`:

```Java
@Qualifier("manticore")
@Autowired
private JdbcTemplate manticoreJdbcTemplate;
```

Реализуем метод для поиска:

<details>
  <summary>Метод find в NewsService</summary>

```Java
public List<News> find(String searchText) {
    String sql
            = """
            SELECT * 
            FROM news_sql
            WHERE match (?) 
            ORDER BY weight() desc 
            """;
    List<News> result = manticoreJdbcTemplate.query(sql, (rs, rowNum) -> {
        try {
            News news = new News();
            news.setId(rs.getLong("id"));
            news.setHeadline(rs.getString("headline"));
            news.setContent(rs.getString("content_text"));
            LocalDate date = Instant
                    .ofEpochMilli(rs.getLong("post_date") * 1000)
                    .atZone(ZoneId.systemDefault())
                    .toLocalDate();
            news.setPostDate(date);
            return news;
        } catch (SQLException ex) {
            return null;
        }
    }, searchText);
    return result;
}
```
</details>

Поисковый запрос пользователя мы заворачиваем в SQL, который будет исполнен поисковым движком. Получив результат мапим сущности - это и есть ответ.

_Подробнее о поиске можно узнать в руководстве: [Searching](https://manual.manticoresearch.com/Searching)._

Теперь можем использовать сервис в контроллере:

<details>
  <summary>Метод find в NewsController</summary> 

```Java
@GetMapping(value = "find")
public List<News> find(@RequestParam String text) {
    return service.find(text);
}
```
</details>

Всякие украшательства, в духе сортировки и пагинации поисковой выдачи - отложим.

Сейчас наш CRUD контроллер дополнился методом поиска, который принимает с клиента поисковый запрос, сервис формирует SQL-запрос для Manticore, и обрабатывает полученный результат. В этом примере поисковик знает абсолютно все поля, которые мы храним в БД, поэтому мы мапим ответ клиенту сразу из ответа Manticore, - не обращаемся к БД дополнительно. В противном случае мы можем запросить только идентификаторы, и уже по идентификаторам запросить всё необходимое из БД.

## Обновление индекса по расписанию

Ранее мы вручную запустили индексирование и построили поисковый индекс.  По мере наполнения таблицы данными, индекс будет устаревать. Постоянно запускать руками переиндексирование неудобно, необходимо создать задачу, которая по расписанию будет обновлять индекс, например через `crontab`:

```bash
0 1 * * * docker exec -t manticore gosu manticore indexer --all --rotate  >> /var/log/manticore_indexer.log 2>&1
```

Теперь ежедневно, в час ночи, когда город засыпает, просыпается задача, и индекс будет актуализироваться.

## Подитог

В первом приближении поисковик готов, у нас есть: 
* контроллер для управления данными; 
* полнотекстовый движок, который данные индексирует, и с заданной периодичностью перестраивает индекс;
* метод поиска в контроллере;

Код опять же, есть на GitHub под тегом `simple-find`: [newsseacher/tree/simple-find](https://github.com/Tkachenko-Ivan/newsseacher/tree/simple-find).

# Поиск в реальном времени

А теперь наконец перейдём, к реализации поставленной изначально задачи, - тому как сделать чтобы поиск был доступен прямо сразу:
* внесли данные - и вот они уже в индексе, не дожидаясь когда индексатор запустится по расписанию,
* обновили данные, и вот поиск по старому значению не работает, а по новому - запросто, и опять ни какого часа Ч не ждём, 
* удалили данные - и поисковый индекс их тоже игнорирует, а не записи призраки которых в БД нет в индексе застряли до обновления.

К счастью движок поддерживает real-time индексы _(см. [Real-time index](https://manual.manticoresearch.com/Creating_an_index/Local_indexes/Real-time_index))_. Создадим такой:

<details>
  <summary>manticore.conf (Real Time индекс news_rt)</summary> 

```
index news_rt
{
    type = rt

    html_index_attrs = img=alt,title; a=title;
    html_strip = 1

    rt_field = find_headline
    rt_field = find_content_text

    rt_attr_string = headline
    rt_attr_string = content_text
    rt_attr_timestamp = post_date

    path = /var/lib/manticore/data/news_rt
    morphology = lemmatize_ru_all
}
```
</details>

Обратите внимание на отличия:
* во-первых, появилось указание на то что это real-time индекс `type = rt`,
* во-вторых, исчезло поле source, а значит все поля теперь перечислены прямо в индексе,
* в-третьих, мы должны продублировать поля по которым осуществляем полнотекстовый поиск, один раз как `rt_field` - по ним и происходит поиск, и второй раз как `rt_attr` - они возвращаются как атрибуты найденного объекта.

_О настройке RT-индекса в руководстве см.: [Real-time index settings](https://manual.manticoresearch.com/Creating_an_index/Local_indexes/Plain_and_real-time_index_settings#Real-time-index-settings:)._

Выполните `docker restart manticore`, иначе вам грозит исключение: `unknown local index(es) 'news_rt' in search request`.

Теперь, у нас есть real-time индекс, и все изменения будут учитываться в нём.

Разберём как с ним работать. Начнём со вставки - она проще.

## Вставка

Чтение мы выполняем с помощью `SELECT`, вставку же можем осуществить с помощью `INSERT`, где в качестве имени таблицы используется имя индекса. Мы вставляем в rt-индекс, т.е. `news_rt`.

Соберём SQL запрос на вставку и выполним всё тем же, `JdbcTemplate`: 


<details>
  <summary>Метод addNews в NewsService</summary> 

```Java
@Transactional
public News addNews(News news) {
	// Сохранение в хранилище
	News n = newsRepository.save(news);
	// Вставка в поисковый индекс
	insertToIndex(n);

	return n;
}

private void insertToIndex(News news) {
	try {
		String sql = """
				 INSERT INTO news_rt (id, find_headline, find_content_text, headline, content_text, post_date)
				 VALUES (?,?,?,?,?,?)      
				 """;
		Long seconds = null;
		if (news.getPostDate() != null) {
			seconds = news.getPostDate().toEpochSecond(LocalTime.NOON, ZoneOffset.MIN);
		}
		manticoreJdbcTemplate.update(sql, news.getId(), news.getHeadline(), news.getContent(), news.getHeadline(), news.getContent(), seconds);
	} catch (DataAccessException ex) {
		logger.error(ex.getMessage());
	}
}
```
</details>

Названия колонок должны быть аналогичны тем, что объявлены в `manticore.conf`! Идентификатор мы не объявляем, но он незримо присутствует всегда. Напрямую в индекс `news_sql` вставлять нельзя, поймаем исключение: `index 'news_sql' absent, or does not support INSERT`.

Диаграмма последовательностей для вставки записи:
![UML. Диаграмма последовательностей для вставки записи](https://user-images.githubusercontent.com/10295935/211530466-35d72c4d-df92-4329-a1dd-ab3cf9a18f41.png)

Выполняем вставку через API:

<details>
  <summary>curl на вставку записи через API</summary> 

```bash
curl -X 'POST' \
  'http://localhost:8050/news-seacher/news' \
  -H 'accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
  "headline": "Потерявшийся в горах американец не отвечал спасателям, потому что они звонили с незнакомого номера",
  "content": "Житель американского штата Колорадо не отвечал на звонки спасателей после того, как пошел в поход на самую высокую в штате гору Эберт и заблудился. Как сообщают местные СМИ, человек не брал трубку, так как ему звонили с незнакомого номера. В итоге он выбрался без посторонней помощи.",
  "postDate": "2021-10-26"
}
'
```
</details>

Обратимся к поисковому real-time индексу, по `http`, например через Postman, как мы это уже делали ранее с индексом `news_sql`, чтобы убедиться что запись появилась.

```bash
curl --location --request GET 'localhost:9308/sql?query=select * from news_rt'
```

<details>
  <summary>Response (записи из индекса news_rt)</summary> 

```json
{
    "took": 0,
    "timed_out": false,
    "hits": {
        "total": 1,
        "total_relation": "eq",
        "hits": [
            {
                "_id": "2",
                "_score": 1,
                "_source": {
                    "post_date": 1635314400,
                    "headline": "Потерявшийся в горах американец не отвечал спасателям, потому что они звонили с незнакомого номера",
                    "content_text": "Житель американского штата Колорадо не отвечал на звонки спасателей после того, как пошел в поход на самую высокую в штате гору Эберт и заблудился. Как сообщают местные СМИ, человек не брал трубку, так как ему звонили с незнакомого номера. В итоге он выбрался без посторонней помощи.",
                    "find_headline": "Потерявшийся в горах американец не отвечал спасателям, потому что они звонили с незнакомого номера",
                    "find_content_text": "Житель американского штата Колорадо не отвечал на звонки спасателей после того, как пошел в поход на самую высокую в штате гору Эберт и заблудился. Как сообщают местные СМИ, человек не брал трубку, так как ему звонили с незнакомого номера. В итоге он выбрался без посторонней помощи."
                }
            }
        ]
    }
}
```
</details>

И если что-то находит - значит у нас получилось! Данные, которые мы только что добавили в базу, сразу же доступны для поиска.

## Поиск

И так у нас есть два индекса, один real-time для поиска по данным появившимся с момента последней индексации, и второй - по проиндексированным из БД данным.

Теперь нам нужно искать сразу в двух индексах, вызывать их поочерёдно из API - идея плохая. К счастью есть элегантное решение: когда два индекса слишком много - нужно создать третий.

И третьим будет распределённый индекс. Этакий индекс всевластия:

<details>
  <summary>manticore.conf (распределённый индекс news)</summary> 

```
index news
{
	type = distributed
	local = news_sql
	local = news_rt
}
```
</details>

Нужно обратить внимание на `type = distributed` и на то что он включает в себя два других, через некий `local`.

_О распределённых индексах смотрите в руководстве: [Creating a distributed index](https://manual.manticoresearch.com/Creating_an_index/Creating_a_distributed_index/Creating_a_distributed_index)._

Не забудьте перезапустить контейнер с мантикорой после изменения конфигурации. Теперь в методе поиска в сервисе меняем `news_sql` на `news` и всё готово, почти.

Заметьте одну фишку, если мы ищем по `news_sql`, например все записи, у нас их не так уж и много:

```bash
curl --location --request GET 'localhost:9308/sql?query=select * from news_sql'
```

то в ответе мы получим новость про старика:

<details>
  <summary>Response (записи из индекса news_sql)</summary> 

```json
{
    "took": 0,
    "timed_out": false,
    "hits": {
        "total": 1,
        "total_relation": "eq",
        "hits": [
            {
                "_id": "1",
                "_score": 1,
                "_source": {
                    "headline": "Старик расстрелял пенсионный фонд из костыля",
                    "content_text": "В Нижневартовске возбуждено уголовное дело по факту стрельбы пенсионера из костыля. В начале апреля 61-летний мужчина отправился в пенсионный фонд, чтобы оформить документ на оказание социальной помощи. На входе в здание он попытался костылем сбить наледь. После нескольких ударов предмет внезапно выстрелил 13 раз.",
                    "post_date": 1406592000
                }
            }
        ]
    }
}
```
</details>

Если мы ищем по real-time индексу `news_rt`, то в ответе получим новость про американца:

<details>
  <summary>Response (записи из индекса news_rt)</summary> 

```json
{
    "took": 0,
    "timed_out": false,
    "hits": {
        "total": 1,
        "total_relation": "eq",
        "hits": [
            {
                "_id": "2",
                "_score": 1,
                "_source": {
                    "post_date": 1635314400,
                    "headline": "Потерявшийся в горах американец не отвечал спасателям, потому что они звонили с незнакомого номера",
                    "content_text": "Житель американского штата Колорадо не отвечал на звонки спасателей после того, как пошел в поход на самую высокую в штате гору Эберт и заблудился. Как сообщают местные СМИ, человек не брал трубку, так как ему звонили с незнакомого номера. В итоге он выбрался без посторонней помощи.",
                    "find_headline": "Потерявшийся в горах американец не отвечал спасателям, потому что они звонили с незнакомого номера",
                    "find_content_text": "Житель американского штата Колорадо не отвечал на звонки спасателей после того, как пошел в поход на самую высокую в штате гору Эберт и заблудился. Как сообщают местные СМИ, человек не брал трубку, так как ему звонили с незнакомого номера. В итоге он выбрался без посторонней помощи."
                }
            }
        ]
    }
}
```
</details>

Здесь некрасивое дублирование: `headline` и `find_headline`, `content_text` и `find_content_text`.

Но если мы ищем по распределённому индексу `news`, то получим однообразный ответ, с обеими новостями и без дублирования полей, всё прям как и должно быть:

<details>
  <summary>Response (записи из индекса news)</summary> 

```json
{
    "took": 0,
    "timed_out": false,
    "hits": {
        "total": 2,
        "total_relation": "eq",
        "hits": [
            {
                "_id": "2",
                "_score": 1,
                "_source": {
                    "headline": "Потерявшийся в горах американец не отвечал спасателям, потому что они звонили с незнакомого номера",
                    "content_text": "Житель американского штата Колорадо не отвечал на звонки спасателей после того, как пошел в поход на самую высокую в штате гору Эберт и заблудился. Как сообщают местные СМИ, человек не брал трубку, так как ему звонили с незнакомого номера. В итоге он выбрался без посторонней помощи.",
                    "post_date": 1635314400
                }
            },
            {
                "_id": "1",
                "_score": 1,
                "_source": {
                    "headline": "Старик расстрелял пенсионный фонд из костыля",
                    "content_text": "В Нижневартовске возбуждено уголовное дело по факту стрельбы пенсионера из костыля. В начале апреля 61-летний мужчина отправился в пенсионный фонд, чтобы оформить документ на оказание социальной помощи. На входе в здание он попытался костылем сбить наледь. После нескольких ударов предмет внезапно выстрелил 13 раз.",
                    "post_date": 1406592000
                }
            }
        ]
    }
}
```
</details>

Это то ради чего мы пошли на всякие дублирования данных `rt_field` и `rt_attr_string` в конфигурации rt-индекса, без них мы получили бы при запросе по `news` пустые значения в новости про американца:

<details>
  <summary>Response (записи из news если в news_rt нет избыточности полей)</summary> 

```json
{
    "took": 0,
    "timed_out": false,
    "hits": {
        "total": 2,
        "total_relation": "eq",
        "hits": [
            {
                "_id": "2",
                "_score": 1,
                "_source": {
                    "headline": "",
                    "content_text": "",
                    "post_date": 1635314400
                }
            },
            {
                "_id": "1",
                "_score": 1,
                "_source": {
                    "headline": "Старик расстрелял пенсионный фонд из костыля",
                    "content_text": "В Нижневартовске возбуждено уголовное дело по факту стрельбы пенсионера из костыля. В начале апреля 61-летний мужчина отправился в пенсионный фонд, чтобы оформить документ на оказание социальной помощи. На входе в здание он попытался костылем сбить наледь. После нескольких ударов предмет внезапно выстрелил 13 раз.",
                    "post_date": 1406592000
                }
            }
        ]
    }
}
```
</details>

Вот такие пироги с котятами.

## Очистка индекса по расписанию

Сейчас мы реализовали вставку данных в Real Time индекс, поэтому мы сможем выполнять по ним поиск не дожидаясь индексирования по расписанию. Однако в какой-то момент основной индекс наконец будет перестроен, и все актуальные данные из базы попадут в него. Необходимость хранить их в Real Time индексе отпадёт.

Его необходимо очищать, чтобы не накапливать в нём мусор. Используем для этого TRUNCATE TABLE _(см. [Emptying an index](https://manual.manticoresearch.com/Emptying_an_index))_. Очистку необходимо проводить по расписанию ровно тогда же, когда перестраивается основной. Очистить можно по http:

```bash
curl --location --request POST 'localhost:9308/sql?mode=raw&query=TRUNCATE TABLE news_rt '
```

Не забудьте добавить её в расписание.

## Обновление

С обновлением сложнее. Здесь не всё так однозначно, появляется три ситуации:

1. Обновляемые данные не были ранее проиндексированы, т.е. находятся в `news_rt`. Означает что их сначала вставили, - они появились в `news_rt`, и тут же нужно их обновить, например нашли ошибки, или просто переписали текст.
1. Обновляемые данные ранее уже были проиндексированы, т.е. находятся в индексе `news_sql`. Теперь их актуализируют в БД, и нужно актуализировать поисковый индекс, изменять мы можем только Real Time индекс - его и актуализируем.
1. Данные находятся и в индексе `news_sql` и в `news_rt`. Это тот случай, когда давно существующие (настолько что уже прошли индексацию) данные обновили, - появилась запись в `news_rt`, и их обновляют ещё раз. Индекс `news_rt` должен содержать последнее актуальное состояние.

Формально всё сводится к проверке есть ли эти данные в `news_rt` или нет. Если есть - их надо обновить, если нет - их надо вставить.

<details>
  <summary>Метод updateNews в NewsService</summary> 

```Java
@Transactional
public News updateNews(Long id, News news) {
	news.setId(id);
	News n = newsRepository.save(news);

	if (containsInIndex(id)) {
		// Измение
		updateInIndex(n);
	} else {
		// Вставка
		insertToIndex(n);
	}

	return n;
}

private void updateInIndex(News news) {
	String sql = """
				 UPDATE news_rt
				 SET find_headline = ?, find_content_text = ?, headline = ?, content_text = ?, post_date = ?
				 WHERE id = ?   
				 """;
	Long seconds = null;
	if (news.getPostDate() != null) {
		seconds = news.getPostDate().toEpochSecond(LocalTime.NOON, ZoneOffset.MIN);
	}
	manticoreJdbcTemplate.update(sql, news.getHeadline(), news.getContent(), news.getHeadline(), news.getContent(), seconds, news.getId());
}

private boolean containsInIndex(long id) {
	String sql = "SELECT count(*) FROM news_rt WHERE id = ?";
	Integer count = manticoreJdbcTemplate.queryForObject(sql, Integer.class, id);
	return count > 0;
}
```
</details>

Проверять будем по идентификатору (метод `containsInIndex`), он есть у нас. Если нашли - обновляем, метод `updateInIndex` _(см. [Updating documents](https://manual.manticoresearch.com/Updating_documents/UPDATE))_.

Давайте попробуем. Сейчас в `news_rt` новость: "Потерявшийся в горах американец не отвечал спасателям, потому что они звонили с незнакомого номера", а в `news_sql`: "Старик расстрелял пенсионный фонд из костыля". Узнаем какой у последней `id` и обновим через API:

<details>
  <summary>curl на обновление записи через API</summary> 

```bash
curl -X 'PUT' \
  'http://localhost:8050/news-seacher/news/1' \
  -H 'accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
  "headline": "В Сочи произошла массовая драка строителей из-за грязных носков",
  "content": "На стройке в спортивно-туристическом комплексе «Горная карусель» на Красной Поляне 5 ноября около 240 работников подрались.",
  "postDate": "2012-11-07"
}'
```
</details>

В базе данных - новость обновилась. В `news_sql` ничего не поменялось (и не планировалось), а в `news_rt` появилась новая запись. Всё как по маслу. Записи в `news_rt` не было, она вставилась, - всё как при создании новой, тот же самый `INSERT` в тот же самый индекс, ничего нового.

<details>
  <summary>Response (записи из индекса news_rt)</summary> 

```json
{
    "took": 0,
    "timed_out": false,
    "hits": {
        "total": 2,
        "total_relation": "eq",
        "hits": [
            {
                "_id": "1",
                "_score": 1,
                "_source": {
                    "post_date": 1352354400,
                    "headline": "В Сочи произошла массовая драка строителей из-за грязных носков",
                    "content_text": "На стройке в спортивно-туристическом комплексе «Горная карусель» на Красной Поляне 5 ноября около 240 работников подрались.",
                    "find_headline": "В Сочи произошла массовая драка строителей из-за грязных носков",
                    "find_content_text": "На стройке в спортивно-туристическом комплексе «Горная карусель» на Красной Поляне 5 ноября около 240 работников подрались."
                }
            },
            {
                "_id": "2",
                "_score": 1,
                "_source": {
                    "post_date": 1635314400,
                    "headline": "Потерявшийся в горах американец не отвечал спасателям, потому что они звонили с незнакомого номера",
                    "content_text": "Житель американского штата Колорадо не отвечал на звонки спасателей после того, как пошел в поход на самую высокую в штате гору Эберт и заблудился. Как сообщают местные СМИ, человек не брал трубку, так как ему звонили с незнакомого номера. В итоге он выбрался без посторонней помощи.",
                    "find_headline": "Потерявшийся в горах американец не отвечал спасателям, потому что они звонили с незнакомого номера",
                    "find_content_text": "Житель американского штата Колорадо не отвечал на звонки спасателей после того, как пошел в поход на самую высокую в штате гору Эберт и заблудился. Как сообщают местные СМИ, человек не брал трубку, так как ему звонили с незнакомого номера. В итоге он выбрался без посторонней помощи."
                }
            }
        ]
    }
}
```
</details>

Немного её дополним грязными носками:

<details>
  <summary>curl на повторное обновление записи через API</summary> 

```bash
curl -X 'PUT' \
  'http://localhost:8050/news-seacher/news/1' \
  -H 'accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
  "headline": "В Сочи произошла массовая драка строителей из-за грязных носков",
  "content": "На стройке в спортивно-туристическом комплексе «Горная карусель» на Красной Поляне 5 ноября около 240 работников подрались из-за грязных носков.",
  "postDate": "2012-11-07"
}'
```
</details>

Теперь аналогичная запись в `news_rt` есть, надо её обновить. Сработает `UPDATE`. И получим ошибку: `index news_rt: attribute 'find_headline' not found`.

Что такое? Опять не слава Богу? В чём дело?

Вопросов больше чем ответов. Для обновления нужно сначала удалить из RT-индекса, а потом вставлять.

<details>
  <summary>Метод updateNews в NewsService (правильный)</summary> 

```Java
@Transactional
public News updateNews(Long id, News news) {
	news.setId(id);
	News n = newsRepository.save(news);

	if (containsInIndex(id)) {
		deleteFromIndex(id);
	}
	insertToIndex(n);

	return n;
}

private void deleteFromIndex(long id) {
	try {
		String sql = "DELETE FROM news_rt WHERE id = ?";
		manticoreJdbcTemplate.update(sql, id);
	} catch (DataAccessException ex) {
		logger.error(ex.getMessage());
	}
}

private boolean containsInIndex(long id) {
	String sql = "SELECT count(*) FROM news_rt WHERE id = ?";
	Integer count = manticoreJdbcTemplate.queryForObject(sql, Integer.class, id);
	return count > 0;
}
```
</details>

В некотором смысле стало даже чуть проще: мы проверяем RT-индекс на наличие записи, и если есть - удаляем. А затем идёт вставка независимо от результата проверки. Метод `updateInIndex` - не нужен, если создали можете смело удалять - не пригодится.

Пробуем ещё раз, через API конечно же. Всё нормально, `news_rt` содержит две записи:

<details>
  <summary>Response (записи из индекса news_rt)</summary> 

```json
{
    "took": 0,
    "timed_out": false,
    "hits": {
        "total": 2,
        "total_relation": "eq",
        "hits": [
            {
                "_id": "1",
                "_score": 1,
                "_source": {
                    "post_date": 1352354400,
                    "headline": "В Сочи произошла массовая драка строителей из-за грязных носков",
                    "content_text": "На стройке в спортивно-туристическом комплексе «Горная карусель» на Красной Поляне 5 ноября около 240 работников подрались из-за грязных носков.",
                    "find_headline": "В Сочи произошла массовая драка строителей из-за грязных носков",
                    "find_content_text": "На стройке в спортивно-туристическом комплексе «Горная карусель» на Красной Поляне 5 ноября около 240 работников подрались из-за грязных носков."
                }
            },
            {
                "_id": "2",
                "_score": 1,
                "_source": {
                    "post_date": 1635314400,
                    "headline": "Потерявшийся в горах американец не отвечал спасателям, потому что они звонили с незнакомого номера",
                    "content_text": "Житель американского штата Колорадо не отвечал на звонки спасателей после того, как пошел в поход на самую высокую в штате гору Эберт и заблудился. Как сообщают местные СМИ, человек не брал трубку, так как ему звонили с незнакомого номера. В итоге он выбрался без посторонней помощи.",
                    "find_headline": "Потерявшийся в горах американец не отвечал спасателям, потому что они звонили с незнакомого номера",
                    "find_content_text": "Житель американского штата Колорадо не отвечал на звонки спасателей после того, как пошел в поход на самую высокую в штате гору Эберт и заблудился. Как сообщают местные СМИ, человек не брал трубку, так как ему звонили с незнакомого номера. В итоге он выбрался без посторонней помощи."
                }
            }
        ]
    }
}
```
</details>

Индекс `news_sql` содержит по прежнему старую запись про старика:

<details>
  <summary>Response (записи из индекса news_sql)</summary> 

```json
{
    "took": 0,
    "timed_out": false,
    "hits": {
        "total": 1,
        "total_relation": "eq",
        "hits": [
            {
                "_id": "1",
                "_score": 1,
                "_source": {
                    "headline": "Старик расстрелял пенсионный фонд из костыля",
                    "content_text": "В Нижневартовске возбуждено уголовное дело по факту стрельбы пенсионера из костыля. В начале апреля 61-летний мужчина отправился в пенсионный фонд, чтобы оформить документ на оказание социальной помощи. На входе в здание он попытался костылем сбить наледь. После нескольких ударов предмет внезапно выстрелил 13 раз.",
                    "post_date": 1406592000
                }
            }
        ]
    }
}
```
</details>

База содержит обновленную запись.

Внимание вопрос: что содержит распределённый индекс `news`? В нём всё правильно:

<details>
  <summary>Response (записи из индекса news)</summary> 

```json
{
    "took": 0,
    "timed_out": false,
    "hits": {
        "total": 2,
        "total_relation": "eq",
        "hits": [
            {
                "_id": "2",
                "_score": 1,
                "_source": {
                    "headline": "Потерявшийся в горах американец не отвечал спасателям, потому что они звонили с незнакомого номера",
                    "content_text": "Житель американского штата Колорадо не отвечал на звонки спасателей после того, как пошел в поход на самую высокую в штате гору Эберт и заблудился. Как сообщают местные СМИ, человек не брал трубку, так как ему звонили с незнакомого номера. В итоге он выбрался без посторонней помощи.",
                    "post_date": 1635314400
                }
            },
            {
                "_id": "1",
                "_score": 1,
                "_source": {
                    "headline": "В Сочи произошла массовая драка строителей из-за грязных носков",
                    "content_text": "На стройке в спортивно-туристическом комплексе «Горная карусель» на Красной Поляне 5 ноября около 240 работников подрались из-за грязных носков.",
                    "post_date": 1352354400
                }
            }
        ]
    }
}
```
</details>

Под `id: 1` обновлённая запись из `news_rt`, а не старая запись из `news_sql`.

Всё благодаря тому что идентификаторы совпали. И тому что мы указали в конфигурации распределённого индекса news сначала `news_sql`, а потом `news_rt` - кто последний тот и папа. Произошло **перекрытие** данных.

Но рано радоваться, осталась ещё одна проблема: если мы сделаем поиск по слову “старик”, мы получим ту новость что хранится в `news_sql`:

```bash
curl --location --request GET 'localhost:9308/sql?query=select * from news where match ('\''старик'\'')'
```

<details>
  <summary>Response (поиск в индексе news по слову "старик")</summary> 

```json
{
    "took": 2,
    "timed_out": false,
    "hits": {
        "total": 1,
        "total_relation": "eq",
        "hits": [
            {
                "_id": "1",
                "_score": 1500,
                "_source": {
                    "headline": "Старик расстрелял пенсионный фонд из костыля",
                    "content_text": "В Нижневартовске возбуждено уголовное дело по факту стрельбы пенсионера из костыля. В начале апреля 61-летний мужчина отправился в пенсионный фонд, чтобы оформить документ на оказание социальной помощи. На входе в здание он попытался костылем сбить наледь. После нескольких ударов предмет внезапно выстрелил 13 раз.",
                    "post_date": 1406592000
                }
            }
        ]
    }
}
```
</details>

Если мы сделаем поиск по слову “носки”, то найдём то что хранится в индексе `news_rt`:

```bash
curl --location --request GET 'localhost:9308/sql?query=select * from news where match ('\''носки'\'')'
```

<details>
  <summary>Response (поиск в индексе news по слову "носки")</summary> 

```json
{
    "took": 0,
    "timed_out": false,
    "hits": {
        "total": 1,
        "total_relation": "eq",
        "hits": [
            {
                "_id": "1",
                "_score": 2565,
                "_source": {
                    "post_date": 1352354400,
                    "headline": "В Сочи произошла массовая драка строителей из-за грязных носков",
                    "content_text": "На стройке в спортивно-туристическом комплексе «Горная карусель» на Красной Поляне 5 ноября около 240 работников подрались из-за грязных носков.",
                    "find_headline": "В Сочи произошла массовая драка строителей из-за грязных носков",
                    "find_content_text": "На стройке в спортивно-туристическом комплексе «Горная карусель» на Красной Поляне 5 ноября около 240 работников подрались из-за грязных носков."
                }
            }
        ]
    }
}
```
</details>

Мы находим и новую запись и старую. Идентификатор остаётся одним и тем же. Полтергейст какой-то. Запомните эту проблему, мы к ней ещё вернёмся, чтобы окончательно её добить.

## Удаление

Удалять из индекса `news_sql` мы не можем, ибо опять получим исключение: `index not available, or does not support DELETE`.

Удалять из RT-индекса проблем нет _(см. [Deleting documents](https://manual.manticoresearch.com/Deleting_documents))_, если записи нет в `news_sql` индексе, то мы просто удалим её из `news_rt` и она больше не будет доступна для поиска. Но что если она всё же есть в `news_sql`? Тогда мы обратимся к распределённому индексу `news`, он найдёт нам запись в `news_sql`, и вот он наш ответ - запись которая не существует. Проблема!

Из раздела про обновление, мы научились "перекрывать" одни записи в распределённом индексе другими. Полезный навык, приспособим его для решения возникшей проблемы.

Для "перекрывания" достаточно двух вещей:
1. чтобы идентификатор совпал у перекрываемой и перекрывающей;
1. чтобы индексы шли в правильном порядке, сначала перекрываемый, а потом перекрывающий. 

Чтобы избавиться от возникшей проблемы, нужно как-то указать распределённому индексу что запись, которую он нашёл - больше не актуальна и её надо проигнорировать. Мы можем завести признак актуальности. И "перекрывать" старую запись, другой, в которой признак актуальности принимает значение `false`.

Заведём этот признак.

<details>
  <summary>manticore.conf (изменения в source news_sql)</summary> 

```
source news_sql: news_db
{	  
	sql_field_string = headline
	sql_field_string = content_text
	
	sql_attr_timestamp = post_date
	sql_attr_bool = active
	
	sql_query = select id, headline, content_text, extract(epoch from post_date) as post_date, true as active from news
}
```
</details>

В `news_sql` появляется дополнительный атрибут, в БД его нет и добавлять не надо, но в запросе мы его укажем и там он всегда true. В `news_rt` также добавим `rt_attr_bool = active`.

Не забудьте после изменений перестроить основной индекс, и очистить RT-индекс.

Теперь нам нужно обновить INSERT на вставку данных в RT-индекс:

```SQL
INSERT INTO news_rt (id, find_headline, find_content_text, headline, content_text, post_date, active)
VALUES (?,?,?,?,?,?,?) 
```

Пусть тоже всегда `true` вставляется, всё равно эту запись из индекса удалим в момент удаления из БД. При том нам не важно есть он в RT-индексе или нет, ну есть и не будет, ну не было и нет. И уже тем более нам не важно что там, если в RT-индексе хранится запись после обновления, т.е. отлично от того, что в индексе `news_sql`, но нам это тоже не важно - удаляем не глядя.

А вот то что в `news_sql` - важно, потому что удалить мы это до переиндексации не можем, а перекрыть запись надо. Поэтому проверим есть ли там запись, если нет - завершаем выполнение метода, если есть - то перекрываем её.

Больше индексов Богу индексов. Чтобы перекрыть создадим ещё один, Real Time и будем при удалении записи из БД, вставлять в него тоже самое что и в `news_sql` но с признаком `active = false`. Не забываем изменить так же распределённый индекс, помните что порядок важен.

<details>
  <summary>manticore.conf (индекс news_delete)</summary> 

```
index news_delete
{
	type = rt

	html_index_attrs = img=alt,title; a=title;
	html_strip = 1

	rt_field = find_headline
	rt_field = find_content_text

	rt_attr_string = headline
	rt_attr_string = content_text
	rt_attr_timestamp = post_date
    
	rt_attr_bool = active

	path = /var/lib/manticore/data/news_delete
	morphology = lemmatize_ru_all
}

index news
{
	type = distributed
	local = news_sql
	local = news_delete
	local = news_rt
}
```
</details>

Индекс `news_delete` здесь сразу после `news_sql` чтобы перекрывать его.

Весь файл целиком можно увидеть на GitHub Gist: [manticore.conf](https://gist.github.com/Tkachenko-Ivan/9c8f8b5f98c80f902905b618878486ad#file-manticore-realtime-conf)

Можем заметить что `news_delete` полностью повторяет `news_rt`. Поэтому вставка в него почти идентична, за исключением `active`. Можем переделать уже существующий метод вставки, чтобы он принимал индекс и значение `active`.

**Не забывайте добавить в расписание очистку очередного RT-индекса с помощью `TRUNCATE TABLE`.**

Диаграмма последовательностей для обновления и очистки индексов:
![UML. Диаграмма последовательностей для обновления и очистки индексов](https://user-images.githubusercontent.com/10295935/211530792-52435453-f549-4501-95db-7dfcbac3cfa7.png)


Мы вообще начинаем обрастать индексами, поэтому может даже ввести для них перечисление:

```Java
public enum INDEXES {
    NEWS("news"),
    NEWS_SQL("news_sql"),
    NEWS_RT("news_rt"),
    NEWS_DELETE("news_delete");

    private String name;

    INDEXES(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }
}
```

Обновлённый метод вставки данных:

<details>
  <summary>Методы addNews и insertToIndex в NewsService</summary> 

```Java
@Transactional
public News addNews(News news) {
	// Сохранение в хранилище
	News n = newsRepository.save(news);
	// Вставка в поисковый индекс
	insertToIndex(INDEXES.NEWS_RT, n, true);

	return n;
}

private void insertToIndex(INDEXES index, News news, boolean actual) {
	try {
		String sql = String.format(
				"""
				INSERT INTO %s (id, find_headline, find_content_text, headline, content_text, post_date, active)
				VALUES (?,?,?,?,?,?,?)      
				""",
				index.getName());
		Long seconds = null;
		if (news.getPostDate() != null) {
			seconds = news.getPostDate().toEpochSecond(LocalTime.NOON, ZoneOffset.MIN);
		}
		manticoreJdbcTemplate.update(sql, news.getId(), news.getHeadline(), news.getContent(), news.getHeadline(), news.getContent(), seconds, actual);
	} catch (DataAccessException ex) {
		logger.error(ex.getMessage());
	}
}
```
</details>

Удаление:

<details>
  <summary>Методы deleteNews, и deleteFromIndex и containsInIndex в NewsService</summary> 

```Java
public void deleteNews(Long id) {
	newsRepository.deleteById(id);

	// Удалить из временного индекса
	deleteFromIndex(INDEXES.NEWS_RT, id);

	if (containsInIndex(INDEXES.NEWS_SQL, id)) {
		// Найти в основном индексе
		News news = getByIndex(INDEXES.NEWS_SQL, id);
		// Перекрыть запись
		insertToIndex(INDEXES.NEWS_DELETE, news, false);
	}
}

private void deleteFromIndex(INDEXES index, long id) {
	try {
		String sql = String.format("DELETE FROM %s WHERE id = ?", index.getName());
		manticoreJdbcTemplate.update(sql, id);
	} catch (DataAccessException ex) {
		logger.error(ex.getMessage());
	}
}

private boolean containsInIndex(INDEXES index, long id) {
	String sql = String.format("SELECT count(*) FROM %s WHERE id = ?", index.getName());
	Integer count = manticoreJdbcTemplate.queryForObject(sql, Integer.class, id);
	return count > 0;
}
```
</details>

Как уже было написано ранее - удаляем из `news_rt` индекса, метод `deleteFromIndex` остался почти неизменным добавился параметр с указанием индекса из которого удаляем. Аналогично и метод `containsInIndex`. Мы проверяем была ли запись с подобным `id` проиндексирована ранее по расписанию. Если да, то нам нужно узнать какие там данные, это важно.

Данные в перекрывающем индексе должны полностью повторять данные в индексе который мы хотим спрятать, когда manticore будет выполнять поиск, она найдёт сначала в основном индексе, затем она обратится к следующему индексу и если найденные идентификаторы совпадут, - то актуальным остается второй вариант. Во втором варианте должно быть `actual = false`, а всё остальное совпадать.

Для получения данных из индекса создаём метод `getByIndex`. Именно из индекса, не из базы, в базе они уже могли измениться по 10 раз, а в `news_sql` индексе они не поменяются пока индексатор не проснётся по cron будильнику.

<details>
  <summary>Методы getByIndex и rsToNews в NewsService</summary> 

```Java
private News getByIndex(INDEXES index, Long id) {
	String sql = String.format("SELECT * FROM %s WHERE id = ?", index.getName());
	News result = manticoreJdbcTemplate.queryForObject(sql, (rs, rowNum) -> rsToNews(rs), id);
	return result;
}

private News rsToNews(ResultSet rs) {
	try {
		News news = new News();
		news.setId(rs.getLong("id"));
		news.setHeadline(rs.getString("headline"));
		news.setContent(rs.getString("content_text"));
		news.setContent(rs.getString("content_text"));
		LocalDate date = Instant
				.ofEpochMilli(rs.getLong("post_date") * 1000)
				.atZone(ZoneId.systemDefault())
				.toLocalDate();
		news.setPostDate(date);
		news.setActive(rs.getBoolean("active"));
		return news;
	} catch (SQLException ex) {
		logger.error(ex.getMessage());
		return null;
	}
}
```
</details>

Получение и мапинг данных аналогично тому что было в методе `find`, поэтому мы вынесли повторяющийся код в отдельный метод `rsToNews`.

В класс `News` добавим поле:

```Java
@Transient
boolean active;
```

Сам метод `find` нам тоже надо доделать. У нас появилось поле `active`, и мы не должны на поисковый запрос возвращать устаревшее. Написать WHERE `active = true` мы не можем, иначе mancticore найдёт запись в `news_sql` - там она всегда `true`, а в `news_delete` не найдёт ибо `false`, и запись не будет перекрыта.

Но мы можем добавить сортировку по этому полю:

```SQL
SELECT *
FROM news
WHERE match (?)
ORDER BY active desc, weight() desc
```

Неактивные записи теперь из-за сортировки могут даже не попасть в поисковую выдачу, а если попадут, - их надо программно отсеивать.

```Java
result = result.stream().filter(n -> n.isActive()).collect(Collectors.toList());
```

И, если Вы реализуете поиск с пагинацией, то поле `active` это тоже надо учитывать.

Давайте попробуем удалить через API запись, например с новостью про драку из-за носков. А потом выполнить через API полнотекстовый поиск. API ничего не вернёт, т.к. увидит перекрытую запись, заметит признак `active` и отбросит её.

## Обновление 2.0

Вернёмся к той проблеме с обновлением, когда данные изменились, но мы продолжаем их находить. Если мы смогли от них избавиться при удалении с помощью дополнительного поля, то тоже самое поле можно задействовать и для решения нашей проблемы.

В тот момент когда мы обновляем запись, мы добавляем её в `news_rt` - там её данные отличаются от `news_sql` это отличие может помешать “перекрытию” данных, но у нас теперь есть ещё один индекс, - `news_delete`. Пусть в нём будет запись аналогичная записи в `news_sql` но с признаком `active = false`. Теперь, когда мантикора ищет по старому индексу `news_sql` - она её находит, но так же находит и в `news_delete` - запись перекрывается, мы видим признак `active = false` и программно отсеиваем запись.

В методе обновления теперь появились шаги аналогичные тем что были при удалении. Мы проверяем индекс `news_delete` на факт наличия этой записи в нём, - запись может обновляться множество раз, добавлять в `news_delete` имеет смысл лишь однажды, если там запись уже есть, то этот шаг пропускаем, всё равно в `news_sql` ничего не изменилось. Напоминаю что `news_delete` и `news_sql` по содержимому одинаковы кроме поля `active`. И смысл добавлять в `news_delete` есть только при наличии записи в `news_sql`. 

<details>
  <summary>Метод updateNews в NewsService</summary> 

```Java
@Transactional
public News updateNews(Long id, News news) {
	news.setId(id);
	News n = newsRepository.save(news);

	if (containsInIndex(INDEXES.NEWS_RT, id)) {
		deleteFromIndex(INDEXES.NEWS_RT, id);
	}
	insertToIndex(INDEXES.NEWS_RT, n, true);

	// Проверка индекса "перекрытия"
	if (!containsInIndex(INDEXES.NEWS_DELETE, id)
			&& containsInIndex(INDEXES.NEWS_SQL, id)) {
		// Если запись ещё не перекрыта, и перекрывать её нужно...
		News oldNews = getByIndex(INDEXES.NEWS_SQL, id);
		insertToIndex(INDEXES.NEWS_DELETE, oldNews, false);
	}

	return n;
}
```
</details>

Проиллюстрируем происходящее с помощью диаграммы последовательностей:
![UML. Диаграмма последовательностей для обновления записи](https://user-images.githubusercontent.com/10295935/211531338-b06a73ee-8c76-4526-975f-bb67ad766181.png)

В метод `deleteNews` необходимо добавить аналогичное условие, потому что данные в индекс `news_delete` теперь могут попадать и при обновлении:

```Java
(!containsInIndex(INDEXES.NEWS_DELETE, id)
            	&& containsInIndex(INDEXES.NEWS_SQL, id))
```

Диаграмма последовательностей для удаления выглядит похожим образом:
![UML. Диаграмма последовательностей для удаления записи](https://user-images.githubusercontent.com/10295935/211531459-62cbe466-b89e-469e-ae7d-aefbabfbc9ec.png)

# Итог

* Получившийся код присутствует на GitHub под тегом realtime-fint: [newsseacher/tree/realtime-fint](https://github.com/Tkachenko-Ivan/newsseacher/tree/realtime-fint).
* Конфигурация мантикоры: [manticore.conf](https://gist.github.com/Tkachenko-Ivan/9c8f8b5f98c80f902905b618878486ad#file-manticore-realtime-conf)
* На всякий случай [docker-compose.yaml](https://gist.github.com/Tkachenko-Ivan/9c8f8b5f98c80f902905b618878486ad#file-docker-compose-yaml)

Сейчас у нас получилось приложении которое поддерживает поиск в реальном времени: данные доступны для поиска сразу в момент вставки и обновления, и не доступны сразу в момент удаления и изменения.

Для этого нам понадобилось 4 индекса:
1. Основной индекс построенный по данным в базе
1. Real Time индекс содержащий удалённый и устаревшие записи, чтобы иметь возможность заблокировать поиск по ним
1. Real Time индекс для поиска по актуальным записям
1. Распределённый индекс всевластия.

Чтобы ещё раз прояснить что да как, давайте используем диаграмму состояний:
![UML. Диаграмма состояний](https://user-images.githubusercontent.com/10295935/211531601-77309680-fa43-41db-9d3c-88138d5778bb.png)

В качестве состояний здесь указаны имена индексов, в которых будет находиться запись с соответствующим идентификатором: `sql` - это `news_sql`, `rt` - `news_rt` и так далее, `clean` - соответствует ситуации когда запись исчезает из всех индексов. Имена переходов здесь - это имена CRUD методов в API, кроме `indexer` - это построение индекса на основе данных БД, которое запускается по расписанию.

***

Теперь, если вам нужно реализовать поисковик по данным из БД, которые часто меняются, и результаты изменений не готовы ждать индексации, а должны быть доступны в поисковой выдаче сразу - вы знаете что делать.