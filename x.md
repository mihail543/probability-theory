# PyQt: что пригодится после основ

## Цикл событий

`app.exec()` — это бесконечный цикл: Qt ждёт событие (клик, клавишу, сигнал таймера, запрос на перерисовку) и вызывает ваш код. Пока ваша функция работает, окно ни на что не реагирует. Поэтому `time.sleep()` и долгие циклы его «замораживают», а паузы делают через `QTimer`:

```python
QTimer.singleShot(1000, self.next_step)   # один раз через секунду

self.timer = QTimer(self)                 # повторять каждые 500 мс
self.timer.timeout.connect(self.tick)
self.timer.start(500)
```

## Виджеты и расстановка

Кроме кнопок и полей есть:

- `QCheckBox` — галочка
- `QComboBox` — выпадающий список
- `QSpinBox` — число со стрелками
- `QTextEdit` — многострочный текст
- `QTableWidget` — таблица
- `QProgressBar` — полоса прогресса

Помимо `QVBoxLayout` и `QHBoxLayout` есть сетка `QGridLayout`:

```python
grid = QGridLayout()
for i in range(9):
    b = QPushButton(str(i + 1))
    b.clicked.connect(lambda checked, n=i + 1: self.edit.insert(str(n)))
    grid.addWidget(b, i // 3, i % 3)      # строка, столбец
```

Запись `n=i + 1` запоминает число для каждой кнопки. Без неё все кнопки вставляли бы 9.

## Свои сигналы

Виджет может сообщать о событиях, не зная, кто его слушает:

```python
class TreeCanvas(QWidget):
    message = pyqtSignal(str)             # объявляется в теле класса

    def show_text(self):
        self.message.emit("Поворот выполнен")

canvas.message.connect(status.setText)    # подписка
```

У вас именно так холст передаёт пояснения в нижнюю надпись.

## События мыши и анимация

Чтобы реагировать на мышь или клавиатуру, переопределяют методы `mousePressEvent`, `keyPressEvent` и другие. Пример: шарик плывёт туда, куда вы кликнули.

```python
import sys
from PyQt6.QtCore import QTimer, QPointF
from PyQt6.QtGui import QPainter, QColor, QBrush
from PyQt6.QtWidgets import QApplication, QWidget

class Ball(QWidget):
    def __init__(self):
        super().__init__()
        self.resize(500, 350)
        self.point = QPointF(50, 50)
        self.target = QPointF(50, 50)
        self.timer = QTimer(self)
        self.timer.timeout.connect(self.tick)
        self.timer.start(16)                  # около 60 кадров в секунду

    def mousePressEvent(self, event):
        self.target = event.position()

    def tick(self):
        self.point += (self.target - self.point) * 0.1
        self.update()                         # просим перерисовать

    def paintEvent(self, event):
        p = QPainter(self)
        p.setBrush(QBrush(QColor("tomato")))
        p.drawEllipse(self.point, 20, 20)
        p.end()

app = QApplication(sys.argv)
window = Ball()
window.show()
sys.exit(app.exec())
```

## QMainWindow

Если нужны меню и строка состояния, окно наследуют от `QMainWindow`, а содержимое кладут через `setCentralWidget()`. Для простых окон, как ваше, хватает `QWidget`.

## Частые ошибки

- `clicked.connect(self.greet())` вместо `clicked.connect(self.greet)`: со скобками функция вызовется сразу.
- Забыт `super().__init__()`.
- Окно создано в локальной переменной внутри функции и сразу исчезает после выхода из неё.
- Свой атрибут назван `self.width`, `self.pos` или `self.update` и перекрыл метод `QWidget`.

## Отличия от PyQt5

Это важно, когда берёте примеры из интернета:

- `Qt.AlignmentFlag.AlignCenter` вместо `Qt.AlignCenter`;
- `app.exec()` вместо привычного `app.exec_()`;
- `QAction` переехал из `QtWidgets` в `QtGui`;
- координаты мыши берут через `event.position()`.

---

**Задание на закрепление:** доработайте пример с шариком — пусть клавиша `Space` меняет его цвет (понадобится `keyPressEvent`).
