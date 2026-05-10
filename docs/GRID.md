# Шпаргалка по CSS Grid

## 1. Свойства контейнера (Grid Container)

### Основные
- **display: grid | inline-grid**  
  Включает грид-контейнер.

- **grid-template-columns / grid-template-rows**  
  Определяют структуру строк и колонок.  
  Примеры значений:  
  - `100px 200px auto`  
  - `repeat(3, 1fr)`  
  - `minmax(100px, 1fr)`

- **grid-template-areas**  
  Определяет сетку через именованные области.

- **grid-template**  
  Шорткат: строки / колонки / области.

### Размеры и промежутки
- **gap**  
  Отступы между сеточными ячейками.  
  Пример: `gap: 20px;`

- **column-gap / row-gap**  
  Отступы отдельно по строкам и колонкам.

### Автоматическое размещение
- **grid-auto-rows / grid-auto-columns**  
  Размеры автоматических строк/колонок.

- **grid-auto-flow**  
  Управляет направлением авторазмещения.  
  Значения: `row`, `column`, `dense`, `row dense`, `column dense`.

### Выравнивание
- **justify-items** (по горизонтали)  
  Значения: `start`, `end`, `center`, `stretch`.

- **align-items** (по вертикали)  
  То же самое, но вертикально.

- **place-items**  
  Шорткат: `align-items` + `justify-items`.

- **justify-content**  
  Выравнивание всей сетки по горизонтали.  
  Значения: `start`, `center`, `end`, `space-between`, `space-around`, `space-evenly`.

- **align-content**  
  Аналогично вертикально.

- **place-content**  
  Шорткат: `align-content` + `justify-content`.

### Отображение областей
- **grid**  
  Шорткат, объединяющий template и auto-flow параметры.

---

## 2. Свойства элементов (Grid Items)

### Размещение
- **grid-column / grid-row**  
  Определяют позицию элемента.  
  Примеры:  
  - `grid-column: 1 / 3;`  
  - `grid-row: 2 / span 2;`

- **grid-column-start / grid-column-end**  
- **grid-row-start / grid-row-end**

### Области
- **grid-area**  
  1) Имя области (если используется template-areas).  
  2) Или шорткат: row-start / column-start / row-end / column-end.

### Выравнивание внутри ячейки
- **justify-self**  
  Выравнивание элемента по горизонтали.

- **align-self**  
  Вертикальное выравнивание.

- **place-self**  
  Шорткат.

---

## 3. Часто используемые единицы
- **px**, **%** — абсолютные/относительные.  
- **fr** — доля свободного пространства.  
- **auto** — авторазмер.  
- **min-content / max-content / fit-content()** — функции размеров.  
- **minmax(min, max)** — диапазон.

---

## 4. Примеры

### Простая сетка
```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}
