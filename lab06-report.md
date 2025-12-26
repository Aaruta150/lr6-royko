# Лабораторна робота 6. Робота з СУБД MongoDB та реалізація операцій

## Загальна інформація

**Здобувач освіти:** [Ярута Анна Сергіївна]
**Група:** [ІПЗ-32]
**Обраний рівень складності:** [2]

## Виконання завдань

### Рівень 1

#### 1. Встановлення MongoDB

```
mongod --version
mongosh --version
```

Скріншот:![alt text](static/Screenshot_1.png)

#### 2. Підключення до MongoDB

```
mongosh
```
 
Скріншот:![alt text](static/Screenshot_1.png)

#### 3. Створення бази даних та колекцій

```
// Перемикання на нову базу даних (створюється автоматично)
use library

// Створення колекцій з валідацією
db.createCollection("books", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["title", "author", "publication_year"],
      properties: {
        title: { bsonType: "string" },
        author: { bsonType: "string" },
        publication_year: { bsonType: "int", minimum: 1000 },
        pages: { bsonType: "int", minimum: 1 },
        genres: { bsonType: "array", items: { bsonType: "string" } },
        available: { bsonType: "bool" }
      }
    }
  }
});

db.createCollection("authors");
db.createCollection("users");
```

Скріншот: ![alt text](static/Screenshot_2.png)

#### 4. Заповнення колекцій даними

```
// Вставка авторів
db.authors.insertMany([
  {
    name: "Тарас Шевченко",
    birth_year: 1814,
    death_year: 1861,
    nationality: "український",
    biography: "Найвідоміший український поет, письменник, художник"
  },
  {
    name: "Леся Українка",
    birth_year: 1871,
    death_year: 1913,
    nationality: "український",
    biography: "Видатна українська письменниця, поетеса"
  },
  {
    name: "Іван Франко",
    birth_year: 1856,
    death_year: 1916,
    nationality: "український",
    biography: "Письменник, поет, публіцист, перекладач"
  },
  {
    name: "Михайло Коцюбинський",
    birth_year: 1864,
    death_year: 1913,
    nationality: "український",
    biography: "Український письменник-модерніст"
  },
  {
    name: "Панас Мирний",
    birth_year: 1849,
    death_year: 1920,
    nationality: "український",
    biography: "Український письменник-реаліст"
  }
]);

// Вставка книг
db.books.insertMany([
  {
    title: "Кобзар",
    author: "Тарас Шевченко",
    publication_year: 1840,
    pages: 238,
    isbn: "978-966-03-4421-6",
    genres: ["поезія", "романтизм"],
    available: true,
    description: "Збірка віршів Тараса Шевченка"
  },
  {
    title: "Лісова пісня",
    author: "Леся Українка",
    publication_year: 1911,
    pages: 128,
    isbn: "978-966-03-3918-2",
    genres: ["драма", "феєрія", "романтизм"],
    available: true,
    description: "Драма-феєрія за мотивами українського фольклору"
  },
  {
    title: "Захар Беркут",
    author: "Іван Франко",
    publication_year: 1883,
    pages: 256,
    isbn: "978-966-03-6127-5",
    genres: ["роман", "історична проза"],
    available: false,
    description: "Історичний роман про боротьбу карпатських горян"
  },
  {
    title: "Тіні забутих предків",
    author: "Михайло Коцюбинський",
    publication_year: 1911,
    pages: 96,
    isbn: "978-966-03-5214-3",
    genres: ["повість", "романтизм", "модернізм"],
    available: true,
    description: "Поетична повість про кохання в Карпатах"
  },
  {
    title: "Хіба ревуть воли, як ясла повні",
    author: "Панас Мирний",
    publication_year: 1880,
    pages: 384,
    isbn: "978-966-03-4856-6",
    genres: ["роман", "реалізм"],
    available: true,
    description: "Соціально-побутовий роман про життя селян"
  },
  {
    title: "Каменярі",
    author: "Іван Франко",
    publication_year: 1878,
    pages: 64,
    isbn: "978-966-03-7841-9",
    genres: ["поезія", "реалізм"],
    available: true,
    description: "Збірка соціальної поезії"
  },
  {
    title: "Конотопська відьма",
    author: "Григорій Квітка-Основ'яненко",
    publication_year: 1837,
    pages: 112,
    isbn: "978-966-03-3762-1",
    genres: ["повість", "містика"],
    available: true,
    description: "Перша українська романтична повість"
  },
  {
    title: "Маруся",
    author: "Григорій Квітка-Основ'яненко",
    publication_year: 1834,
    pages: 96,
    isbn: "978-966-03-4125-3",
    genres: ["повість", "сентименталізм"],
    available: false,
    description: "Сентиментальна повість про нещасливе кохання"
  },
  {
    title: "Камінний хрест",
    author: "Василь Стефаник",
    publication_year: 1900,
    pages: 48,
    isbn: "978-966-03-5427-7",
    genres: ["новела", "реалізм"],
    available: true,
    description: "Збірка новел про важке життя селян"
  },
  {
    title: "Intermezzo",
    author: "Михайло Коцюбинський",
    publication_year: 1909,
    pages: 72,
    isbn: "978-966-03-6843-4",
    genres: ["повість", "імпресіонізм"],
    available: true,
    description: "Імпресіоністична повість про кохання"
  }
]);

// Вставка користувачів
db.users.insertMany([
  {
    username: "ivan_petrov",
    email: "ivan.petrov@email.com",
    registration_date: new Date("2024-01-15"),
    borrowed_books: ["Кобзар", "Тіні забутих предків"],
    status: "active"
  },
  {
    username: "maria_kovalenko",
    email: "maria.kovalenko@email.com",
    registration_date: new Date("2024-02-20"),
    borrowed_books: ["Лісова пісня"],
    status: "active"
  },
  {
    username: "oleksandr_sydorov",
    email: "alex.sydorov@email.com",
    registration_date: new Date("2024-03-10"),
    borrowed_books: [],
    status: "active"
  },
  {
    username: "anna_melnyk",
    email: "anna.melnyk@email.com",
    registration_date: new Date("2023-11-05"),
    borrowed_books: ["Хіба ревуть воли, як ясла повні"],
    status: "active"
  },
  {
    username: "dmytro_bondar",
    email: "dmytro.bondar@email.com",
    registration_date: new Date("2024-01-28"),
    borrowed_books: ["Захар Беркут", "Каменярі"],
    status: "suspended"
  }
]);
```
 
Скріншот:![alt text](static/Screenshot_3.png)

#### 5. Виконання базових CRUD операцій

```
// Пошук всіх доступних книг
db.books.find({ available: true });

// Пошук книг конкретного автора
db.books.find({ author: "Іван Франко" });

// Пошук книг з кількістю сторінок більше 100
db.books.find({ pages: { $gt: 100 } });

// Пошук книг певного жанру
db.books.find({ genres: "поезія" });

// Пошук з логічними операторами
db.books.find({
  $or: [
    { author: "Тарас Шевченко" },
    { genres: "романтизм" }
  ]
});

// Пошук за шаблоном
db.books.find({ title: { $regex: /Лісова/i } });

// Пошук з проєкцією конкретних полів
db.books.find(
  { available: true },
  { title: 1, author: 1, pages: 1, _id: 0 }
);

// Пошук з сортуванням
db.books.find().sort({ publication_year: -1 });

// Пошук з обмеженням результатів
db.books.find({ genres: "роман" }).limit(3);
```
Скріншот:![alt text](static/Screenshot_4.png)
```
// Оновлення доступності книги
db.books.updateOne(
  { title: "Кобзар" },
  { $set: { available: false } }
);

// Додавання рейтингу до книги
db.books.updateOne(
  { title: "Лісова пісня" },
  {
    $push: {
      ratings: {
        user: "ivan_petrov",
        score: 5,
        date: new Date()
      }
    }
  }
);

// Оновлення багатьох документів
db.books.updateMany(
  { publication_year: { $lt: 1900 } },
  { $set: { category: "класика XIX століття" } }
);

// Інкрементування лічильника
db.books.updateOne(
  { title: "Тіні забутих предків" },
  { $inc: { borrowed_count: 1 } }
);

// Видалення поля з документа
db.books.updateOne(
  { title: "Захар Беркут" },
  { $unset: { temporary_note: "" } }
);
```
Скріншот:![alt text](static/Screenshot_5.png)
```
// Видалення одного документа
db.books.deleteOne({ title: "Застарілий довідник" });

// Видалення за умовою
db.books.deleteMany({ available: false, publication_year: { $lt: 1850 } });

// Видалення користувача з призупиненим статусом
db.users.deleteOne({ status: "suspended", username: "old_user" });
```
Скріншот:![alt text](static/Screenshot_6.png)

#### 6. Створення індексів

```
// Простий індекс для швидкого пошуку за назвою
db.books.createIndex({ title: 1 });

// Складений індекс для пошуку за автором та роком
db.books.createIndex({ author: 1, publication_year: -1 });

// Унікальний індекс для ISBN
db.books.createIndex({ isbn: 1 }, { unique: true });

// Перевірка списку індексів
db.books.getIndexes();

// Аналіз використання індексів
db.books.find({ author: "Тарас Шевченко" }).explain("executionStats");
```
Скріншот:![alt text](static/Screenshot_7.png)
```
// Без індексу
db.books.find({ author: "Іван Франко" }).explain("executionStats");

// Створення індексу
db.books.createIndex({ author: 1 });

// З індексом
db.books.find({ author: "Іван Франко" }).explain("executionStats");
```
Скріншот:![alt text](static/Screenshot_8.png)

### Рівень 2

#### 7. Агрегаційні запити

```
// Підрахунок книг за жанрами
db.books.aggregate([
  { $unwind: "$genres" },
  { $group: { _id: "$genres", count: { $sum: 1 } } },
  { $sort: { count: -1 } }
]);

// Середня кількість сторінок за автором
db.books.aggregate([
  {
    $group: {
      _id: "$author",
      avg_pages: { $avg: "$pages" },
      total_books: { $sum: 1 }
    }
  },
  { $sort: { avg_pages: -1 } }
]);

// Статистика по століттях
db.books.aggregate([
  {
    $project: {
      title: 1,
      author: 1,
      century: { $ceil: { $divide: ["$publication_year", 100] } }
    }
  },
  {
    $group: {
      _id: "$century",
      books_count: { $sum: 1 },
      authors: { $addToSet: "$author" }
    }
  }
]);

// Топ користувачів за кількістю взятих книг
db.users.aggregate([
  {
    $project: {
      username: 1,
      email: 1,
      borrowed_count: { $size: "$borrowed_books" }
    }
  },
  { $sort: { borrowed_count: -1 } },
  { $limit: 5 }
]);
```
 
Скріншот:![alt text](static/Screenshot_9.png)

#### 8. Об'єднання колекцій з $lookup

```
// Спочатку додамо author_id до книг
db.authors.find().forEach(function(author) {
  db.books.updateMany(
    { author: author.name },
    { $set: { author_id: author._id } }
  );
});

// Тепер виконаємо lookup
db.books.aggregate([
  {
    $lookup: {
      from: "authors",
      localField: "author_id",
      foreignField: "_id",
      as: "author_details"
    }
  },
  { $unwind: "$author_details" },
  {
    $project: {
      title: 1,
      "author_details.name": 1,
      "author_details.birth_year": 1,
      publication_year: 1,
      pages: 1
    }
  }
]);
```
 
Скріншот:![alt text](static/Screenshot_10.png)

#### 9. Текстовий пошук

```
// Створення текстового індексу
db.books.createIndex({ title: "text", description: "text" });

// Пошук за ключовими словами
db.books.find({ $text: { $search: "кохання Карпати" } });

// Пошук з оцінкою релевантності
db.books.find(
  { $text: { $search: "український письменник" } },
  { score: { $meta: "textScore" } }
).sort({ score: { $meta: "textScore" } });
```
 
Скріншот:![alt text](static/Screenshot_11.png)



**Самооцінка**: [4]

**Обгрунтування**: [Виконенно рівень 1 та 2] 