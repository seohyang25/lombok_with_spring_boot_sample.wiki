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