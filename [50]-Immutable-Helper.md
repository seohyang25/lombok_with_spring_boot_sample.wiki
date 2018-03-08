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