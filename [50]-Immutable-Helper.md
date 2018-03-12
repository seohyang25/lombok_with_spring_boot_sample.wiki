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


compiled BookMk6.class @target directory
```
public final class BookMk6 {
    private final String isbn;
    private final String title;
    private final String author;
    private final int page;

    BookMk6(String isbn, String title, String author, int page) {
        this.isbn = isbn;
        this.title = title;
        this.author = author;
        this.page = page;
    }

    public static BookMk6.BookMk6Builder builder() {
        return new BookMk6.BookMk6Builder();
    }

    public String getIsbn() {
        return this.isbn;
    }

    public String getTitle() {
        return this.title;
    }

    public String getAuthor() {
        return this.author;
    }

    public int getPage() {
        return this.page;
    }

    public boolean equals(Object o) {
        if (o == this) {
            return true;
        } else if (!(o instanceof BookMk6)) {
            return false;
        } else {
            BookMk6 other = (BookMk6)o;
            Object this$isbn = this.getIsbn();
            Object other$isbn = other.getIsbn();
            if (this$isbn == null) {
                if (other$isbn != null) {
                    return false;
                }
            } else if (!this$isbn.equals(other$isbn)) {
                return false;
            }

            label41: {
                Object this$title = this.getTitle();
                Object other$title = other.getTitle();
                if (this$title == null) {
                    if (other$title == null) {
                        break label41;
                    }
                } else if (this$title.equals(other$title)) {
                    break label41;
                }

                return false;
            }

            Object this$author = this.getAuthor();
            Object other$author = other.getAuthor();
            if (this$author == null) {
                if (other$author != null) {
                    return false;
                }
            } else if (!this$author.equals(other$author)) {
                return false;
            }

            if (this.getPage() != other.getPage()) {
                return false;
            } else {
                return true;
            }
        }
    }

    public int hashCode() {
        int PRIME = true;
        int result = 1;
        Object $isbn = this.getIsbn();
        int result = result * 59 + ($isbn == null ? 43 : $isbn.hashCode());
        Object $title = this.getTitle();
        result = result * 59 + ($title == null ? 43 : $title.hashCode());
        Object $author = this.getAuthor();
        result = result * 59 + ($author == null ? 43 : $author.hashCode());
        result = result * 59 + this.getPage();
        return result;
    }

    public String toString() {
        return "BookMk6(isbn=" + this.getIsbn() + ", title=" + this.getTitle() + ", author=" + this.getAuthor() + ", page=" + this.getPage() + ")";
    }

    public BookMk6 withIsbn(String isbn) {
        return this.isbn == isbn ? this : new BookMk6(isbn, this.title, this.author, this.page);
    }

    public BookMk6 withTitle(String title) {
        return this.title == title ? this : new BookMk6(this.isbn, title, this.author, this.page);
    }

    public BookMk6 withAuthor(String author) {
        return this.author == author ? this : new BookMk6(this.isbn, this.title, author, this.page);
    }

    public BookMk6 withPage(int page) {
        return this.page == page ? this : new BookMk6(this.isbn, this.title, this.author, page);
    }

    public static class BookMk6Builder {
        private String isbn;
        private String title;
        private String author;
        private int page;

        BookMk6Builder() {
        }

        public BookMk6.BookMk6Builder isbn(String isbn) {
            this.isbn = isbn;
            return this;
        }

        public BookMk6.BookMk6Builder title(String title) {
            this.title = title;
            return this;
        }

        public BookMk6.BookMk6Builder author(String author) {
            this.author = author;
            return this;
        }

        public BookMk6.BookMk6Builder page(int page) {
            this.page = page;
            return this;
        }

        public BookMk6 build() {
            return new BookMk6(this.isbn, this.title, this.author, this.page);
        }

        public String toString() {
            return "BookMk6.BookMk6Builder(isbn=" + this.isbn + ", title=" + this.title + ", author=" + this.author + ", page=" + this.page + ")";
        }
    }
}
```