```
@RequestMapping(BookControllerOnMk6.BASE_PATH)
@RestController
public class BookControllerOnMk6 {
    public static final String BASE_PATH = "/rest/v1/bookMk6/{isbn}";

    @RequestMapping(method = RequestMethod.POST)
    ResponseEntity<Void> insertBook(@PathVariable final String isbn, @RequestBody BookMk6 book) {
        System.out.println(book);
        return new ResponseEntity<>(HttpStatus.CREATED);
    }
}


@Test
public void test() {
    // given
    String given_isbn = "isbn_of_" + UUID.randomUUID().toString();
    BookMk6 given_Book = BookMk6.builder()
            .isbn(given_isbn)
            .title("title_of_" + UUID.randomUUID().toString())
            .author("author_of_" + UUID.randomUUID().toString())
            .page(new Random().nextInt(1000))
            .build();
    String url = UriComponentsBuilder.fromPath(BookControllerOnMk6.BASE_PATH)
            .build()
            .expand(given_isbn)
            .toUriString();

    // when 등록요쳥
    ResponseEntity<Void> postResponse = testRestTemplate.postForEntity(url, given_Book, Void.class);

    // then
    assertThat(postResponse.getStatusCode()).as("응답 예상값 201").isEqualTo(HttpStatus.CREATED);
}
```

```
2018-03-08 13:09:42.636 ERROR 7032 --- [o-auto-1-exec-1] o.a.c.c.C.[.[.[/].[dispatcherServlet]    : Servlet.service() for servlet [dispatcherServlet] in context with path [] threw exception [Request processing failed; nested exception is org.springframework.http.converter.HttpMessageConversionException: Type definition error: [simple type, class com.example.lombok_with_spring_boot_sample.book.BookMk6]; nested exception is com.fasterxml.jackson.databind.exc.InvalidDefinitionException: Cannot construct instance of `com.example.lombok_with_spring_boot_sample.book.BookMk6` (no Creators, like default construct, exist): cannot deserialize from Object value (no delegate- or property-based Creator)
 at [Source: (PushbackInputStream); line: 1, column: 2]] with root cause

com.fasterxml.jackson.databind.exc.InvalidDefinitionException: Cannot construct instance of `com.example.lombok_with_spring_boot_sample.book.BookMk6` (no Creators, like default construct, exist): cannot deserialize from Object value (no delegate- or property-based Creator)
 at [Source: (PushbackInputStream); line: 1, column: 2]
	at com.fasterxml.jackson.databind.exc.InvalidDefinitionException.from(InvalidDefinitionException.java:67) ~[jackson-databind-2.9.4.jar:2.9.4]
```


jackson 이 사용 할, Constructor 가 없다!

```
@RequestMapping(BookControllerOnMk6.BASE_PATH)
@RestController
public class BookControllerOnMk6 {
    public static final String BASE_PATH = "/rest/v1/bookMk6/{isbn}";

    @RequestMapping(method = RequestMethod.POST)
    ResponseEntity<Void> insertBook(@PathVariable final String isbn, @RequestBody BookMk6 book) {
        System.out.println(book);
        return new ResponseEntity<>(HttpStatus.CREATED);
    }
}


@Test
public void test() {
    // given
    String given_isbn = "isbn_of_" + UUID.randomUUID().toString();
    BookMk6 given_Book = BookMk6.builder()
            .isbn(given_isbn)
            .title("title_of_" + UUID.randomUUID().toString())
            .author("author_of_" + UUID.randomUUID().toString())
            .page(new Random().nextInt(1000))
            .build();
    String url = UriComponentsBuilder.fromPath(BookControllerOnMk6.BASE_PATH)
            .build()
            .expand(given_isbn)
            .toUriString();

    // when 등록요쳥
    ResponseEntity<Void> postResponse = testRestTemplate.postForEntity(url, given_Book, Void.class);

    // then
    assertThat(postResponse.getStatusCode()).as("응답 예상값 201").isEqualTo(HttpStatus.CREATED);
}
```

```
2018-03-08 13:09:42.636 ERROR 7032 --- [o-auto-1-exec-1] o.a.c.c.C.[.[.[/].[dispatcherServlet]    : Servlet.service() for servlet [dispatcherServlet] in context with path [] threw exception [Request processing failed; nested exception is org.springframework.http.converter.HttpMessageConversionException: Type definition error: [simple type, class com.example.lombok_with_spring_boot_sample.book.BookMk6]; nested exception is com.fasterxml.jackson.databind.exc.InvalidDefinitionException: Cannot construct instance of `com.example.lombok_with_spring_boot_sample.book.BookMk6` (no Creators, like default construct, exist): cannot deserialize from Object value (no delegate- or property-based Creator)
 at [Source: (PushbackInputStream); line: 1, column: 2]] with root cause

com.fasterxml.jackson.databind.exc.InvalidDefinitionException: Cannot construct instance of `com.example.lombok_with_spring_boot_sample.book.BookMk6` (no Creators, like default construct, exist): cannot deserialize from Object value (no delegate- or property-based Creator)
 at [Source: (PushbackInputStream); line: 1, column: 2]
	at com.fasterxml.jackson.databind.exc.InvalidDefinitionException.from(InvalidDefinitionException.java:67) ~[jackson-databind-2.9.4.jar:2.9.4]
```


jackson 이 사용 할, Constructor 가 없다!
방법을 제공 해 줘야 한다.

```
@JsonDeserialize(builder = Book.BookBuilder.class)
@Builder
@Wither
@Value
public class Book {
    @SuppressWarnings("WeakerAccess")
    @JsonPOJOBuilder(withPrefix = "") // https://blog.d46.us/java-immutable-lombok/
    public static final class BookBuilder {
    }

    private final String isbn;

    private final String title;

    private final String author;

    private final int page;
}
```