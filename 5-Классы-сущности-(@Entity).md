Классы, аннотированные как @Entity, - называются классами-сущностями и соответствуют таблицам в БД.

Для приложения FitnessTracker создаем классы-сущности для таблиц Diet и Product и помещаем в пакет dao (data access object). Для таблицы Diet получаем класс Product с полями id, NAME_OF_DIET, TIME_OF_DIET, DESCRIPTION. Для связи таблицы Diet с таблицей Product используем поле private Set<Product> products = null; оно будет соответствовать тому, что у одной диеты есть много продуктов.

@Entity
public class Diet  {
    private Long id;
    private String nameOfDiet;
    private int timeOfDiet;
    private String description;
    private Set<Product> products = null;
}

Далее добавляем пустой конструктор (генерируется автоматически через сочетание клавиш Alt+Insert)

public Diet() {

    }

и геттеры и сеттеры для всех полей класса User (генерируются автоматически через сочетание клавиш Alt+Insert)

public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

public String getNameOfDiet() {
        return nameOfDiet;
    }

    public void setNameOfDiet(String nameOfDiet) {
        this.nameOfDiet = nameOfDiet;
    }

public int getTimeOfDiet() {
        return timeOfDiet;
    }

    public void setTimeOfDiet(int timeOfDiet) {
        this.timeOfDiet = timeOfDiet;
    }

public String getDescription() {return description;}

    public void setDescription(String description) {this.description = description;}
public Set<Product> getProducts() {
        return products;
    }

    public void setProducts(Set<Product> products) {
        this.products = products;
    }

    Для описания соответствия между БД и java-классом добавляем аннотацию @Table именем класса и аннтотацию @Column над геттерами полей.

* Для аннотации @Table указывается имя таблицы и имя схемы в БД @Table(name = "DIET", schema = "JAVA_TASK").
* Для аннотации @Column указывается имя колонки в БД name, обязательность заполнения nullable и уникальность поля unique.
* Поле products не является колонкой.
* Колонка, которая соответствует автоинкрементируемому значению в БД, аннотируется как @GeneratedValue(strategy = GenerationType.IDENTITY)
* Колонка, соответствующая PRIMARY KEY аннотируется @Id

@Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "ID", nullable = false)
    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    @Column(name = "Name_of_diet", length = 32, nullable = false)
    public String getNameOfDiet() {
        return nameOfDiet;
    }

    public void setNameOfDiet(String nameOfDiet) {
        this.nameOfDiet = nameOfDiet;
    }


  @Column(name = "Time_of_diet", nullable = false)
    public int getTimeOfDiet() {
        return timeOfDiet;
    }

    public void setTimeOfDiet(int timeOfDiet) {
        this.timeOfDiet = timeOfDiet;
    }

    @Column(name= "Description_of_diet", length = 100, nullable = false)
    public String getDescription() {return description;}

    public void setDescription(String description) {this.description = description;}

   Связь между таблицами Diet и Product указывается через аннотацию @OneToMany для которой указывается режим связывания fetch = FetchType.EAGER и имя поля в таблице Product с которым идет связка mappedBy = "diet".

@OneToMany(fetch = FetchType.EAGER, mappedBy = "diet")
    public Set<Product> getProducts() {
        return products;
    }

    public void setProducts(Set<Product> products) {
        this.products = products;
    }

Делаем тоже самое для таблицы Product

* добавляем поля таблицы (id, breakfast, diner , supper)
* добавляем поле-связку с таблицей Diet (private Diet diet ;)
* генерируем пустой конструктор
* генерируем геттеры и сеттеры
* добавляем аннотации @Table и @Column
* добавляем связку между таблицами Diet и Product через аннотации @ManyToOne(fetch = FetchType.EAGER) и @JoinColumn(name = "DIET_ID", nullable = false)

@Entity
@Table(name= "PRODUCT" , schema = "JAVA_TASK")

public class Product {
    private long id;
    private Diet diet;
    private String breakfast;
    private String dinner;
    private String supper;

    public Product() {

    }

public Product (long id, Diet diet, String breakfast, String dinner,String supper){

    this.id = id;
    this.diet = diet;
    this.breakfast = breakfast;
    this.dinner = dinner;
    this.supper = supper;
}
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "ID", nullable = false, unique=true)
    public long getId() {return id;}
    public void setId(long id) {this.id = id;}

    @ManyToOne(fetch=FetchType.EAGER)
    @JoinColumn(name="DIET_ID", nullable = false)
    public Diet getDiet() {return diet;}
    public void setDiet(Diet diet) {this.diet=diet;}

    @Column(name="BREAKFAST",length = 100, nullable = false)
    public String getBreakfast() {return breakfast;}
    public void setBreakfast(String breakfast) {this.breakfast = breakfast;}

    @Column(name="DINNER", length = 100, nullable = false)
    public String getDinner() {return dinner;}
    public void setDinner(String dinner) {this.dinner = dinner;}

    @Column(name="SUPPER",length = 100, nullable = false)
    public String getSupper() {return supper;}
    public void setSupper(String supper) {this.supper = supper;}






