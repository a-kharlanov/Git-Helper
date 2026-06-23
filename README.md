````md
# Git Cheat Sheet

## Настройка Git

### Проверить версию Git
```bash
git --version
```

### Указать имя пользователя
```bash
git config --global user.name "Александр"
```

### Указать email
```bash
git config --global user.email "alex@example.com"
```

### Просмотреть настройки
```bash
git config --list
```

---

## Создание репозитория

### Создать новый репозиторий
```bash
git init
```

### Клонировать существующий репозиторий
```bash
git clone https://github.com/user/repository.git
```

### Клонировать в указанную папку
```bash
git clone https://github.com/user/repository.git my-project
```

---

## Работа с файлами

### Проверить состояние репозитория
```bash
git status
```

### Добавить файл в индекс
```bash
git add file.txt
```

### Добавить все изменения
```bash
git add .
```

### Удалить файл из индекса
```bash
git restore --staged file.txt
```

---

## Коммиты

### Создать коммит
```bash
git commit -m "Добавлен новый функционал"
```

### Добавить все изменения и закоммитить
```bash
git commit -am "Исправлен баг"
```

### Изменить последний коммит
```bash
git commit --amend
```

---

## История изменений

### Показать историю коммитов
```bash
git log
```

### Краткая история
```bash
git log --oneline
```

### История в виде графа
```bash
git log --oneline --graph --all
```

### Посмотреть изменения
```bash
git diff
```

### Посмотреть изменения подготовленных файлов
```bash
git diff --staged
```

---

## Ветки (Branches)

### Список веток
```bash
git branch
```

### Создать новую ветку
```bash
git branch feature
```

### Переключиться на ветку
```bash
git checkout feature
```

или

```bash
git switch feature
```

### Создать и сразу перейти в ветку
```bash
git checkout -b feature
```

или

```bash
git switch -c feature
```

### Удалить ветку
```bash
git branch -d feature
```

### Принудительно удалить ветку
```bash
git branch -D feature
```

---

## Слияние веток

### Перейти в основную ветку
```bash
git checkout main
```

### Выполнить слияние
```bash
git merge feature
```

### Отменить конфликтное слияние
```bash
git merge --abort
```

---

## Работа с удалённым репозиторием

### Добавить удалённый репозиторий
```bash
git remote add origin https://github.com/user/repository.git
```

### Посмотреть удалённые репозитории
```bash
git remote -v
```

### Изменить URL удалённого репозитория
```bash
git remote set-url origin https://github.com/user/new-repository.git
```

---

## Отправка изменений

### Первый push
```bash
git push -u origin main
```

### Обычный push
```bash
git push
```

### Отправить конкретную ветку
```bash
git push origin feature
```

---

## Получение изменений

### Получить изменения без слияния
```bash
git fetch
```

### Получить изменения и выполнить merge
```bash
git pull
```

### Получить изменения через rebase
```bash
git pull --rebase
```

---

## Отмена изменений

### Отменить изменения в файле
```bash
git restore file.txt
```

### Отменить все незакоммиченные изменения
```bash
git restore .
```

### Вернуться к предыдущему коммиту
```bash
git reset --hard HEAD~1
```

### Вернуться к определённому коммиту
```bash
git reset --hard <commit_hash>
```

---

## Теги

### Создать тег
```bash
git tag v1.0
```

### Создать тег с описанием
```bash
git tag -a v1.0 -m "Первая версия"
```

### Отправить теги на сервер
```bash
git push origin --tags
```

### Список тегов
```bash
git tag
```

---

## Полезные команды

### Посмотреть автора каждого изменения
```bash
git blame file.txt
```

### Найти коммит по строке
```bash
git log -S "текст"
```

### Посмотреть содержимое коммита
```bash
git show <commit_hash>
```

### Очистить неотслеживаемые файлы
```bash
git clean -fd
```

---

## Типичный рабочий цикл

```bash
git pull

git checkout -b feature

git add .

git commit -m "Новая функциональность"

git push origin feature
```

---

## Полезная схема

```text
Рабочая директория
        │
        ▼
    git add
        │
        ▼
      Index
        │
        ▼
   git commit
        │
        ▼
  Локальный репозиторий
        │
        ▼
    git push
        │
        ▼
Удалённый репозиторий
```
````

Для собеседований на Java Junior обычно достаточно уверенно знать примерно 20 команд из этой шпаргалки: `init`, `clone`, `status`, `add`, `commit`, `log`, `branch`, `switch`, `checkout`, `merge`, `fetch`, `pull`, `push`, `remote`, `reset`, `restore`, `stash`, `tag`, `diff`, `show`.
