===СТАНДАРТИЗАЦИЯ GIT===

---ветки

main Основная
feat/название - Функциональность
fix/название - Исправление
refactor/название - Рефакторинг
style/название - Стили / дизайн
docs/название - Документация
test/название - Тестирование
hotfix/название - Горячее исправление

Правило: название ветки — маленькими буквами, слова через дефис -.


---Коммиты (Conventional Commits)

тип(область): краткое описание
Подробное описание (если нужно)
Closes #123

feat: - Новая секция, компонент, функционал
fix: - Исправление ошибки
style: - Правки SCSS/CSS, форматирование
refactor: - Переписывание кода без изменения логики
docs: - Документация, README, шпаргалки
chore: - Технические задачи, настройки
perf: - Улучшение производительности
test: - Добавление/правка тестов

Хороший пример:
feat(hero): add responsive hero with variables and CTAs

- Добавлены переменные для заголовка, подзаголовка, кнопок
- Сделана адаптивная верстка
- Добавлена анимация появления


===САМЫЕ ЧАСТЫЕ КОМАНДЫ===

# Инициализация и подключение
git init
git remote add origin https://github.com/...
git branch -M main

# Основной цикл
git status
git add .                    # или git add filename
git commit -m "сообщение"
git push

# Получить изменения
git pull

# Работа с ветками
git branch                  # посмотреть ветки
git branch feat/new-section # создать ветку
git checkout feat/new-section # переключиться
git switch feat/new-section   # современный способ

# После создания ветки первый пуш
git push -u origin feat/new-section

# Объединение (после Pull Request)
git checkout main
git pull
git branch -d feat/new-section   # удалить локальную ветку



===ПОЛЕЗНЫЕ КОМАНДЫ===

# История
git log --oneline --graph --all
git log --oneline -10

# Отмена изменений
git restore filename          # отменить изменения в файле
git restore .                 # отменить всё
git reset --soft HEAD~1       # отменить последний коммит (оставить изменения)

# Удалённые ветки
git fetch --prune
git branch -r                 # посмотреть удалённые ветки

# Переименовать последнюю ветку
git branch -m новое-название

# Stash (временно отложить изменения)
git stash
git stash pop



===РЕКОМЕНДУЕМЫЙ Workflow===

1. git pull (на main)
2. Создаём новую ветку feat/xxx
2. Работаем, делаем коммиты
4. git push -u origin feat/xxx
5. Создаём Pull Request на GitHub
6. После мерджа — удаляем ветку









