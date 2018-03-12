BookMk2.java
```
@ToString
@EqualsAndHashCode
public class BookMk2 {
    @Getter
    @Setter
    private String isbn;

    @Getter
    @Setter
    private String title;

    @Getter
    @Setter
    private String author;

    @Getter
    @Setter
    private int page;
}
```

compiled BookMk2.class @target directory
```
public class BookMk2 {
    private String isbn;
    private String title;
    private String author;
    private int page;

    public BookMk2() {
    }

    public String toString() {
        return "BookMk2(isbn=" + this.getIsbn() + ", title=" + this.getTitle() + ", author=" + this.getAuthor() + ", page=" + this.getPage() + ")";
    }

    public boolean equals(Object o) {
        if (o == this) {
            return true;
        } else if (!(o instanceof BookMk2)) {
            return false;
        } else {
            BookMk2 other = (BookMk2)o;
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
        return other instanceof BookMk2;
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

    public String getIsbn() {
        return this.isbn;
    }

    public void setIsbn(String isbn) {
        this.isbn = isbn;
    }

    public String getTitle() {
        return this.title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public String getAuthor() {
        return this.author;
    }

    public void setAuthor(String author) {
        this.author = author;
    }

    public int getPage() {
        return this.page;
    }

    public void setPage(int page) {
        this.page = page;
    }
}
```