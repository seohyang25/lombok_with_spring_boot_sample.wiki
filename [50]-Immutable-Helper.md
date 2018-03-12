```
@Test
public void test() {
    // 컴파일 안됩니다.
    BookMk5 mk5 = new BookMk5();
    mk5.setIsdn("i"); 
        
    // 이렇게만 생성 할 수 있습니다.
    BookMk5 mk5 = new BookMk5("i", "t", "a", 1);
}
```

@Builder 를 통해, Model Instance 를 조금 쉽게 생성 할 수 있습니다.
@Wither 를 통해, 변경된 Immutable Instance 를 쉽게 생성 할 수 있습니다.

```
@Wither
@Builder
@Value
public class BookMk6 {
    String isbn;

    String title;

    String author;

    int page;
}
```

```
@Test
    public void test_mk6() {
        BookMk6 mk6 = BookMk6.builder()
                .isbn("i")
                .title("t")
                .author("a")
                .page(10)
                .build();
        BookMk6 mk6_mod = mk6.withAuthor("mod_auther");
    }
```