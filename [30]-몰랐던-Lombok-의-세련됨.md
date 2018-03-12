BookMk3.java
```
@Data
public class BookMk3 {
    private String isbn;

    private String title;

    private String author;

    private int page;
}
```

compiled BookMk3.class @target directory
```
public class BookMk3 {
    private String isbn;
    private String title;
    private String author;
    private int page;

    public BookMk3() {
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

    public void setIsbn(String isbn) {
        this.isbn = isbn;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public void setAuthor(String author) {
        this.author = author;
    }

    public void setPage(int page) {
        this.page = page;
    }

    public boolean equals(Object o) {
        if (o == this) {
            return true;
        } else if (!(o instanceof BookMk3)) {
            return false;
        } else {
            BookMk3 other = (BookMk3)o;
            if (!other.canEqual(this)) {
                return false;
            } else {
                Object this$isbn = this.getIsbn();
                Object other$isbn = other.getIsbn();
                if (this$isbn == null) {
                    if (other$isbn != null) {
                        return false;
                    }
                } else if (!this$isbn.equals(other$isbn)) {
                    return false;
                }

                Object this$title = this.getTitle();
                Object other$title = other.getTitle();
                if (this$title == null) {
                    if (other$title != null) {
                        return false;
                    }
                } else if (!this$title.equals(other$title)) {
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
    }

    protected boolean canEqual(Object other) {
        return other instanceof BookMk3;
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
        return "BookMk3(isbn=" + this.getIsbn() + ", title=" + this.getTitle() + ", author=" + this.getAuthor() + ", page=" + this.getPage() + ")";
    }
}
```

```
/**
 * Generates getters for all fields, a useful toString method, and hashCode and equals implementations that check
 * all non-transient fields. Will also generate setters for all non-final fields, as well as a constructor.
 * <p>
 * Equivalent to {@code @Getter @Setter @RequiredArgsConstructor @ToString @EqualsAndHashCode}.
 * <p>
 * Complete documentation is found at <a href="https://projectlombok.org/features/Data">the project lombok features page for &#64;Data</a>.
 * 
 * @see Getter
 * @see Setter
 * @see RequiredArgsConstructor
 * @see ToString
 * @see EqualsAndHashCode
 * @see lombok.Value
 */
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.SOURCE)
public @interface Data {
	/**
	 * If you specify a static constructor name, then the generated constructor will be private, and
	 * instead a static factory method is created that other classes can use to create instances.
	 * We suggest the name: "of", like so:
	 * 
	 * <pre>
	 *     public @Data(staticConstructor = "of") class Point { final int x, y; }
	 * </pre>
	 * 
	 * Default: No static constructor, instead the normal constructor is public.
	 * 
	 * @return Name of static 'constructor' method to generate (blank = generate a normal constructor).
	 */
	String staticConstructor() default "";
}
```

filed 별 다른 기준을 적용 하고 싶은 경우
```
@Data
public class BookMk4 {
    @Getter(AccessLevel.PROTECTED)
    @Setter(AccessLevel.PROTECTED)
    private String isbn;

    private String title;

    private String author;

    private int page;
}
```