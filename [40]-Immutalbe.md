@Value annotation 이, Immutable Class 로 만들어 준다.

맴버 변수도, private final 로 바꾼다.

BookMk5.java
```
@Value
public class BookMk5 {
    String isbn;

    String title;

    String author;

    int page;
}
```

compiled BookMk5.class @target directory
```
public final class BookMk5 {
    private final String isbn;
    private final String title;
    private final String author;
    private final int page;

    public BookMk5(String isbn, String title, String author, int page) {
        this.isbn = isbn;
        this.title = title;
        this.author = author;
        this.page = page;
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
        } else if (!(o instanceof BookMk5)) {
            return false;
        } else {
            BookMk5 other = (BookMk5)o;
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
        return "BookMk5(isbn=" + this.getIsbn() + ", title=" + this.getTitle() + ", author=" + this.getAuthor() + ", page=" + this.getPage() + ")";
    }
}

```

```
/**
 * Generates a lot of code which fits with a class that is a representation of an immutable entity.
 * <p>
 * Equivalent to {@code @Getter @FieldDefaults(makeFinal=true, level=AccessLevel.PRIVATE) @AllArgsConstructor @ToString @EqualsAndHashCode}.
 * <p>
 * Complete documentation is found at <a href="https://projectlombok.org/features/Value">the project lombok features page for &#64;Value</a>.
 * 
 * @see lombok.Getter
 * @see lombok.experimental.FieldDefaults
 * @see lombok.AllArgsConstructor
 * @see lombok.ToString
 * @see lombok.EqualsAndHashCode
 * @see lombok.Data
 */
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.SOURCE)
public @interface Value {
	/**
	 * If you specify a static constructor name, then the generated constructor will be private, and
	 * instead a static factory method is created that other classes can use to create instances.
	 * We suggest the name: "of", like so:
	 * 
	 * <pre>
	 *     public @Value(staticConstructor = "of") class Point { final int x, y; }
	 * </pre>
	 * 
	 * Default: No static constructor, instead the normal constructor is public.
	 * 
	 * @return Name of static 'constructor' method to generate (blank = generate a normal constructor).
	 */
	String staticConstructor() default "";
}
```

```
//
// Source code recreated from a .class file by IntelliJ IDEA
// (powered by Fernflower decompiler)
//

package com.example.lombok_with_spring_boot_sample.book;

public final class BookMk5 {
    private final String isbn;
    private final String title;
    private final String author;
    private final int page;

    public BookMk5(String isbn, String title, String author, int page) {
        this.isbn = isbn;
        this.title = title;
        this.author = author;
        this.page = page;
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
        } else if (!(o instanceof BookMk5)) {
            return false;
        } else {
            BookMk5 other = (BookMk5)o;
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
        return "BookMk5(isbn=" + this.getIsbn() + ", title=" + this.getTitle() + ", author=" + this.getAuthor() + ", page=" + this.getPage() + ")";
    }
}
```