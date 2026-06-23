# Git Cheat Sheet

## Настройка Git

### Проверить версию Git

```bash
git --version
```

### Указать имя пользователя

```bash
git config --global user.name "Ваше Имя"
```

### Указать email

```bash
git config --global user.email "email@example.com"
```

---

## Создание репозитория

### Создать новый репозиторий

```bash
git init
```

### Клонировать репозиторий

```bash
git clone https://github.com/user/repository.git
```

---

## Работа с файлами

### Проверить состояние репозитория

```bash
git status
```

### Добавить файл

```bash
git add file.txt
```

### Добавить все изменения

```bash
git add .
```

---

## Коммиты

### Создать коммит

```bash
git commit -m "Описание изменений"
```

### Изменить последний коммит

```bash
git commit --amend
```

---

## Ветки

### Посмотреть список веток

```bash
git branch
```

### Создать новую ветку

```bash
git branch feature
```

### Создать и переключиться

```bash
git switch -c feature
```

### Переключиться на существующую ветку

```bash
git switch main
```

### Удалить ветку

```bash
git branch -d feature
```

---

## Слияние

### Слить ветку feature в main

```bash
git switch main
git merge feature
```

---

## Работа с удалённым репозиторием

### Добавить origin

```bash
git remote add origin https://github.com/user/repository.git
```

### Посмотреть remote

```bash
git remote -v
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

---

## Получение изменений

### Получить изменения

```bash
git pull
```

### Только скачать изменения

```bash
git fetch
```

---

## Отмена изменений

### Убрать файл из staged

```bash
git restore --staged file.txt
```

### Отменить изменения в файле

```bash
git restore file.txt
```

### Откатить последний коммит

```bash
git reset --hard HEAD~1
```

---

## История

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

---

## Полезный рабочий цикл

```bash
git pull

git switch -c feature

git add .

git commit -m "Добавлена новая функциональность"

git push origin feature
```