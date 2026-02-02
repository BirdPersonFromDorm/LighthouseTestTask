# Тестовое задание для компании ООО "Маяк"

---

## Контекст

Есть `QuestionCard`.

Контент вопроса приходит как JSON (TipTap). Формулы рендерятся через KaTeX.  
Пользователь кликает быстро, API иногда работает нестабильно.

---

# Часть 1. Архитектура компонента

## Структура компонентов

```
QuestionCard
├── QuestionStem (TipTapRenderer + KaTeX)
├── AnswerOptions
├── ActionBar (Check Answer button)
├── Explanation (conditional)
├── LoadingOverlay / ErrorOverlay

```


---

## Разделение состояния

### Локальное состояние (внутри QuestionCard)

Это UI-состояние конкретного вопроса:

- `selectedAnswer`
- `isChecked`
- `isChecking`
- `showExplanation`
- `error`

Это состояние не должно быть глобальным, потому что оно относится только к текущему вопросу.

---

### Глобальное состояние (store / query cache)

- `questionData` (по `questionId`)
- `demoMode`
- кэш уже загруженных вопросов

---

## Где хранится `selectedAnswer`

Локально в `QuestionCard`.  
Это временный выбор пользователя, который не должен переживать смену вопроса.

---

## Где хранится `isChecked`

Локально в `QuestionCard`.  
Это флаг состояния прохождения конкретного вопроса.

---

## Что сбрасывается при смене `questionId`

При любом изменении `questionId` компонент должен вести себя как новая карточка.

Сбрасывается:

```
selectedAnswer = null
isChecked = false
isChecking = false
showExplanation = false
error = null
```


---

## Что будет, если пользователь кликает очень быстро

Компонент должен быть устойчив к быстрым действиям:

- Пока `isChecking === true` - ответы и кнопка disabled (можно при наведении на кнопку давать подсказки)
- Повторный клик по Check невозможен
- Ответы API должны матчиться по `questionId`, иначе игнорироваться
- При смене `questionId` старые ответы API не влияют на новый вопрос

---

# Часть 2. Псевдокод логики

## Начальное состояние

```
selectedAnswer = null
isChecked = false
isChecking = false
showExplanation = false
error = null
```

---

## Выбор ответа

```
const onSelectAnswer = (answerId) =>{
    if(isChecked) return
    selectedAnswer = answerId
}:

```

---

## Состояние кнопки Check

```
<Button disabled={!selectedAnswer || isChecking}>
  Check
</Button>
```

---

## Нажатие Check Answer

```
const onCheckAnswer = async () => {
  try {
    setIsChecking(true);

    await checkAnswer(questionId, selectedAnswer);

    setIsChecked(true);
    setShowExplanation(true);
  } catch (e) {
    setError(true);
  } finally {
    setIsChecking(false);
  }
};
```
(Если использовать Tanstack Query, или же SWR можно обыграть при помощи хуков и сделать еще проще)


---

## Показ Explanation

```
{isChecked && explanation && !demoMode && (
  <Explanation data={explanation} />
)}

```


---

## Смена вопроса

```
const onQuestionChange = (newQuestionId: number) =>{
    // Сброс локального хранилища + переключение на след вопрос, вероятнее всего он будет подвязан на бэке
} 

{selectedAnswer && isChecking (
<Button onClick=(() =>onQuestionChange(newQuestionId))>
  Next
</Button>
)}
```


---

# Часть 3. Edge cases и UX

---

## Если explanation отсутствует

После проверки ответа:

- Показать результат (правильно / неправильно)
- Блок explanation не рендерить
- Не оставлять пустое место

---

## Если в stem только формулы

- QuestionStem не зависит от наличия текста
- KaTeX рендерится в block режиме
- Корректные отступы и центрирование

---

## Если в stem очень длинный текст

- Скролл внутри QuestionCard
- `ActionBar` закреплён (sticky) внизу
- Страница не должна «прыгать»
- Можно добавить открытие на весь экран при желании

---

## Если KaTeX упал с ошибкой

- Рендер формул обёрнут в try/catch
- Вместо формулы показывается сообщение:

  > Ошибка отображения формулы

- Вся карточка не ломается

---

## Если пользователь пытается изменить ответ после Check

- Ответы становятся disabled
- Выбор менять нельзя
- Результат считается зафиксированным

---

## Если пользователь в demo режиме

После Check:

- Explanation заблюрен или скрыт
- Поверх текст:

  > Объяснение доступно в полной версии

- Кнопка (CTA):

  > Открыть полный доступ

Кнопка ведёт на оплату.

