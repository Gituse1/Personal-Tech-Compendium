 Немає детального опису анотацій і методів і не описано які є підводні камені певних анотацій і залежності. 
### 1. Структура тесту (Патерн AAA)

Це база. Кожен твій тест має бути візуально розділений на три блоки. Якщо ти на співбесіді пишеш код, обов'язково роби відступи між цими блоками.

- **Arrange (Given):** Підготовка даних. Створюємо об'єкти, налаштовуємо моки (`when(...).thenReturn(...)`).
    
- **Act (When):** Виклик методу, який ми тестуємо.
    
- **Assert (Then):** Перевірка результату (`assertEquals`, `verify`).
    

Java

```
@Test
void shouldReturnUserById() {
    // Arrange
    User expectedUser = new User(1L, "Alex");
    when(userRepository.findById(1L)).thenReturn(Optional.of(expectedUser));

    // Act
    User actualUser = userService.findUserById(1L);

    // Assert
    assertEquals(expectedUser, actualUser);
    verify(userRepository).findById(1L);
}
```

---

### 2. Unit-тести для Service Layer (Чистий Mockito)

Тут ми **не піднімаємо** контекст Spring (це довго). Ми тестуємо чисту Java-логіку.

**Ключові анотації:**

- `@ExtendWith(MockitoExtension.class)` — ставимо над класом тесту. Вмикає магію Mockito.
    
- `@Mock` — створює "фейковий" об'єкт (наприклад, `Repository`), який ми підсунемо сервісу.
    
- `@InjectMocks` — створює екземпляр класу, який ми тестуємо (`Service`), і впорскує в нього всі `@Mock` об'єкти.
    

**Основні методи Mockito, які ти маєш знати:**

1. **`when(mock.method()).thenReturn(value)`** — "Навчи" мок повертати те, що тобі треба.
    
2. **`when(mock.method()).thenThrow(Exception.class)`** — Щоб перевірити, як сервіс реагує на помилки.
    
3. **`verify(mock).method()`** — Перевір, чи викликав сервіс цей метод у репозиторія.
    
4. **`verify(mock, times(n)).method()`** — Перевір, скільки разів викликали (наприклад, `times(0)` — ніколи).
    
5. **`any()`** — Матчер (наприклад, `any(User.class)`), якщо тобі байдуже, який саме аргумент передали.
    

---

### 3. Controller Layer (Slice Testing)

Тут ми тестуємо тільки Web-шар (HTTP запити, JSON), не завантажуючи всю базу даних.

**Ключові анотації:**

- `@WebMvcTest(UserController.class)` — Піднімає "обрізаний" контекст Spring (тільки контролери, без сервісів і репозиторіїв).
    
- `@MockBean` — Створює мок для біна Spring (наприклад, ми мокаємо `UserService`, бо він не справжній у цьому тесті).
    
- `@Autowired MockMvc` — Інструмент для відправки фейкових HTTP-запитів.
    

**Методи MockMvc (ланцюжок викликів):**

1. `.perform(get("/users/1"))` — Робимо запит.
    
2. `.andExpect(status().isOk())` — Перевіряємо HTTP статус (200).
    
3. `.andExpect(jsonPath("$.name").value("Alex"))` — Перевіряємо JSON (потрібна бібліотека Jayway JsonPath).
    

Java

```
@Test
void shouldReturn200() throws Exception {
    when(userService.findById(1L)).thenReturn(new UserDTO("Alex"));

    mockMvc.perform(get("/users/1")
            .contentType(MediaType.APPLICATION_JSON))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.name").value("Alex"));
}
```

---

### 4. Repository Layer (Data JPA Test)

Тут ми перевіряємо, чи працюють наші кастомні Query-запити до БД.

**Ключові анотації:**

- `@DataJpaTest` — Піднімає контекст тільки для БД.
    
- За замовчуванням використовує **H2** (in-memory database). Тобто тести не псують твою реальну базу.
    

**Що тут робити:**

1. Інжектимо `TestEntityManager` (для збереження даних перед тестом) або сам репозиторій.
    
2. Зберігаємо дані.
    
3. Викликаємо метод репозиторія.
    
4. Перевіряємо, що знайшлося.
    

---

### 5. Assertions (Перевірки)

У NIX люблять питати, чим відрізняється JUnit Assertions від AssertJ. Ми з тобою розглядали обидва, але краще використовувати AssertJ (він більш читабельний).

**Варіант 1: JUnit 5 (Стандарт)**

- `assertEquals(expected, actual)`
    
- `assertNotNull(object)`
    
- `assertThrows(MyException.class, () -> service.method())` — для перевірки помилок.
    

**Варіант 2: AssertJ (Fluent Style - те, що виглядає як речення)**

- `assertThat(actual).isEqualTo(expected);`
    
- `assertThat(list).hasSize(3).contains("A");`
    
- `assertThatThrownBy(() -> service.method()).isInstanceOf(MyException.class).hasMessage("Error");`
    

---

### Чек-ліст питань на співбесіду по твоїх методах:

1. **Чим `@Mock` відрізняється від `@MockBean`?**
    
    - `@Mock` — це частина бібліотеки Mockito, використовується в Unit-тестах без Spring контексту (швидко).
        
    - `@MockBean` — це частина Spring Test, він додає мок у Spring Context (використовується в `@WebMvcTest` або `@SpringBootTest`).
        
2. **Навіщо потрібен `@InjectMocks`?**
    
    - Щоб Mockito сам знайшов конструктор сервісу і запхав туди створені моки. Без цього довелося б писати `new UserService(mockRepo)` вручну.
        
3. **Як протестувати метод, який нічого не повертає (`void`), але кидає помилку?**
    
    - Використовувати `assertThrows` (JUnit) або `assertThatThrownBy` (AssertJ).
        
4. **Що таке Integration Test vs Unit Test у твоєму розумінні?**
    
    - **Unit:** Ізольований тест одного класу (Service), всі залежності — моки.
        
    - **Integration:** Тест взаємодії компонентів (Controller + Service + DB) або тест з підняттям контексту (`@SpringBootTest`).