# NeuriStartUP

![](https://netology-code.github.io/git-homeworks/introduction/assets/logo.png)

*NeuroStartUp* - динамически развивающийся стартап, специализирующийся на поиске с использованием новейших технологий искуственного интеллекта.

Наши преимущества:
* Высокая точность поиска
* Высокая скорость поиска
* Низкая цена

Мы настолько крутые, что уже успели поработать со следующими компаниями:
1. ООО "Тмывденег"
2. Издательство RustCasta
3. Космодром Rustified
4. Дизайн-студия имени esQa

Ниже пример кода из нашего приложения:

```css
.custom-cursor-dot,
.custom-cursor-ring {
  position: fixed;
  top: 0;
  left: 0;
  pointer-events: none;
  opacity: 0;
  transform: translate(-50%, -50%);
  transition:
    opacity 180ms ease,
    transform 220ms ease,
    border-color 220ms ease;
  z-index: 130;
}

.custom-cursor-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #f5f5f5;
}

.custom-cursor-ring {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  border: 1px solid #888;
  transform: translate(-50%, -50%) scale(1);
}

body.cursor-visible .custom-cursor-dot,
body.cursor-visible .custom-cursor-ring {
  opacity: 1;
}

body.cursor-down .custom-cursor-ring {
  transform: translate(-50%, -50%) scale(0.55);
}

body.cursor-hover .custom-cursor-ring {
  transform: translate(-50%, -50%) scale(1.35);
  border-color: #ccc;
}
```