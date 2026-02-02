# Frontend тестовое задание — QuestionCard + устойчивый UI

Пишу как делал бы это в реальном MVP (Next.js/React, TypeScript, Zustand).

---

## Часть 1. Архитектура QuestionCard (структура + state)

### 1) Декомпозиция компонентов

```
QuestionCard (container, orchestration)
├── QuestionHeader
│   ├── QuestionMeta (index, tags, difficulty)
│   └── ProgressBadge / StatusBadge (optional)
├── QuestionStem
│   └── RichContentRenderer
│       ├── TipTapRenderer (JSON → HTML/React)
│       └── KaTeXRenderer (inline/block formulas, wrapped in ErrorBoundary)
├── AnswerOptions
│   └── AnswerOptionItem[] (radio/choice)
├── ActionBar
│   ├── MarkForReviewToggle
│   ├── ResetButton (optional, if allowed)
│   └── CheckAnswerButton
├── ResultBanner (после check: correct/incorrect + краткий фидбек)
└── ExplanationSection (conditional)
    ├── ExplanationHeader
    ├── ExplanationBody (RichContentRenderer)
    └── DemoPaywallOverlay (если demo и нужно blur)
```

### 2) Где хранится состояние

**Локально (внутри QuestionCard):**

```typescript
// Local state
selectedAnswerId: string | null
isChecked: boolean
checkStatus: 'idle' | 'checking' | 'success' | 'error'
checkResult?: {
  isCorrect: boolean
  correctAnswerId?: string
  explanation?: TipTapJSON | null
}
uiError?: {
  type: 'network' | 'render' | 'katex'
  message: string
}
activeRequestId: number
abortController?: AbortController
```

**Глобально (Zustand / app state):**

```typescript
// auth store
auth: {
  role: 'guest' | 'demo' | 'subscriber' | 'admin'
  tokens: { access, refresh }
  isAuthenticated: boolean
}

// exam/session store (для mock exam)
exam: {
  mode: 'practice' | 'mock'
  attemptId?: string
  answersByQuestionId: Record<string, string>
  attemptsByQuestionId: Record<string, CheckResult>
  markedForReview: Set<string>
  timer: { remaining: number, isRunning: boolean }
}

// paywall store
paywall: {
  hasActiveSubscription: boolean
  canAccessExplanation: boolean
}
```

**Принцип:** QuestionCard не должен тащить на себе "сессию экзамена", но должен уметь отправлять события наружу: `onAnswerSelected`, `onChecked`, `onMarkForReview`.

### 3) Ответы на обязательные вопросы

**Где хранится selectedAnswer?**

Локально в QuestionCard (для мгновенного UI).

В mock exam: initial value берётся из `examStore.answersByQuestionId[questionId]`, и на `onSelectAnswer` пишется туда же (debounced или instant).

**Где хранится isChecked?**

Локально, потому что "checked" — это состояние взаимодействия в рамках карточки.

В mock exam результат/попытка может уходить в `examStore.attemptsByQuestionId` (чтобы показать на Results экране).

**Что сбрасывается при смене questionId?**

```javascript
// При questionId change делаем жёсткий reset:
selectedAnswerId = loadSavedAnswerIfMockExam(newQuestionId) || null
isChecked = false
checkStatus = 'idle'
checkResult = undefined
uiError = undefined
activeRequestId += 1  // инвалидируем предыдущие запросы
abortController?.abort()
```

**Что будет, если пользователь кликает очень быстро?**

Основные риски: гонки, дубли запросов, мигание состояния, невалидные переходы.

**Защита:**
- Синхронные клики по ответам: мгновенно обновляем `selectedAnswerId` (локально), без API
- Check Answer: кнопка `disabled` если `!selectedAnswerId || checkStatus === 'checking'`
- **Защита от гонок API:**
  - используем `requestId` (монотонный счётчик) + сравнение на ответе
  - или `AbortController`: отменяем предыдущий check при новом check / смене вопроса
  - игнорируем "устаревший" ответ, если `questionId` уже другой или `requestId` не совпал
- Если API "косячит": показываем error toast/inline error и даём retry. `isChecked` не ставим в `true`, пока не получили success.

---

## Часть 2. Псевдокод логики (React/JS style)

### Состояние компонента

```javascript
// QuestionCard.tsx
const [selectedAnswerId, setSelectedAnswerId] = useState<string | null>(null)
const [isChecked, setIsChecked] = useState(false)
const [checkStatus, setCheckStatus] = useState<'idle' | 'checking' | 'success' | 'error'>('idle')
const [checkResult, setCheckResult] = useState<CheckResult | null>(null)
const [uiError, setUiError] = useState<UiError | null>(null)

const activeRequestIdRef = useRef(0)
const abortControllerRef = useRef<AbortController | null>(null)

// Глобальный стор
const { role } = useAuthStore()
const { mode, attemptId, saveAnswer, saveCheckResult } = useExamStore()
const isMockExam = mode === 'mock'
```

### Инициализация / смена вопроса

```javascript
useEffect(() => {
  // Reset при смене questionId
  activeRequestIdRef.current += 1
  abortControllerRef.current?.abort()
  
  // Загружаем сохранённый ответ для mock exam
  const savedAnswer = isMockExam 
    ? useExamStore.getState().answersByQuestionId[questionId] 
    : null
  
  setSelectedAnswerId(savedAnswer || null)
  setIsChecked(false)
  setCheckStatus('idle')
  setCheckResult(null)
  setUiError(null)
}, [questionId])
```

### Выбор ответа

```javascript
const handleSelectAnswer = (answerId: string) => {
  // Запрещаем выбор во время проверки
  if (checkStatus === 'checking') return
  
  // Вариант B (гибкий): разрешить менять после check, но сбросить результат
  if (isChecked) {
    setIsChecked(false)
    setCheckStatus('idle')
    setCheckResult(null)
  }
  
  setSelectedAnswerId(answerId)
  
  // Сохраняем в глобальный стор для mock exam
  if (isMockExam) {
    saveAnswer(questionId, answerId)
  }
}
```

### Check answer

```javascript
const isCheckDisabled = 
  selectedAnswerId === null ||
  checkStatus === 'checking' ||
  (role === 'guest' && mustAuthToCheck)

const handleCheckAnswer = async () => {
  if (isCheckDisabled) return
  
  setCheckStatus('checking')
  setUiError(null)
  
  // Защита от гонок
  const requestId = ++activeRequestIdRef.current
  const controller = new AbortController()
  abortControllerRef.current = controller
  
  try {
    const response = await api.checkAnswer({
      questionId,
      selectedAnswerId,
      mode,
      attemptId
    }, controller.signal)
    
    // Проверяем, что ответ актуален
    if (requestId !== activeRequestIdRef.current) return
    if (questionId !== props.questionId) return
    
    const result = {
      isCorrect: response.isCorrect,
      correctAnswerId: response.correctAnswerId,
      explanation: response.explanation ?? null
    }
    
    setCheckResult(result)
    setIsChecked(true)
    setCheckStatus('success')
    
    // Сохраняем результат для mock exam
    if (isMockExam) {
      saveCheckResult(questionId, result)
    }
    
  } catch (error) {
    // Игнорируем отменённые запросы
    if (error.name === 'AbortError') return
    if (requestId !== activeRequestIdRef.current) return
    
    setCheckStatus('error')
    setIsChecked(false)
    setUiError({
      type: 'network',
      message: humanizeError(error)
    })
  }
}
```

### Показ explanation (строго после check)

```javascript
const canShowExplanation = 
  isChecked &&
  checkStatus === 'success' &&
  checkResult?.explanation != null

const renderExplanation = () => {
  if (!canShowExplanation) return null
  
  // Demo режим: блюрим explanation
  if (role === 'demo') {
    return (
      <BlurOverlay
        content={<ExplanationBody data={checkResult.explanation} />}
        message="Explanation доступно по подписке"
        ctaText="Upgrade"
        onCtaClick={() => trackEvent('paywall_opened', { 
          source: 'explanation', 
          questionId 
        })}
      />
    )
  }
  
  return <ExplanationBody data={checkResult.explanation} />
}
```

### Disabled состояния

```javascript
// AnswerOptions disabled
const areOptionsDisabled = checkStatus === 'checking'

// Check button disabled
const isCheckButtonDisabled = 
  selectedAnswerId === null || 
  checkStatus === 'checking'

// Mark for review toggle disabled
const isMarkForReviewDisabled = checkStatus === 'checking'
```

---

## Часть 3. Edge cases и UX (что покажет UI)

### 1) Explanation отсутствует

**Сценарий:** check success, но `explanation === null`.

**UI:**
- Показываем `ResultBanner` (correct/incorrect)
- `ExplanationSection` не рендерим
- Вместо него — небольшой нейтральный текст:
  ```
  "Explanation for this question is not available"
  ```
- В demo/paywall — ничего блюрить не надо, потому что контента нет

### 2) В stem только формулы

**UI:**
- `QuestionStem` рендерит KaTeX block/inline
- Если после рендера "визуально пусто" (редкий кейс при ошибках):
  ```
  "This question contains mathematical notation. 
   If you don't see it, try refreshing."
  ```
- Фиксируем `line-height` и `overflow`, чтобы формулы не ломали layout
- Добавляем `aria-label` для screen readers

### 3) Очень длинный stem

**UI:**
- `QuestionStem` имеет:
  - ограничение по ширине (контентный контейнер)
  - `overflow-wrap: anywhere` для длинных строк
  - нормальный `line-height` (1.6–1.8) и отступы
- Карточка скроллится страницей (без вложенного скролла)
- Опционально: **sticky `ActionBar`**, чтобы кнопка Check не уезжала далеко

### 4) KaTeX упал с ошибкой

**UI:**
- KaTeX рендер через `ErrorBoundary` на уровне `RichContentRenderer`
- Вместо падения всей карточки показываем inline warning:
  ```
  "We couldn't render a formula in this question.
   You can still answer the question. If needed, contact support"
  ```
- Логируем ошибку (Sentry) с `questionId`
- Остальная карточка работает нормально

### 5) Пользователь меняет ответ после check

**UX-подход:** Разрешить менять, но сбрасывать результат (учебный и устойчивый).

**UI:**
- При изменении ответа:
  - `isChecked = false`
  - `checkResult = null`
  - `Explanation` скрывается
  - `ResultBanner` исчезает
- Маленький hint (опционально):
  ```
  "Answer changed — press Check to validate again"
  ```
- Пользователь снова жмёт Check

**Альтернатива (строгий экзамен):**
- Запретить менять и показать tooltip:
  ```
  "You can't change the answer after checking"
  ```

### 6) Пользователь в demo режиме

**Требование:** explanation скрыт/заблюрен + понятный текст + CTA.

**UI:**
- Проверка ответа **разрешена** (если по продукту так задумано)
- `ResultBanner` показываем полностью (иначе демо не имеет смысла)
- `ExplanationSection`:
  - если `explanation` есть → показываем **blur overlay**
  - overlay содержит:
    - Заголовок: `"Explanation is available for subscribers"`
    - Текст: `"Upgrade to unlock detailed explanations and analytics."`
    - CTA кнопка: `"Upgrade"` / `"See plans"`
  - если `explanation` нет → показываем `"Explanation not available"` без paywall

**Дополнительно (приятно для MVP):**
- На CTA клике отправляем:
  ```javascript
  trackEvent('paywall_opened', { 
    source: 'explanation', 
    questionId 
  })
  ```

---

## Мини-итог (почему это устойчиво)

1. **Состояние разделено:** локальное UI vs глобальная экзамен-сессия
2. **Explanation строго зависит** от успешного check
3. **Быстрые клики и "косячный" API** не ломают UI благодаря:
   - `disabled` на in-flight
   - `AbortController` / `requestId` anti-race
   - сбросу состояния при `questionId` change
4. **Рендер контента защищён** `ErrorBoundary`, чтобы KaTeX/TipTap не валили карточку
5. **Demo paywall** не мешает пользователю попробовать продукт, но мотивирует на апгрейд
