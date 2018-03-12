```
 public class BookMk1 {
    private String isbn;

    private String title;

    private String author;

    private int page;

    // 과거에는 getter / setter 에 값 검증, cascade 등을 사용 했으나
    // 최근 코딩 스타일에서 getter / setter 대부분이 Ceremony Code 가 되고 있다.

    public String getIsbn() {
        return isbn;
    }

    public void setIsbn(String isbn) {
        this.isbn = isbn;
    }

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public String getAuthor() {
        return author;
    }

    public void setAuthor(String author) {
        this.author = author;
    }

    public int getPage() {
        return page;
    }

    public void setPage(int page) {
        this.page = page;
    }

    // equals, hashCode, toString 은 Model Class 의 member 변수가 추가/제거 될 때마다, 유지보수 할 때 놓치기 쉬운 부분이다.
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof BookMk1)) return false;

        BookMk1 bookMk1 = (BookMk1) o;

        if (getPage() != bookMk1.getPage()) return false;
        if (getIsbn() != null ? !getIsbn().equals(bookMk1.getIsbn()) : bookMk1.getIsbn() != null) return false;
        if (getTitle() != null ? !getTitle().equals(bookMk1.getTitle()) : bookMk1.getTitle() != null) return false;
        if (getAuthor() != null ? !getAuthor().equals(bookMk1.getAuthor()) : bookMk1.getAuthor() != null) return false;

        return true;
    }

    @Override
    public int hashCode() {
        int result = getIsbn() != null ? getIsbn().hashCode() : 0;
        result = 31 * result + (getTitle() != null ? getTitle().hashCode() : 0);
        result = 31 * result + (getAuthor() != null ? getAuthor().hashCode() : 0);
        result = 31 * result + getPage();
        return result;
    }

    @Override
    public String toString() {
        return "BookMk1{" +
                "isbn='" + isbn + '\'' +
                ", title='" + title + '\'' +
                ", author='" + author + '\'' +
                ", page=" + page +
                '}';
    }
}
```